---
audience: ai
status: current
---

# 排查：SA 工单 cf13af803 连续撞 token 预算失败（事实记录）

> 记录日期：2026-11-23。本文件只记录**已核对的事实与证据**，不给结论、不带修复方案；后续会话据此再判。
> 工单：`cf13af803e2fff97467b844f6aa2e367`「使用 doc-slim 优化 dsh-context-guard/README.md」。

## 1. 现象

- 同一 worker 会话内连续 3 个 Assignment（`ticket.assignments[0..2]`），全部 `failed`，`endedReason = budget`：

| # | assignment id | 起止（UTC） | steps | tokens | 报告摘要 |
|---|---|---|---:|---:|---|
| 1 | `4229a7a1650c498da2e7767b35d6df94` | 07:06:22 → 07:07:41 | 29 | 1,017,765 | stopped by the executor budget |
| 2 | `2ed3cdecaa252378e92608ecbf9424e5` | 07:07:44 → 07:08:24 | 18 | 1,013,659 | 同上 |
| 3 | `08c476cd14e840df2ffadb1b0587bbd9` | 07:08:36 → 07:09:34 | 17 | 1,055,809 | 同上 |

- 3 次之后没有第 4 个 Assignment；工单仍 open，`effect` 表 0 行。会话 `turn/end` 的 `reason = {kind: "aborted", reason: {kind: "user"}}`。
- 同期 `outbox` 只有 1 条 `status = sent` 的卡片（「收到：用 doc-slim 精简…」），无结果卡片。

## 2. 证据与出处

| 事实 | 出处 |
|---|---|
| 预算累加用 `usage.totalTokens`，含 cache-read | `/home/zh/www/dsh-superagent/src/executor/dsh.ts` 第 516–537 行 |
| 默认 `maxSteps = 200`、`maxTokens = 1_000_000`，`maxTokens` 允许范围 10,000–100,000,000 | `src/policy.ts` 第 96–97 行；`src/limits.ts` 第 8 行 |
| 当前 settings 未覆盖这两项（读回为 null） | `orchestrator.sqlite` 表 `kv`，key `settings-version:1` → `settings.executor` 只有 `blockedCommands/directory/maxWorkers/model/prepare` |
| UI 文案：「累计模型输入与输出 token 达到上限后停止；缓存命中 token 也计入」 | `src/client/locales.ts` 第 335–337 行 |
| 每步 usage 序列（turn 1 第 1 步 input 16,456 → 第 29 步上下文约 52k；turn 2 起步约 52k，turn 3 起步约 58k） | worker 会话日志 `~/.dsh/sessions/--home-zh-.dsh-state-superagent--/worker-cf13af803e2fff97467b844f6aa2e367/session.v4.jsonl.zstd` |

各 turn 实测汇总（由 `assistant/message.usage` 聚合，`total = input + cacheRead + output`）：

| turn | steps | input | cacheRead | output | total |
|---|---:|---:|---:|---:|---:|
| 1 | 29 | 43,342 | 963,200 | 11,223 | 1,017,765 |
| 2 | 18 | 5,580 | 1,005,056 | 3,023 | 1,013,659 |
| 3 | 17 | 4,640 | 1,046,656 | 4,513 | 1,055,809 |

可见：**cacheRead 占每 turn 总量的 95%–99%**；3 次合计新增 input 53,562、output 18,759（约 7.2 万），cacheRead 合计 3,014,912（约 301 万）。

## 3. 待核清的口径分歧（未下结论）

> 另一会话指出：这里的「1M」可能指 100 万（1,000,000）token，而不是 1024×1024 token；两者是两个概念。本文件不预设哪一种正确，只列事实。

- DSH 模型上下文窗口另按 `DEFAULT_CONTEXT_WINDOW = 1e6`（1,000,000）计，见 dsh-context-guard `docs/context-compaction.md` 2.3 节。
- 代码里的默认值是十进制 1,000,000（100 万）token，不是 1,048,576；面板文案 `1M` 具体显示的是哪种数制、是否会换算，尚未核对。
- 本次三次失败都是同一套代码 / 同一份 settings 判出来的（读回确认 `maxTokens` 未覆盖），但**预算口径本身（totalTokens 含 cache-read）是否需要改，需后续会话定**。
- 待确认项：
  1. 面板/文档里 `1M` 的语义是否与代码一致；
  2. 预算应计入 cache-read 还是只计新增 input+output；
  3. 100 万是否仍适合单 Assignment。

## 4. 候选方向（仅登记，不实施）

1. **重试不复用膨胀会话**：turn 2/3 起步上下文约 52k/58k，可用步数随重试递降（29 → 18 → 17 步）。
2. **预算按新增 token 计**：若只计 `input + output`（不含 cacheRead），本工单 3 次均远低于 100 万。
3. **ready 后立即收尾**：第 3 个 Assignment 在第 14 步已发出 `orchestrator_report state=ready`；之后仍有 `ready` 重复上报（第 15 步）与 remote/PR 核验（第 16–17 步），第 17 步撞预算。是否需要「ready 即结束 turn」取决于 SA 对收尾动作的约定。

## 5. 关联产物

- 任务本身已收尾：`dsh-context-guard/README.md` 268 → 140 行，细节拆到该仓 `docs/operations.md`、`docs/configuration.md`；PR https://github.com/person-clouds/dsh-context-guard/pull/3 （head `e2249c0`）。
- 验证：`./scripts/check.sh --repo dsh-context-guard --strict` 通过（13 篇 0 警告）；`npm test` ok。

## 6. 处理结果（2026-11-23，用户确认 A+C 后实施）

- A **预算只计新增 token**：`src/executor/dsh.ts` 的 Assignment 预算由 `usage.totalTokens`（含 cacheRead）改为
  `inputTokens + outputTokens`；面板提示同步（`src/client/locales.ts`：缓存命中 token 不计入）。本工单 3 次
  Assignment 的新增量合计约 7.2 万，按新口径远低于 100 万，不会再因缓存重放耗尽预算。
- C **ready 后立即收尾**：`src/executor/dsh.ts` 的 `session/event` 在 `step/start` 发现最新 Assignment 已报告
  `ready` 时取消该 worker turn，阻断重复 ready 上报与 ready 后的远端核验（本工单第 14 步 ready 后仍走到第 17 步）；
  提示词未改，行为由执行器强制执行。
- 测试：`npx tsc --noEmit` 通过；`npx vitest run` 1223 通过 / 62 文件（新增 2 例：cacheRead 不计预算、ready 后下一步
  取消）；`npx tsdown` 构建通过。
- 生效方式：dsh-web 以 `link:` 加载本仓，需重启 `dsh-web.service` 后生效；未改 settings（`maxTokens` 仍为默认 1,000,000）。
- 范围外未做：B（重试不复用膨胀会话）另议；`maxSteps` 默认 200 未动。
