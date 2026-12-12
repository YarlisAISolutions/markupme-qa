# markupme-qa

SDODS (BDD) end-to-end tests for MarkupMe (app: `YarlisAISolutions/markupme`; work tracked in YCadence project MKP). One project: `projects/markupme` (`features/`, `pages/`, `steps/`, `envs/local.yaml`). This repo is public. `README.md` has what is covered and how to run it locally. Toolchain: Bun 1.4.0 (`packageManager`), Node.js 24.22.1 or later (`engines`), `@sdods/cli` 0.16.0, Playwright.

## Tools

- **MCP:** `.mcp.json` registers the SDODS MCP server. Use its `project_*`, `feature_*`, `step_*` and `run_*` tools for anything about features, steps and runs. It runs the latest `@sdods/cli` through `npx`, not this repo's pin.
- **Skills** (`.claude/skills/`; `.agents/skills/` holds the same set for other agents): `sdods` (workspace model and feature rules), `sdods-run`, `sdods-record`, `sdods-start-ui`. They come from `@sdods/cli` 0.22.0 while `package.json` pins 0.16.0, so check `bun run sdods --help` before relying on a flag they name. Refresh them with `npx -y @sdods/cli@<version> skills install --force`.

## Commands

The suites run against MarkupMe at `http://127.0.0.1:4321`: in a markupme checkout, build it and run `node packages/cli/dist/bin.js serve examples --port 4321` first (README, "Run locally").

```bash
bun run lint                                          # sdods lint --strict; before every PR
bun run test:api                                      # whole api suite
bun run test:ui                                       # @smoke ui scenarios on chromium
bun run regression                                    # @regression on chromium
npx sdods run -p markupme -e local -l api --min-scenarios 15 --fail-on-flaky   # the gate
```

`sdods run` enforces no minimum on its own, so the gate is `--min-scenarios <n> --fail-on-flaky` on the run itself: it fails an empty or short run, a failure and a pass that needed a retry. CI (`.github/workflows/e2e.yml`, on pull requests, pushes to `main` and nightly) builds MarkupMe with `.github/actions/markupme-serve`, then job `e2e` runs the whole api suite (gate 15) and ui suite on chromium (gate 23), and `smoke (chromium|firefox|webkit)` runs the `@smoke` ui scenarios per engine (gate 15 each).

## Paired PRs

When a change needs a branch in both repos, point each repo's CI at the other's branch, and delete both variables after merge:

- `QA_REF` (repository variable on `markupme`): the `markupme-qa` branch.
- `APP_REF` (repository variable here): the `markupme` branch.

## Rules

- Features, steps and pages go through proposals (`feature_write` or the proposal tools). A person accepts them with `sdods proposals accept <id>`.
- Every scenario has one layer tag (`@ui`, `@api`) and one suite tag (`@smoke`, `@regression`, `@sanity`).
- Reuse the SDODS core steps first (`step_find`). Locator priority: role + name, label, test id, placeholder, text, CSS. Never XPath.
- Secrets are `${VAR}` references. Never commit `.env` files or `.auth/`.
