# shipwatch reference

```
shipwatch [global options] <command> [options] [arguments]
```

`<build>` is an absolute build number or a relative one: `0` is the latest build, `-1` the
one before it. Without `<build>`, commands use the latest build.

## Global options

Global options come **before** the command. `--json`, `--plain` and `--full` may also follow
it; `-j`, `--poll` and `-v` after the command are a usage error.

| Option | Meaning |
|---|---|
| `-j`, `--job <job>` | Jenkins job; `<job>/<branch>` for a multibranch branch |
| `--json` | one JSON document on stdout (JSON Lines for `status -n`); nothing else on stdout |
| `--plain` | agent (plain) output even on a TTY (no live display, color or cursor movement) |
| `--full` | remove output caps (failure brief, failed tests, error lines, log lines) |
| `--poll <seconds>` | poll interval (default 5, env `SHIPWATCH_POLL_INTERVAL`) |
| `-v`, `--verbose` | log every HTTP request (`GET <path> <status> <bytes> <ms>`) and a summary line (`shipwatch: N requests, B bytes, T elapsed`) to stderr |
| `-h`, `--help` | help (`shipwatch <command> --help` for a command) |
| `--version` | same as `shipwatch version` |

## Output rules

- stdout carries results, stderr carries diagnostics and errors.
- Plain output is the default whenever stdout is not a TTY, and on a TTY for every command
  except `watch`, `push` and `build`; it never contains progress bars, cursor movement or
  color. Timestamps are local `HH:MM:SS`.
- Plain output is bounded: the failure brief is at most 40 lines (10 failed tests, 15 error
  lines), `log` at most 200 lines, `tests --failed` at most 50 failures. `--full` removes the
  caps.
- A result that has a useful next step ends with a `next:` block of ready-to-run commands.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success (build `SUCCESS`, or the command completed) |
| 1 | Build finished with another result (`FAILURE`, `UNSTABLE`, `ABORTED`, `NOT_BUILT`), or a command error |
| 2 | Timeout; the build is still running |
| 3 | Bailed on red: a stage failed and the build is still running |
| 4 | No build to wait for (no build exists, nothing was pushed, no build started in time) |
| 5 | Setup problem: missing configuration, Jenkins unreachable, authentication failed, or `require` not met |

A multibranch branch that Jenkins has never built has no branch job yet; `wait`, `status` and `why`
treat it like a job without builds (exit 4, `job <job> has no builds`).

## Commands

### `shipwatch push [options] [git push args…]`

Records the job's last build number, runs `git push <args>` (git's output is printed; on
stderr with `--json`), detects the build the push started, and follows it.

| Option | Meaning |
|---|---|
| `--no-follow` | stop after the build is detected (`build <job> #<n> started`, exit 0) |
| `--no-bail` | wait for the full result even after a stage fails (also `SHIPWATCH_BAIL_ON_RED=false`) |
| `--timeout <seconds>` | how long to wait for the build to start (default 120); the build itself has no limit |

Detection: the post-receive hook's `Build started:` URL, else its `Build queued:` URL
(followed until it becomes a build; a cancelled item exits 1), else a build number above the
one recorded before the push (a new multibranch branch: the branch job appearing).
"Everything up-to-date" prints `nothing pushed; no build expected` and exits 4; no build
within the timeout exits 4; a failing `git push` exits 1.

Following: bails on red by default (exit 3 when a leaf stage, including a downstream one,
fails while the build runs; the build is never cancelled), else waits for the result (exit
0/1). Plain output: `following <job> #<n> (estimate …)`, a `✗ <path> failed (<duration>)`
line per failed stage as it happens, then the status line (SUCCESS) or the failure brief.
On a TTY without `--plain` the live `watch` display is used for this one build.

### `shipwatch build [options]`

Triggers the job (`build`, or `buildWithParameters` with `--param`), follows the queue item to
a build number, then behaves like `push`.

| Option | Meaning |
|---|---|
| `--no-follow` | stop after the build starts |
| `--no-bail` | wait for the full result even after a stage fails |
| `--param <K=V>` | build parameter; repeatable |
| `--timeout <seconds>` | how long to wait for the queued build to start (default 120) |

### `shipwatch wait [<build>] [options]`

Blocks until the build (default: the latest) finishes. It never bails on red and never waits
for a new build. Prints the build's status line; exit 0 SUCCESS, 1 other result, 2 timeout,
4 when the job has no builds.

