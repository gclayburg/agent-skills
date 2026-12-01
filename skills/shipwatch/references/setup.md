# shipwatch setup

## Jenkins credentials

shipwatch reads three environment variables (the same ones buildgit uses):

| Variable | Value |
|---|---|
| `JENKINS_URL` | Base URL of the Jenkins server, e.g. `https://jenkins.example.com` |
| `JENKINS_USER_ID` | Jenkins user name |
| `JENKINS_API_TOKEN` | An API token of that user (Jenkins → user → Security → API Token) |

A read-only token is enough for `status`, `why`, `log`, `stages`, `tests`, `wait`,
`watch` and `queue`; `agents` also needs Computer/Read (granted with Overall/Read on most
servers). `agents` and `queue` need no job and work outside a git repository. `build` needs permission to start builds. A missing variable, an unreachable
server or rejected credentials exit **5** with a one-line message naming the problem.

## Which job

1. `-j/--job <job>` before the command (`shipwatch -j myjob/main status`).
2. Otherwise the first `JOB_NAME=<job>` line (a leading `- ` is fine) in the git root's
   `AGENTS.md`, then `CLAUDE.md`.
3. Otherwise the name of the git `origin` repository.

For a multibranch project the current git branch is appended (`myjob` → `myjob/main`);
shipwatch asks the server once per run whether the job is multibranch. A branch name with a
`/` is fine (`myjob/feature/x`).

## Post-receive hook (push detection)

`shipwatch push` runs `git push` and then needs the build number Jenkins started. If the git
server runs buildgit's post-receive hook,
`jbuildmon/skill/buildgit/scripts/buildme-multibranch.sh`, its `remote:` lines are parsed
unchanged:

- `Build started: <build-url>`: the build number, used directly;
- `Build queued: <queue-url>`: followed until the queue item becomes a build or is cancelled;
- `WARNING: Queue item N was CANCELLED (…)`: reported, exit 1.

Without the hook, shipwatch waits (up to `--timeout`, default 120 s) for a build number above
the one recorded before the push; for a new multibranch branch it waits for the branch job
to appear. The hook makes detection immediate and exact.

## Jenkins plugins

| Plugin | Needed | Used for |
|---|---|---|
| Pipeline Graph View | **required** | stage graph (`stages/tree`), steps and downstream links (`stages/allSteps`), per-stage logs (`stages/log`) |
| MCP Server | optional, used when present | test results (`getTestResults`), log tails (`getBuildLog`), server-side log search (`searchBuildLog`) |

Without the MCP Server plugin shipwatch falls back to the REST test report and to streaming
the console log for `log --tail` and `log --grep`; results are the same, just more data.

## Environment variables

| Variable | Effect |
|---|---|
| `SHIPWATCH_POLL_INTERVAL` | seconds between polls (default 5; `--poll` overrides) |
| `SHIPWATCH_BAIL_ON_RED` | `false` makes `push`/`build` wait for the full result (like `--no-bail`) |
| `SHIPWATCH_THREADS_FORMAT` | thread-row format of `watch` |
| `SHIPWATCH_STAGE_FORMAT` | stage-line format of `watch` |
| `NO_COLOR` | disables color |
