# STATUS — dsh-superagent

- Updated: 2026-11-23 (token budget excludes cache reads; a `ready` report ends the turn)
- One line: a proactive coding agent for one GitHub repository, packaged as a DeepSeek Harness bundle. The panel at
  `/orchestrator` now loads in the profile this machine works in (`web`), not only in a separate `superagent` Host.
- Location: `dsh-superagent/`; package `dsh-superagent`; default branch `main`.
- Plan: [PLAN-sa-back-into-main-web.md](/home/zh/www/personalCloud/plans/doc/archive/PLAN-sa-back-into-main-web.md)

## How this machine runs it

| Item | Value |
| --- | --- |
| Host | `dsh-web.service` (`dsh web --host 127.0.0.1 --port 3080`, profile `web`) |
| Panel | `/orchestrator` on the same origin; reachable from the tailnet at `https://zh-gem-r7.tailb6e152.ts.net:8443/` with the Host's login |
| State | `stateDir: /home/zh/.dsh/state/superagent` (`orchestrator.sqlite`, lock, `worker-bin`, `worker-gitconfig`) |
| Sources | GitHub `zhyfor/dshSuperagentRepo` through `/home/zh/.local/bin/gh-agent`; Feishu through `/home/zh/www/personalCloud/task/superagent-feishu/bin/lark-bot` |
| Idle-time gate | `/home/zh/www/personalCloud/task/superagent-offpeak` pauses processing in the working hours and resumes after, calling `http://127.0.0.1:3080/orchestrator/api` |

The separate `dsh-superagent.service` (`superagent` profile, port 3082) is stopped and disabled. It stays as the rollback
path: its profile is unchanged, and only one Host may hold the `stateDir` lock, so it must not run while `dsh-web.service`
loads the bundle.

## Deployment notes

- The bundle is in `~/.dsh/profiles/web/package.json` both as a dependency (`link:`) and in `dsh.profile.bundles`.
  `dsh plugin add` writes only the dependency; a bundle missing from the list is skipped and the panel disappears
  silently (see [006 Deployment](docs/006-deployment.md)).
- `dsh-superagent-feishu` is disabled at the bundle layer and enabled in that profile's `cordis.patch.yml`.
- The Host runs with `NODE_USE_ENV_PROXY=1` and `HTTPS_PROXY`, because Node's built-in `fetch` ignores the proxy
  variables otherwise and the Feishu and GitHub CLIs cannot reach their APIs.
- Requests from `127.0.0.1` need no browser session, so local jobs such as the idle-time gate work while the Host also
  serves a public origin; the `x-orchestrator-request: 1` header is still required.

## Changes 2026-11-23

- Assignment token budget counts only new `inputTokens + outputTokens`; cache reads no longer consume it. Ticket
  `cf13af803` lost 3 Assignments at 29/18/17 steps because `totalTokens` (95%–99% cache read) hit the 1M default; see
  [009](docs/009-troubleshooting-token-budget.md).
- A `ready` report ends the worker turn at the next step boundary, so repeated ready reports and post-ready checks
  cannot spend further steps.

## Verification

- `pnpm check` (typecheck, 1223 tests, build) passes; new cases: cache reads stay outside the token budget, and a
  `ready` report cancels the worker at its next `step/start`.
- Panel tabs 概览 / 来源 / 触发 / 评估 / 执行 / 设置 render; Sources resolves the GitHub account and the Feishu bot.
- `superagent-offpeak status` reaches the management API after the Host restart that loads the loopback exemption.

## Open items

- The Eval and Execution models are unset in the panel, so both roles inherit the Host default
  (`deepseek-account` / `deepseek-flash`, reasoning effort `low`). Before the move they ran on
  `deepseek-official` / `deepseek-flash` with reasoning effort off. Set them explicitly if background work must keep
  using no reasoning tokens or a specific billing channel.
- `package.json` declares `engines.dsh ^0.2.1-alpha.2` while this machine runs a newer release; installs work, and
  widening the range is a separate decision.