| Option | Meaning |
|---|---|
| `--queue` | afterwards, also wait until nothing for this job is queued, following a build that starts from the queue meanwhile |
| `--timeout <seconds>` | give up after this long (exit 2, the status line shows the build still running) |

### `shipwatch status [<build>] [options]`

One line per build, newest first:

```
SUCCESS      #160   2m 59s    2026-11-23 14:49  a06f192 Publish buildgit 1.4.19-dev  tests 1255/0/7
FAILURE      #484   33m 26s   2026-11-23 08:36  d350c29 Merge branch 'PH0375-gateway-customer-m…  tests 8428/3/11  failed: Deploy news gateway
IN_PROGRESS  #160   36s/~2m 58s  2026-11-23 14:49  a06f192 Publish buildgit 1.4.19-dev  running: Unit Tests A (+5)
```

Columns: result, number, duration (`elapsed/~estimate` while running), local start time,
commit (from the build record's `lastBuiltRevision`, never the console) and subject, tests
passed/failed/skipped (aggregated over the build and the downstream builds it started
directly), and the failed or running stage. Exit 0/1 by the newest listed build's result (0
while running).

| Option | Meaning |
|---|---|
| `-n`, `--count <count>` | list the latest `<count>` builds (starting at `<build>` when given); `--json` prints JSON Lines |
| `--head` | the most recent build of the current `HEAD` commit (among the last 50 builds); exit 4 `HEAD has not been built` |
| `--stages` | include the `stages` array in `--json` output |
| `--gitlog[=<range>]` | interleave `git log` commits under the builds that built them (see below) |

`status --json` prints the report object without the failure detail (`classification`,
`error_lines`, `next` are omitted).

**`--gitlog[=<range>]`** prints each build's status line followed by the commits it covered,
from `git log --oneline --decorate <range>`, indented under the build's short SHA:

```
SUCCESS      #502   46m 46s   2026-11-30 14:57  7c97e3f Merge PH0382 gateway responder typing i…  tests 8801/0/11
                                                7c97e3f08 (HEAD -> main, origin/main) Merge PH0382 gateway responder typing into main
                                                657be8d13 fix(PH0382): thermo review R1 M2 — end refreshes after commit
SUCCESS      #501   37m 28s   2026-11-30 11:50  cb8207a Merge PH0383 review follow-ups into main  tests 8587/0/11
                                                cb8207aaf Merge PH0383 review follow-ups into main
```

- The range is given after `=` only (`--gitlog=main..HEAD`); a bare `--gitlog` uses
  `<default-branch>..HEAD`, where the default branch is `origin/HEAD`'s branch (local, else
  `origin/<branch>`), else `main`, else `master`, else the last 20 commits with a warning on stderr.
- Builds: `-n <count>` starting at `<build>`, or up to 50 builds (a notice on stderr when more
  exist). A build sits above the commit it built; the commits between it and the next older built
  commit follow it. A build whose commit is unknown takes the next unprinted commit. Commits newer
  than the newest build come first; commits older than every listed build come last.
- `--gitlog` cannot be combined with `--json` or `--head`. Exit code as `status`.

### `shipwatch branches`

The latest build of every branch of the job's multibranch project, from one Jenkins request. The
project is the part of the job before the first `/`, so `-j phandlemono` and `-j phandlemono/main`
list the same branches; the current git branch is not needed.

```
IN_PROGRESS  #12    2026-12-03 17:01  PH0391-seen-status
SUCCESS      #509   2026-12-02 19:45  main
FAILURE      #3     2026-11-30 09:12  claude/gateway-spike
NONE         -                        PH0399-never-built
```

