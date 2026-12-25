# Development guidelines

## Workflow

- Work on a branch; `main` is updated through pull requests, merged with **squash and merge**.
  Write the PR title as the squash commit subject (`<area>: <what changed>`).
- Each PR updates the active milestone checklist (`docs/mvp-1.md`) in its own changes, so that
  after the merge the checklist matches reality. Tick items the PR completes (with the PR/issue
  number), add newly discovered work, and never tick work that only happens after merge.
- **Small, shippable commits.** Each commit builds and passes:
  ```sh
  gofmt -l .                                     # prints nothing
  go vet ./... && GOOS=windows GOARCH=amd64 go vet ./...
  go test ./...
  GOOS=windows GOARCH=amd64 go build ./...
  ```
- Commit subject: `<area>: <what changed>`, where area is `core`, `collector`, `windows`,
  `cmd`, `docs`, `ci`, or `config`. The body explains *why* when it isn't obvious.
- CI (`.github/workflows/ci.yml`) runs on pull requests and on pushes to `main` (not on other
  branch pushes, so a PR doesn't run twice). It runs the same checks on Linux, plus a Windows job that runs
  the real binary (`procs`, `once`, a short `run`, `summary`) and uploads the deployable build.
  That Windows job is the only automated check of the Win32 code.
- Ask the owner before a large design change; record the outcome as an ADR.

## Pull request process

1. Commit small, `<area>: <what changed>`. Before each commit run the four checks above, then
   push the branch.
2. Open a PR (title = the future squash subject), request a GitHub Copilot review, and
   subscribe to PR activity.
3. Check every Copilot finding against the code and decide:
   - objective, meaningful and in scope: fix it, with a test that fails without the fix. For
     repeated findings on the same mechanism, fix the root cause instead of each symptom;
   - valid but out of scope: file a GitHub issue. Weigh findings by their impact on the MVP
     evening test; a rare edge case (unusual timing, pid reuse, races) is out of scope;
   - invalid: explain why, with proof.
   Reply on every review thread with the disposition and the commit or proof, then resolve it.
   A finding with no thread (in the review body) gets one PR comment.
4. Re-request a Copilot review only after pushing changes. At most 5 rounds.
5. Merge (squash and merge) only when Copilot reports no open issues and CI (`test`, `windows`)
   is green on the head commit. A "needs a closer look" verdict, findings left after round 5,
   or code changes no review has seen mean: stop and report status to the owner.
6. After merging, unsubscribe from PR activity and cancel any scheduled check-ins.

## Agent peer review

Opt-in: do this only when the owner asks for agent review of the change, or the task says agents
may approve it. Why: [ADR 0009](../adr/0009-agent-peer-review.md).

1. The reviewer is a fresh agent or sub-agent that did not write the change. Prefer a different
   model or provider from the author. Give it the PR number, not the author's conclusions.
2. It reads the diff and this repository's rules, and notes the head commit it reviewed
   (`gh pr view <n> --json headRefOid`).
3. It posts one review as `redwolf3-agents` against that commit: `APPROVE` if nothing needs
   fixing, `REQUEST_CHANGES` with the failing cases if something does.
4. A new push dismisses the approval, so review the new head again.

Set `GH_CONFIG_DIR` for each agents-account command only, and first check that it prints
`redwolf3-agents`. If it prints anything else or fails, stop; never post the review as
`redwolf3`. Do not use `gh auth switch`, and leave `GH_TOKEN` and `GITHUB_TOKEN` unset, since
they override the config directory.

PowerShell:

```powershell
$env:GH_CONFIG_DIR = "$HOME\.config\gh-bots\redwolf3-agents"
gh api user --jq .login
gh api repos/redwolf3/coinslot/pulls/<n>/reviews -f commit_id=<sha> -f event=APPROVE -F body=@review.md
$env:GH_CONFIG_DIR = ''
```

POSIX shell:

```sh
bot="$HOME/.config/gh-bots/redwolf3-agents"
GH_CONFIG_DIR="$bot" gh api user --jq .login
GH_CONFIG_DIR="$bot" gh api repos/redwolf3/coinslot/pulls/<n>/reviews \
  -f commit_id=<sha> -f event=APPROVE -F body=@review.md
```

One-time setup on each machine, run by the owner, signing in as `redwolf3-agents` (use a private
browser window):

```powershell
$env:GH_CONFIG_DIR = "$HOME\.config\gh-bots\redwolf3-agents"
gh auth login --hostname github.com --git-protocol ssh --skip-ssh-key --web
$env:GH_CONFIG_DIR = ''
```

## Where code goes

| Change | Location | Test with |
|--------|----------|-----------|
| Rule/counting/summary logic | `core/activity`, `core/summary` | synthetic logs via `core/internal/synth` |
| Config fields, matching | `core/config` | table tests on `Parse`/`Match` |
| Record fields | `core/record` (+ collector writes them) | collector tests + `windows/cmd/coinslot/summary_test.go` |
| Sampling loop, process diffing | `windows/collector` | fake `Probe` |
| A new OS fact | `windows/internal/win32` (read only) + `Probe` interface | CI smoke step; real PC |

Keep decisions out of `win32`. If code there has an `if` about apps, games, or thresholds,
it belongs in `core`.

## Testing

- Core tests build logs with `synth.New(...).Start()`, `Launch`, `Samples`, `Exit`, `Gap`.
  Prefer a realistic scripted scenario with exact expected minutes over mocks of internals.
- Every bug fixed in counting gets a synthetic-log test that reproduced it (e.g. the midnight split).
- Collector tests use a fake `Probe`. The end-to-end test runs the real loop through `FileSink`
  into `summary`; keep it passing. It guards the writer/reader contract.
- Tests must not depend on the host time zone. Use fixed zones, or `time.Local` only where the
  result doesn't depend on it.

## Changing the record schema

- Within `v: 1`, changes are **additive only**: new optional fields (`omitempty`), never
  renamed, removed, or re-typed fields. Old logs must still parse and summarise.
- A breaking change bumps `record.SchemaVersion` and needs an ADR plus a reader for the old
  version, or an explicit decision to drop it.
- Document every field in `docs/design.md` in the same commit.

## Changing config

- Additive fields with defaults applied in `config.Parse`. Validate in `Validate`.
- Process names in `config/config.example.json` stay marked `UNVERIFIED` until confirmed on
  the PC. Never hard-code process names in Go code.

## Win32 bindings

- Standard-library `syscall` only (ADR 0002). Check struct layouts and signatures against Microsoft
  docs; note the API name in a comment.
- `syscall.NewCallback` slots are finite and never freed. Create callbacks once, at package level.
- Read-only facts only. No window creation or hooks without an ADR.

## Documentation

- `design.md` describes the current system; update it with the code.
- New decisions go in `docs/adr/`, research in `docs/analysis/`, future work in `docs/roadmap.md`.
- Operator guides (`windows-setup.md`, `evening-test.md`) must match the CLI. Update them when
  flags or commands change.

## Privacy

Logs contain children's activity and window titles (browser page titles included). Never
commit real logs. Analysis notes summarise and redact.
