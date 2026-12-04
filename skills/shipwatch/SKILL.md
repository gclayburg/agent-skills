---
name: shipwatch
description: Push commits and follow the Jenkins build they start, check whether the build is green, and diagnose failures with as little output as possible. Use when the user wants to push and watch a build, asks whether CI or the build is passing, asks why a build failed, wants a build triggered, wants to wait for a running build, or wants a stage's log. Triggers include "push and watch", "push and monitor", "is the build green", "is CI passing", "is my commit green", "why did the build fail", "what failed in CI", "watch the build", "follow the build", "trigger a build", "run the build", "wait for the build", and "show the stage log".
license: MIT
metadata:
  requires: shipwatch >= 0.1.0-dev
---

# shipwatch

`shipwatch` is a single-binary CLI that pushes commits, follows the Jenkins build they
start, and tells you what you need when you need it: a one-line status, or a bounded
failure brief with the failing stage, tests, error lines and the next commands to run.

## Step 0: check the installed version

Run this first, every session:

```bash
shipwatch require 0.1.0-dev
```

If it exits non-zero, or `shipwatch` is not on `PATH`, **stop** and report the message
to the user. Installing shipwatch is the user's job: point them to
[references/install.md](references/install.md). There is no fallback tool.

## Goal → command

| Goal | Command |
|---|---|
| Push unpushed commits and follow the build they start | `shipwatch push` |
| Commits are already pushed: trigger a build and follow it | `shipwatch build` |
| Wait for the running (or latest) build to finish | `shipwatch wait` |
| Wait until the build finished and nothing is queued (safe to push) | `shipwatch wait --queue` |
| Is my commit green? | `shipwatch status --head` |
| What did the latest builds do? | `shipwatch status -n 5` |
| What state is every branch of the project in? | `shipwatch branches` |
| Why did a build fail? | `shipwatch why` |
| Read one stage's log | `shipwatch log --stage 'Deploy news gateway' --tail 200` |
| Search the whole build log | `shipwatch log --grep 'FAIL' -C 2` |
| List stage paths (valid `--stage` values) | `shipwatch stages` |
| Test totals, failing tests with stack traces | `shipwatch tests --failed --full` |
| Is anything running anywhere on the server? | `shipwatch agents` and `shipwatch queue` |
| Which nodes are busy or offline, and what runs on them? | `shipwatch agents` (`--label <name>` for one label) |
| What is waiting for an executor, and why? | `shipwatch queue` |
| Which commits did each build cover? | `shipwatch status --gitlog` (or `--gitlog=<range>`) |

`push` and `build` already follow the build to the end; do not run anything else to
watch it. `status`, `wait`, `why` and the other build commands look at one job (this
branch's); `branches` covers every branch of the project; `agents` and `queue` are server-wide. The server is idle when the `agents` summary
ends `no builds running` and `queue` prints `Queue: empty`. Use `-j <job>` **before** the command for another job:
`shipwatch -j phandlemono/main why 484`.

## Exit codes and what to do next

| Code | Meaning | Next step |
|---|---|---|
| 0 | Success (build `SUCCESS`, or the command completed) | Done. |
| 1 | Build finished `FAILURE`/`UNSTABLE`/`ABORTED`/`NOT_BUILT`, or a command error | Read the brief already printed; follow its `next:` commands. |
| 2 | Timeout; the build is still running | `shipwatch wait` again, or report that it is still running. |
| 3 | Bailed on red: a stage failed and the build is still running | Start `shipwatch wait --queue` in the background, then run `shipwatch why` and start fixing. Push the fix only after the wait finishes. |
| 4 | No build to wait for (nothing pushed, no build started, job has no builds) | Check that there is something to push, or use `shipwatch build`. |
| 5 | Setup problem: configuration, Jenkins unreachable, credentials, or `require` failed | Stop and report the message; see [references/setup.md](references/setup.md). |

## Failure classification

Every failure brief has a `classification:` line:

- **`infra`**: agent, docker, registry or disk trouble. Retry once with `shipwatch build`
  on the same commit. If it fails again the same way, report it to the user.
- **`code`**: failed tests or a compiler/test-runner error. Fix the code, then push.
- **`unknown`**: inspect the stage log (`shipwatch log … --stage …`) before deciding.

## Rules

- Never pipe `shipwatch push`, `shipwatch build` or `shipwatch wait` into `head`, `tail`
  or `grep`: the pipeline hides the exit code. Redirect to a file if you must keep output.
- Do not run `shipwatch watch`; it is the live view for people.
- Prefer `shipwatch why` over reading whole logs; read logs with `--stage`, `--tail` or
  `--grep` when the brief is not enough.
- Use `--json` when you parse output (one JSON document on stdout; schema in
  [references/reference.md](references/reference.md)).
- Output is capped by default; add `--full` only when you need everything.

## References

- [references/reference.md](references/reference.md): every command, option, output format,
  environment variable, exit code and the JSON schema.
- [references/setup.md](references/setup.md): credentials, job discovery, the post-receive
  hook, and the Jenkins plugins shipwatch uses.
- [references/install.md](references/install.md): installing shipwatch.