One line per branch, no header: result, build number, build start (local time), branch name.
Newest build first, branches with no build last, ties by name. The result is `IN_PROGRESS` while the
latest build runs, else its Jenkins result (`SUCCESS`, `FAILURE`, `UNSTABLE`, `ABORTED`,
`NOT_BUILT`); `UNKNOWN` when a finished record carries none; `NONE` when the branch has never been
built. Branch names are decoded (`claude/x`, not Jenkins' `claude%2Fx`), so each one works in
`-j <job>/<branch>`. At most 100 lines without `--full`. `--json` (never capped): `{"job",
"branches": [{"branch", "job", "number", "result", "building", "timestamp"}]}`, `timestamp` in
RFC 3339 UTC and `""` with `number` 0 for a branch never built. Exit 0 when branches are listed, 1
when the job is not a multibranch project, 4 when it has no branches.

### `shipwatch why [<build>] [options]`

The failure brief (at most 40 lines; `--full` removes the caps):

```
FAILURE phandlemono/main #484 (33m 26s)  commit d350c29 Merge branch 'PH0375-gateway-customer-mailing'
failed stage: Deploy news gateway   job phandlemono/main #484   agent agent7 guthrie
classification: code (3 failed tests)
tests: 8442 total, 8428 passed, 3 failed, 11 skipped
  ✗ news-gateway-smoke.news_public_api_requires_key   phandlemono/main #484   check failed
  ✗ news-gateway-smoke.news_public_health             phandlemono/main #484   check failed
  ✗ news-gateway-smoke.news_public_api_with_key       phandlemono/main #484   check failed
error:
  [16:05:54] FAIL: news_public_api_requires_key
  [16:07:46] FAIL: news_public_health
  [16:09:37] FAIL: news_public_api_with_key
  script returned exit code 1
next:
  shipwatch log 484 --stage 'Deploy news gateway' --tail 200
  shipwatch tests 484 --failed --full
```

- `failed stage` is the first failed or unstable leaf stage in pipeline order (downstream
  stages included) with the job/build that ran it; others follow on an `also failed:` line.
- `classification`: `code`, `infra` or `unknown`, from failed tests and the failing stage's
  log (patterns ported from buildgit).
- `error:` lists up to 15 lines of that stage's log matching error and classification
  patterns (the log tail when nothing matches).
- A build that failed before any stage failed shows `failed stage: none …` and a
  `console tail:` block with the last 30 console lines.
- A running build (after a bail) reports `tests: … (incomplete, build still running)`.

A `SUCCESS` build (or a running build with no failed stage yet) prints its status line and
exits 0; otherwise exit 1.

| Option | Meaning |
|---|---|
| `--stages` | include the `stages` array in `--json` output |

### `shipwatch log [<build>] [options]`

Reads one stage's log or the whole build log. Output is capped at 200 lines (`--full`
removes the cap; a notice goes to stderr when it applies).

| Option | Meaning |
|---|---|
| `--stage <path>` | one stage's log; `A->B` (or `A › B`) paths reach stages of downstream builds; a unique leaf name is enough. A container prints each descendant's log under `===== <path> =====` |
| `--tail <n>` | the last `<n>` lines (whole build: MCP `getBuildLog` when available, else the console streamed through a ring buffer) |
| `--head <n>` | the first `<n>` lines (the console stream is closed early) |
| `--grep <regex>` | only matching lines (whole build: MCP `searchBuildLog` when available, else the streamed console); groups are separated by `--` |
| `-C`, `--context <n>` | context lines around `--grep` matches |

An unknown `--stage` exits 1 with up to five similar paths and a `shipwatch stages` hint.

### `shipwatch stages [<build>]`

Every stage in pipeline order, downstream stages included:
`║<marker> <path>  <status>  <duration>  <agent>`. Paths are valid `--stage` arguments.
`--json` prints the array (see the JSON schema).

### `shipwatch tests [<build>] [options]`

Test totals for the build and each downstream build (every level), then the overall totals.

| Option | Meaning |
|---|---|
| `--failed` | list the failing tests: class, name, job/build that ran them, age, message (50 at most without `--full`) |

With `--full`, failing tests include multi-line messages, stack traces and captured stdout.
`--json` prints the `tests` object (with `failed_tests` only when `--failed`).

### `shipwatch agents [options]`

Server-wide: every node with its busy executors and the builds running on it. Needs no job and
works outside a git repository.

```
executors: 4/25 busy on 11 nodes (1 offline); 2 builds running
Built-In Node        0/0    online       master
  phandlemono/main #502 (flyweight)
agent6 guthrie       3/3    online       agent6 dockernode fastnode guthrie
  phandlemono-handle/main #503 ×2
  phandlemono/main #502
mac-mini-coonfarm    0/1    offline      arm64 dmg macos   (Disconnected by admin)
```

- Summary: busy over total executors of **online** nodes, the node count (offline ones in
  parentheses), and the number of distinct running builds, or `no builds running`. An idle server
  says `…; no builds running` (check `shipwatch queue` too).
- Node line: name, `busy/executors`, `online` / `offline` / `temp-offline`, labels (without the
  node's own name), and an offline node's reason.
- Build lines: each build on the node as `job #N`, with `×N` when it holds N executors there and
  `(flyweight)` when it runs only on the node's flyweight executor (a Pipeline's top-level run,
  for example while it waits for a lock or a free agent: it holds no numbered executor but is
  running).

| Option | Meaning |
|---|---|
| `--label <name>` | only nodes carrying `<name>` (a node's own name counts); the summary starts `label <name>:`; exit 1 when no node has it |

`--json`: `{"label", "totals": {"nodes", "offline", "executors", "busy", "builds"}, "nodes": [{"name",
"executors", "busy", "offline", "temporarily_offline", "offline_reason", "labels", "builds": [{"job",
"number", "executors", "flyweight"}]}], "builds": [{"job", "number", "url", "nodes", "flyweight_only"}]}`.
Exit 0.

### `shipwatch queue`

Server-wide: every queued item, oldest first, with its job path, time waiting and reason. Needs no
job.

```
Queue: 2 items
phandlemono/PH0384-foo  4m 10s  blocked
  Build #12 is already in progress (ETA: 3 min 40 sec)
phandlemono-handle/main #503 (node block)  12s
  Waiting for next available executor on 'fastnode'
```

An empty queue prints exactly `Queue: empty`. `(node block)` marks a Pipeline `node {}` block of a
running build waiting for an executor; `stuck` and `blocked` follow the wait time when Jenkins sets
them. At most 50 items without `--full`. `--json`: `{"items": [{"id", "job", "url", "why",
"in_queue_since", "waiting_ms", "stuck", "blocked", "buildable"}]}`. Exit 0.

### `shipwatch watch [options]`

The live view for people. Follows the current job's running build, or waits for the next one,
and continues with the next build unless `--once`.

| Option | Meaning |
|---|---|
| `--probe-all` | follow builds on any branch of the multibranch project: attach to a running one (preferring one that started a stage, then the oldest), else wait for the next |
| `--once` | exit after one build with its exit code |
| `--threads <fmt>` | thread-row format (env `SHIPWATCH_THREADS_FORMAT`) |
| `--no-threads` | hide the thread rows |
| `--all-stages` | also print successful stages shorter than 2 s |
| `--stage-format <fmt>` | stage-line format (env `SHIPWATCH_STAGE_FORMAT`) |

Display: a header (job, build, commit, trigger, start, running time, estimate); one line per
finished stage (`time icon duration ║lane path   agent`; icons `✓ ✗ ! ⊘ –`; quick successful
stages folded into `━ … done · +N quick stages` lines; `┌ … · N parallel branches` and
`└ … slowest …` group lines; a `↳` line with the first error of a failed stage); and a sticky
area redrawn every second from memory: one thread row per running stage, the progress line
`IN_PROGRESS Job <job> #<n> [bar] <pct>% <elapsed> / ~<estimate>`, and other running or
queued builds of the project. On completion: `Jenkins result for <job> #<n>: <RESULT>`, a total
time line (`took 22m 36s  21:58:24 → 22:21:00 · estimate ~24m 07s (1m 30s faster) · queued 3s`;
`after <elapsed>  started … · still running` for a bailed build), the test totals and, for a
non-`SUCCESS` result, the failure brief. On a color terminal the clock at the start of each stage
and group line shows the stage's result: green success, white-on-red block failed,
black-on-yellow block unstable, magenta aborted, dim not built; lines without a result (`┌`,
poll errors) stay plain. The result word is colored the same way. Ctrl-C restores the terminal,
prints `Resume with: shipwatch -j <job> watch` and exits 130. On a non-TTY (or with
`--plain`) only the header, stage lines and completion lines are printed.

Thread-row placeholders: `%a` agent, `%S` stage path, `%g` progress bar, `%p` percent, `%e`
elapsed, `%E` estimate, `%%`. Default `  [%-14a] %g %7e / %-8E %S`. Stage-line placeholders:
`%t` time, `%i` icon, `%d` duration, `%l` lane marker, `%P` parent path, `%S` leaf name, `%a`
agent, `%%`. `%-Nx` left-aligns and `%Nx` right-aligns to N columns (truncating).

### `shipwatch require <version>`

Exit 0 when the installed shipwatch is at least `<version>` (semver precedence; a prerelease
such as `0.2.0-dev` is lower than `0.2.0`), otherwise prints
`shipwatch <installed> is older than required <version>; install a newer release (see the shipwatch skill's references/install.md)`
and exits 5.

### `shipwatch version`

Prints `shipwatch <semver> (<git sha>, <go version>, <os>/<arch>)`.

## Environment variables

| Variable | Meaning |
|---|---|
| `JENKINS_URL`, `JENKINS_USER_ID`, `JENKINS_API_TOKEN` | Jenkins server and credentials (required) |
| `SHIPWATCH_POLL_INTERVAL` | poll interval in seconds (default 5) |
| `SHIPWATCH_BAIL_ON_RED` | `false` turns off bail on red for `push`/`build` |
| `SHIPWATCH_THREADS_FORMAT` | `watch` thread-row format |
| `SHIPWATCH_STAGE_FORMAT` | `watch` stage-line format |
| `NO_COLOR` | disable color |

## JSON schema

`status --json`, `why --json`, `push --json`, `build --json` and `wait --json` print one
report object; `status -n N --json` prints one object per line.

```json
{
  "job": "phandlemono/main",
  "build": {"number": 484, "result": "FAILURE", "building": false, "duration_ms": 2006855,
            "timestamp": "2026-11-23T15:36:20Z", "url": "https://jenkins.example.com/job/phandlemono/job/main/484/",
            "queue_wait_ms": 8974},
  "commit": {"sha": "d350c29299e1078b08f18b3b7124c5582f064dc7", "subject": "Merge branch 'PH0375-gateway-customer-mailing'"},
  "trigger": {"description": "Started by user buildtriggerdude", "user": "buildtriggerdude"},
  "bailed": false,
  "failure": {"stage": "Deploy news gateway", "job": "phandlemono/main", "build": 484,
              "agent": "agent7 guthrie", "classification": "code", "also_failed": [],
              "error_lines": ["[16:05:54] FAIL: news_public_api_requires_key", "script returned exit code 1"],
              "next": ["shipwatch log 484 --stage 'Deploy news gateway' --tail 200", "shipwatch tests 484 --failed --full"]},
  "tests": {"total": 8442, "passed": 8428, "failed": 3, "skipped": 11, "complete": true,
            "failed_tests": [{"name": "news_public_health", "class": "news-gateway-smoke", "job": "phandlemono/main",
                              "build": 484, "message": "check failed", "age": 1}],
            "breakdown": [{"job": "phandlemono/main", "build": 484, "total": 253, "failed": 3},
                          {"job": "phandlemono-handle/main", "build": 503, "total": 3662, "failed": 0}]}
}
```

| Key | Meaning |
|---|---|
| `job` | the job (`<job>/<branch>` for multibranch) |
| `build.result` | `SUCCESS`, `FAILURE`, `UNSTABLE`, `ABORTED`, `NOT_BUILT`, or `null` while building |
| `build.timestamp` | start time, RFC 3339 UTC |
| `build.queue_wait_ms` | time the build waited in the queue |
| `commit.sha` | the commit actually built (`lastBuiltRevision`, often a merge commit) |
| `commit.subject` | its subject (from `changeSets`, else the console's checkout section); may be `""` |
| `trigger` | the first build cause, or `null` |
| `bailed` | `true` when following stopped at a failed stage while the build was still running |
| `failure` | `null` for `SUCCESS` (and for a running build without a failed stage) |
| `failure.stage` | failing stage path (`""` when the build failed before any stage failed) |
| `failure.job`, `failure.build` | the job and build that ran the failing stage (a downstream build when the stage is downstream) |
| `failure.classification` | `code`, `infra` or `unknown` (omitted by `status`) |
| `failure.also_failed` | paths of other failed or unstable leaf stages |
| `failure.error_lines` | relevant log lines (omitted by `status`) |
| `failure.next` | suggested commands (omitted by `status`) |
| `tests` | `null` when no build published results |
| `tests.complete` | `false` while the build is still running |
| `tests.failed_tests` | failing tests (10 at most without `--full`) |
| `tests.breakdown` | one row per build; `total` is `null` for a build without a test report |
| `stages` | only with `--stages`: the `stages --json` array |

`stages --json` elements: `{"path", "status", "duration_ms", "agent", "lane", "marker", "job", "build"}`
where `status` is `SUCCESS`, `FAILED`, `UNSTABLE`, `ABORTED`, `NOT_BUILT`, `IN_PROGRESS` or
`NOT_STARTED`, `lane` is the outer parallel branch number (0 outside parallel blocks) and
`marker` the full parallel position (`2`, `2.1`, omitted outside parallel blocks).

Changing a key is a breaking change and is recorded in the changelog.
