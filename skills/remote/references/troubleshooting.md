# Troubleshooting `remote`

Diagnose with `remote` alone: the `mutagen` CLI may not be installed where you
run, and sessions (their state, configuration, and conflicts) are managed by the
user. When a fix requires changing a session, tell the user what's wrong and
what to change.

Remote's own invalid input, refused operations, and file access failures return
125; fix the reported cause before retrying. Connection setup, disconnects,
protocol failures, and unreachable nodes return 255 and may be retryable.
Timeout remains 124; directory/prologue/startup failures are 126, and missing
commands are 127. `--diff`/`--ignores` use 1 only for their result, not failure.
Command and completed job statuses are passed through, including 125 and 255,
so the status alone cannot always identify whether remote failed.

## Where things are

- On the daemon's machine, `remote` is installed alongside Mutagen. On SSH and
  Docker endpoints, it's at `~/.mutagen/agents/<version>/remote` and usually
  isn't on `PATH`.
- `remote --flush` checks routing and synchronization without running a
  command.
- `remote --help <topic>` documents nodes, synchronization, environment
  setup, termination, and conflicts in detail.

## Error messages

| Message | Cause | Fix |
| --- | --- | --- |
| `deprecated` (125) | An old session selector or environment variable was supplied | Unset `MUTAGEN_REMOTE_SESSION`; use `--nodes` and `--node NAME` |
| `ambiguous source node` (125) | Independent workspaces overlap, or outside roots there is more than one source | Enter an unambiguous source root; ask for a star configuration if pairs share a root |
| `multiple destination nodes` (125) | The center of a star with several other nodes was given no `--node`; offline nodes count | Choose explicitly with `--node NAME` |
| `unknown node` (125) / `node ... unavailable` (255) | The name isn't configured, or its edge was terminated, or the edge isn't connected at both ends, such as while it reconnects (`isn't connected for remote commands at the center`) | Inspect `--nodes`; correct the name, retry after a few seconds if the edge is reconnecting, or ask the user to restore the reported edge |
| `node ... unavailable: command execution is disabled there by the session's remote setting` (125) | The `remote` setting of the session joining the node (`--nodes` shows it as unavailable) doesn't let it execute commands | Don't retry; tell the user that the session's `remote` setting must include that node (in a star, `star.remote` or the node's own `remote`) |
| `conflicts are listed and resolved on the edge where they arise` (125) | A conflict operation selected a star node reached through the center, whose edge this node isn't on | Run the suggested command from the center or the destination, or tell the user; plain `remote --conflicts` covers this node's own edge (see [nodes.md](nodes.md#stars)) |
| `operations from the center node C are unavailable until the star is repaired` or `operations through the center node C ...` (125) | The star's loaded sessions disagree on the center's endpoint, which the daemon refuses when creating edges; `--nodes` shows it as `Star problem:` | Tell the user the problem; terminating the edge that disagrees and applying the project again repairs it. Operations already in progress continue, and other nodes keep reaching the center meanwhile (see [nodes.md](nodes.md#star-problems)) |
| `node graph changed after target selection` (125) | The selected node's edge was replaced or removed, such as by applying the project, between the target's selection and a later step of the same operation; changes to other edges don't cause it | Query `remote --nodes` again, and check the target's state before rerunning the operation |
| `no connected node contains ...` (255) | No source workspace is connected for commands; a workspace only connects for commands if commands may be submitted from it (in a star, `star.remoteSubmit` or the node's own `remoteSubmit`, which default to true) and a node that it reaches executes them | Enter a workspace root, or ask the user to restore its connection, to let this node submit commands, or to enable execution on the target |
| `unable to connect to session ...: dial unix ...: connect: operation not permitted` (255) | A sandbox around your commands blocks Unix sockets, such as Codex's `workspace-write` sandbox without network access | Request to run `remote` outside the sandbox, or ask the user to allow it (for Codex, `network_access = true` under `[sandbox_workspace_write]` in `~/.codex/config.toml`) |
| `<alpha\|beta> is not connected for remote commands` (255) | Session just started or is reconnecting | Retry after a few seconds; if it persists, tell the user |
| `<dir> is ignored by session X` / `<dir> is inside <dir2>, which session X ignores` (125) | The session containing the directory doesn't synchronize it. Usually it's the root of a nested session that's paused or disconnected (or doesn't run commands from this side); sometimes it's a directory such as a build directory that exists separately on each side | The short error gives the ignored path (or ignored ancestor) and the session's unique name or ID. For a nested session, tell the user that it isn't running; don't work around it with `--cwd`, which would run in the enclosing session's unsynchronized copy. Only if the directory is meant to exist separately on the other side, add `--cwd .` |
| `session ... is no longer connected for remote commands on this system` (255) | The session paused, reconnected, or was terminated after `remote` located it; `remote` doesn't switch to another session midway | Retry after a few seconds; if it persists, tell the user |
| `the connection to the executing endpoint was lost ...` (255) | The session stopped synchronizing while the command ran (paused, reconnecting, replaced, or the daemon stopped), so the command was terminated: SIGTERM, then SIGKILL 5 seconds later | Files that it was writing may be incomplete. Once `remote --flush` succeeds, check them and rerun the command; run long commands with `--detach`. If it recurs, tell the user |
| `registered by Mutagen X, but this is Mutagen Y` (255) | `remote` from a different Mutagen version, such as a `PATH` entry for an older agent after an upgrade | Use the `remote` installed with version X (on SSH and Docker endpoints, `~/.mutagen/agents/X/remote`); tell the user that the `setup` skill installs a `remote` that follows upgrades |
| `warning: unable to synchronize before/after the command` (or `after the job` from `--wait`) | The session stopped synchronizing during a flush, or `--timeout` expired | The command or job still ran, and its own status is reported; retry with `remote --flush`, and tell the user if it keeps failing |
| `synchronization stopped before the flush completed` (255 with `--flush`) | Same as above | Same as above |
| `unable to find command` (127) | Not on the remote `PATH` | See "Commands missing from the remote environment" |
| `remote: prologue <path> failed with exit status N` (126) | The prologue returned non-zero, had a syntax error, or exited | Inspect with `remote --no-prologue cat <path>`; repair a workspace override locally, preserving existing setup |
| `unable to access prologue` (126) | A prologue is missing or inaccessible, or an override is a dangling link | Use `--no-prologue` to inspect the reported path; repair the workspace override, or tell the user if their configured script is unavailable |
| `unable to access working directory` (126) | The corresponding directory doesn't exist remotely | See "Conflicts and unsynchronized content", or use `--cwd` |
| `is checked out through the opposite endpoint` (125) | The conflict was checked out from the other side, which alone can apply or discard it | Leave it and its paths alone; if it seems abandoned, ask the user to discard it on that side (`remote --conflict-discard <path>`) |
| `is already checked out in <dir>` (125) | The conflict has a workspace on this side, which may be another agent's or the user's resolution in progress | If you checked it out, do what the message says; otherwise leave it, or ask the user |
| `no job <id> exists on this endpoint` (125) | Wrong ID, or the job ended more than 7 days ago | `remote --jobs` lists the jobs |
| `job <id> was started at another synchronization root` (125) | The job belongs to another workspace's root on that system | Run from inside the workspace that started it, with the same `--node` |
| `job <id> ended without recording its exit status` (125 from `--wait`) | The job was killed with SIGKILL outside `remote`, or its system or container restarted | Read its log (shown by `remote --jobs`) and rerun it if needed; if jobs keep ending this way, see "Detached jobs" |
| `remote: job <id> is still running` after `timed out` (124 from `--wait`) | `--timeout` expired; the job wasn't affected. With `--tail N`, the last N lines so far were printed first | Wait or poll again, or `remote --kill <id>` |
| `warning: unable to follow the log of job <id>: ... is not a regular file` / `no such file or directory` / `was replaced since remote last read it` | The job logs to `/dev/null` or a device, or its log was deleted or replaced | Nothing; the wait continues and reports the job's status |
| `warning: the log of job <id> became shorter than the N bytes followed so far` | The log was truncated, such as by log rotation or another job started with the same `--log` | Following restarts at the log's beginning; check `remote --jobs` for another job writing the same log |
| `--timeout can't be combined with --detach` (125) | `--detach` returns as soon as the job starts | Limit the job itself: `remote --detach timeout 2h python train.py` |
| `unable to open log` (125) | `--log`'s directory doesn't exist on the other side, or the log is a FIFO, socket, or directory rather than a regular file or character device | Create the directory, or choose another path, such as a regular file or `/dev/null` |
| `unable to find the script's interpreter` (127) | Scripts without a `#!` line run with bash, which isn't on the other side's `PATH`, or the `#!` interpreter is missing | Add `#!/bin/sh` for POSIX scripts, or fix `PATH` (see "Commands missing from the remote environment") |
| `the script exceeds the size limit` (125) | `--script` takes at most 512 KiB | Save the script in the synced tree and run `remote bash <path>` |
| `unable to pull <path>: the session synchronizes it` (125) | `--pull` only copies ignored paths; synchronized ones arrive through synchronization | `remote --flush`; if the file is still missing, check for a conflict or problem warning |
| `... synchronizes some content beneath it, so remote doesn't pull it as a whole` (125) | The directory is ignored, but some content beneath it is unignored and synchronized | Pull the ignored files or directories beneath it instead |
| `... resolves to <path> through a symbolic link, and the session synchronizes that` (125) | An ignored local symbolic link among the path's parents leads into synchronized content, which `--pull` doesn't overwrite | Read the file with `remote cat`, or tell the user; `remote --ignores <path>` shows `synchronized as <path>` |
| `... synchronized by <session>, so remote doesn't write it` / `doesn't create it` (125) | Another session on this machine synchronizes the path, or a missing parent of it, so that session updates it | Leave it to that session, or read the remote copy with `remote cat`; tell the user if that session lacks the content |
| `... in only some Unicode normalization forms of its path and may synchronize it` (125) | An ignore pattern spells an accented name in only one Unicode normalization form, so the session may synchronize the name | Read it with `remote cat`, or ask the user to make the pattern match both forms, such as `caf*.txt` |
| `... aren't supported on Windows endpoints` / `... on Windows or AIX endpoints` (126) | Scripts need a POSIX system on the executing side, and detached jobs one other than AIX | Run commands instead, such as `remote powershell -Command ...` on Windows; on AIX, run long commands in the foreground |

Statuses 128+N mean that the remote command was killed by signal N.

## Which node and directory are used

Use `remote --nodes` to discover the nodes that the current workspace reaches,
then `remote --node <name> pwd` to check an execution directory. Ordinary pairs
expose alpha/beta; stars expose their configured names. With multiple peers,
select a node explicitly. Availability doesn't select a destination.

Independent pairs sharing one source root are ambiguous and should be declared
as a star. Outside all roots, an explicit node selection requires one
unambiguous source workspace on this system. `--cwd` overrides the target
working directory. See [nodes.md](nodes.md) for the nodes that each node of a
star reaches.

Old `--session`, `-s`, `--sessions`, and `MUTAGEN_REMOTE_SESSION` selectors fail
with a deprecated diagnostic. Unset the variable and use `--node`; don't retry
with another session identifier. A call pins its target, and a failure never
silently selects another node.

## Conflicts and unsynchronized content

After each flush, `remote` warns about content that it couldn't synchronize,
with paths relative to the current directory:

- `these conflicts aren't synchronized until resolved`: the path changed on
  both sides since the last synchronization, so neither copy propagates.
  `remote --diff` shows how the copies differ (`-` local, `+` remote). Resolve
  conflicts with the [conflict workflow](conflicts.md). If `remote --conflicts`
  says that the session's mode doesn't support resolution, or lists the
  conflict as one that remote can't resolve, first check whether it involves
  a directory. Checkout and apply reject directory conflicts, including
  existing workspaces; preserve the copies and report the conflict to the user
  for manual resolution. For other unsupported conflicts involving content
  that can't be synchronized or read, fix unreadable content if you can.
  Otherwise, copy both versions somewhere outside the synced tree first, put
  the content you want in one copy (merging both sides' changes if needed),
  delete the other copy (`rm <path>` or `remote rm <path>`), and run
  `remote --flush`. In a star, add the same `--node` to every `remote`
  command, such as `remote --node <node> cat <path>` from the center to back
  up the node's copy. In one-way-safe sessions, put the content in alpha's copy
  and delete beta's: synchronization copies alpha's copy over a deleted beta
  copy, but leaves beta's copy unsynchronized if alpha's is deleted, and never
  copies beta's changes to alpha. Check the result with `remote --diff <path>`.
  Nothing checks that the deleted copy is unchanged, so do this promptly. If
  it's unclear which changes to keep, show the user the diff and ask.
- `this content couldn't be synchronized`: the side in parentheses couldn't
  read or write the path, for example because of permissions. Fix it on that
  side if you can, or tell the user. These can hide conflicts: with nothing else
  to list, `remote --conflicts` then prints `Conflicts can't be ruled out` and
  exits with status 0, so it isn't the same as `No conflicts.`.
- `this content isn't synchronized, by design`: a Git-mode session left the path
  out on purpose, such as because of that side's own rules (see "Git on the
  other side"). It doesn't affect commands, and `remote --conflicts` can still
  print `No conflicts.`.

Ignored paths are never synchronized and aren't reported; if a file is missing
on one side without a warning, it's probably ignored. `remote --ignores` lists
the session's ignores, and `remote --ignores <path>...` checks paths (exit
status 1 if any is ignored); `possibly synchronized` and `synchronized as
<path> (through a symbolic link)` mean that the session may synchronize the
path, so `--pull` refuses it. In a Git-mode session, it also says what ignores
a path: `by Git rules` (`.gitignore` files or `.git/info/exclude`, read from
this side's copy; inside a nested repository, only its own rules apply) or
`Git mode never synchronizes .git entries`.
`remote --pull <path>...` copies ignored files,
directories, or symbolic links from the other side, replacing local files that
differ but never deleting local ones (it never writes inside a `.git`, and adds
one only where none exists); read single files with
`remote --no-flush cat` if you don't need a local copy. It also refuses paths that another session on
this machine synchronizes, but it only knows sessions that are connected and
run by this version of Mutagen or a later one, so don't pull into another
project's synchronized directories. If outputs that the user wants locally are
ignored, tell the user, who may want to stop ignoring them.

Each flush rescans both roots. An idle flush took about 0.02 seconds for 900
files and 0.2 seconds for 50,000 files on a local session, plus a few network
round trips over SSH, and longer for very large trees. That cost is small
compared to running outdated code, so use `--no-flush` only for commands that
read and write no synchronized files, never right after editing files, and
suggest that the user ignore large generated directories in the session.

If `remote` seems stuck before a command starts or after it finished, it's
usually synchronizing. Flushes that take over 3 seconds show their progress on
standard error: automatically on a terminal, and otherwise only with
`--progress`, which prints `remote:` lines when the phase changes and every 10
seconds. Add `--progress` (before the command) to runs in the background or
under a monitor. The final line says where the time went, such as
`remote: synchronized in 44s: scanning 31s; staging on alpha (local) 12s, 1 file, 5.0 MiB`:

- Long `scanning`: the trees are large, since every flush rescans both roots in
  full. Suggest that the user ignore large generated or data directories.
- Long `staging on <endpoint>`: changed files are being transferred to that
  endpoint (`local` or `remote` says which side), with their count and
  approximate size. Write large outputs to ignored paths and copy what's needed
  with `--pull`, or tell the user that the link is slow.
- Repeated phases mean that the session was already synchronizing other changes
  when the flush started.

`--progress=false` turns it off. If the other side's Mutagen doesn't report
phases, only the elapsed time is shown.

For a session that synchronizes a single file, run `remote --node <peer>
--diff` from outside its root, or pass the local file's absolute path after
`--diff`. File/directory conflicts are supported: children beneath a file are
treated as missing on that endpoint. Large reports may omit change details and
show an omitted count; use `remote --diff <path>` to compare specific omitted
files. `--timeout` also covers reading and hashing files during comparison.

## Commands missing from the remote environment

Remote commands inherit the Mutagen agent's non-interactive environment, so
`.bashrc` setup such as `conda init` usually hasn't run. Diagnose with
`remote sh -c 'echo "$PATH"; command -v python'`, and repeat it with
`--no-prologue` to see what the endpoint's prologue, if any, changes. Then pick
one:

- Use the prologue: it's sourced before the command is looked up and sees `-e`
  variables, so it may support selecting an environment (the example below
  reads `CONDA_ENV`).
- Activate inline:
  `remote sh -c 'eval "$(~/miniconda3/bin/conda shell.posix hook)" && conda activate torch && python train.py'`.
- Use an absolute path to the executable.

Avoid `-e PATH=$PATH`: your local shell expands it to the local `PATH`.

For repeated environment setup, create or edit `.remote-prologue.sh` at the
synchronization root. Inspect an existing file first and preserve its setup;
check the current prologue's effects before replacing them. No session change
or restart is needed. This POSIX shell script is sourced before each eligible
command and completely replaces the session's configured prologue. It needs
no executable permission.

Discover the executing side with
`remote --no-prologue sh -c 'printf "%s\n" "$MUTAGEN_REMOTE_ENDPOINT"'`.
`remote` supplies `alpha` or `beta` to scripts and commands, overriding inherited
values and values passed with `-e` or `--env-file`. Since the file synchronizes
to both endpoints, use this variable for setup that differs between them. In a
star, the file reaches every node, the center is alpha on every edge, and every
other node is beta, so branch on `MUTAGEN_REMOTE_NODE` with the configured node
names instead (see [nodes.md](nodes.md)):

```sh
# .remote-prologue.sh at the synchronization root
case "$MUTAGEN_REMOTE_ENDPOINT" in
  alpha)
    . "$HOME/venvs/local/bin/activate"
    ;;
  beta)
    eval "$("$HOME/miniconda3/bin/conda" shell.posix hook)"
    conda activate "${CONDA_ENV:-gpu}"
    ;;
esac
```

Adapt the paths and environments to what you have verified on each endpoint;
only add the branches that need setup. Shared initialization can go outside
the `case`. An empty file or a branch that does nothing still replaces the
configured prologue. Delete the override to restore the session default.

Validate edits with `remote sh -c 'command -v python; python --version'` (or the
relevant tool). The default flush transfers edits before execution; ignored
files, sync failures, or `--no-flush` can leave the executing copy outdated.
If the script fails, commands stop with status 126 and don't fall back to the
session default. Use `--no-prologue` for diagnosis and repair, then validate
with prologues enabled again.

Only the synchronization root is checked, including with `--cwd`; relative
paths inside the script use the command's working directory. `--no-prologue`
skips both workspace and configured scripts, as does submission from outside
the roots with an explicit `--node` and one unambiguous source workspace. Prologues aren't supported on Windows endpoints.

## Detached jobs

Run anything that takes long, or that must survive the session reconnecting, as
a detached job:

```sh
id=$(remote --detach --log train.log python train.py)   # prints only the ID
remote --jobs                  # state, running time, log, and command
remote --wait "$id" --follow 2>&1   # prints the log as it's written, then waits
remote --wait "$id" --tail 40 --timeout 300   # last 40 lines; 124 if running
remote --wait "$id"            # waits, synchronizes, exits with its status
remote --kill "$id"            # SIGTERM, then SIGKILL 5 seconds later
```

- Jobs run where commands would, with the prologue and environment options,
  but without input. `--log` is relative to the command's directory; without
  it, the log is in the other side's Mutagen data directory, at the path that
  `--jobs` shows (read it with `remote --no-flush tail <path>`). `remote` warns if the
  log is ignored, and so not synchronized. The log must be a regular file or
  a character device such as `/dev/null`, not a FIFO.
- `remote --kill` returns once every process in the job's process group has
  exited. Processes still running 5 seconds after SIGTERM, such as workers
  that ignore it, get SIGKILL; the status shown is the command's. Interrupting
  `remote --kill` doesn't cut that short, and repeating it doesn't send
  SIGTERM again. It never synchronizes; `--no-flush` is accepted and has no
  effect.
- A job ends when its command exits. Processes that the command leaves running
  in the background aren't part of the job afterwards: `--wait` doesn't wait
  for them and `--kill` doesn't terminate them. So have job scripts `wait` for
  the background processes they start. On Linux, `--jobs`, `--wait`, and
  `--kill` list those left running (`left running: <pid> <command>`), which
  `remote -- kill <pid>...` terminates; elsewhere, they only say that the
  job's process group may still have processes.
- `remote --wait "$id" --timeout 10m` bounds the wait (exit 124) without
  stopping the job. If the connection is lost while waiting, `remote` retries
  for a minute. `--wait` synchronizes afterwards, so the job's outputs are
  normally local when it returns. Its status is still the job's if that
  synchronization fails or leaves conflicts, so a successful job doesn't mean
  that its outputs arrived: check `--wait`'s `remote:` warnings first (see
  "Conflicts and unsynchronized content"). With large outputs, add
  `--progress` to see that synchronization.
- Add `--tail N` to `--wait` to print the final N log lines on standard
  output after the job ends, or, if `--timeout` expires while it runs, before
  exiting with 124. This reads the executing side's log directly, including
  ignored logs and the default log outside the synchronized tree. `--tail 0`
  leaves output unchanged; negative counts are rejected. Tails are limited to
  the last 1 MiB, with a warning if the requested lines exceed it. Missing,
  unreadable, or non-regular logs produce a warning without changing the
  job's exit status. Waiting without `--tail` or `--follow` doesn't print log
  contents.
- **Watching a job.** `remote --wait "$id" --follow` prints the log as it's
  written, from its beginning (`--tail N` starts with its last N lines,
  `--tail 0` with only new output), then ends like `--wait`: it synchronizes,
  prints `remote: job <id> exited with status N` on stderr, and exits with the
  job's status, so it needs no timeout. Run it in the background or under a
  line-based monitor and filter it, merging stderr so that the final status
  line and any warnings are seen too:
  `remote --wait "$id" --follow 2>&1 | grep --line-buffered -E 'loss|Error|^remote: '`.
  Output passes through unchanged, so progress bars that redraw with `\r`
  and no newline (such as tqdm's) don't reach line-based filters until a
  newline arrives; filter on lines the program prints. If the connection is
  lost, `remote` retries and resumes without repeating or skipping output.
  It warns if the log became shorter (it was truncated, or another job was
  started with the same `--log`) and then follows it from its beginning, and
  if the log was replaced while disconnected, which it then doesn't follow.
- **Polling without background commands.** `remote --wait "$id" --tail 20
  --timeout 300` waits up to 5 minutes. If the job ends, it prints the last
  20 lines, synchronizes, and exits with the job's status. If the job is
  still running, it prints the last 20 lines so far, says `job <id> is still
  running`, and exits with 124. Repeat it to check progress; `--timeout 1` is
  a quick peek. It returns up to a second early so that the tail arrives in
  time.
- A job is `lost` if it ended without recording its status. Jobs end with the
  machine or container that runs them, and service managers can end them too:
  stopping a Mutagen daemon that runs as a systemd service ends the jobs that
  it runs on its own machine, and logind's `KillUserProcesses` ends jobs on SSH
  hosts when the SSH connection closes. If jobs end early this way, tell the
  user.
- `--detach` works with `--script -` for multi-line jobs. Job state is kept for
  7 days after a job ends; `--jobs` only lists jobs started at the session's
  root.

## Scripts and quoting

`remote --script - <<'EOF'` followed by lines of code and `EOF` runs the code
on the other side exactly as written: the quoted delimiter keeps your shell
from expanding anything. Without a `#!` line the script runs with bash;
`#!/bin/sh`, `#!/usr/bin/env python3`, and similar lines select the
interpreter. Arguments after `-` (or after a local script file given instead of
`-`) are the script's, even ones that look like options. `$0` is a temporary
copy, so `$(dirname "$0")` doesn't find the script's siblings: run scripts that
are in the synced tree with `remote bash <path>` instead. With `-`, the
script's commands get no input. `remote bash -s <<'EOF'` also works for
foreground scripts, but commands in it that read input consume the rest of
the script, and it can't run detached.

## Commands that don't return

- The command is waiting for input: `remote` forwards stdin, so pass
  `< /dev/null` or use the program's non-interactive flags.
- A background process still holds stdout or stderr: `remote` waits for every
  process holding its output. Use `--detach` instead of starting background
  processes.
- Use `--timeout` to bound commands that might hang (in seconds, or with a
  unit such as `10m`); it exits with 124 and terminates the remote process
  group (SIGTERM, then SIGKILL 5 seconds later), without synchronizing
  afterwards.
- Commands are also terminated when the session stops synchronizing (see the
  lost connection above), but detached jobs keep running.

## Git on the other side

A session in Git mode (`remote --ignores` lists "Git rules") never
synchronizes `.git` as files, so the index problem below doesn't arise:

- Both sides have the repository at the session's root, at the same commit
  and branch, so `git status`, `git log`, `git diff`, and `git commit` work on
  either. A side without one gets it, with the other side's history and
  origin URL. When one side commits, amends, resets, or switches branches,
  the other moves `HEAD` and its branch there without touching files, and
  Mutagen copies the commits, so they needn't be pushed. Tags, stashes, the
  index, and configuration stay per side. Staged changes on the
  following side stay staged where Git can keep them; otherwise `remote` warns
  that they were unstaged.
- If `git` there still fails with `not a git repository`, or reports a
  repository in a directory above the session's root, the installed release
  predates this: compute what you need locally and pass it in, as below.
- `HEAD` waits, with a warning, while a rebase, merge, cherry-pick, or a
  commit whose message is being edited is in progress on either side, and
  while the following side has another branch of the same name with commits
  the target lacks (the warning names it; tell the user).
- Commit on one side at a time. If both sides commit before either follows
  and neither commit contains the other, or they switch to different
  branches, `remote --conflicts` lists a repository conflict and files keep
  synchronizing, but neither `HEAD` moves. Resolve it on one side with the
  commands that the listing prints: `git reset <the other side's commit>`
  (after a `git switch` if the branches differ), which keeps every file, then
  commit again; ask the user first if the commits
  matter to them. Two-way-resolved sessions follow alpha's commit instead,
  once the sides have agreed at least once.
- Other branches are synchronized with their commits too, so creating, moving,
  renaming, or deleting a branch on one side does the same on the other (only on
  beta, in one-way modes). Don't delete a branch on one side to clean up only
  that side. Branches that match the session's `ignore.branches` patterns, such
  as `local/*`, stay on their side, and while one of them is checked out, `HEAD`
  isn't synchronized, with a warning. If a branch isn't on the other side, check
  whether it's ignored, or whether the installed release predates this.
- If both sides commit on such a branch, `remote --conflicts` lists it with the
  commands that resolve it: merge the other side's commit, or move one side's
  branch to the other's commit, which gives up its commits, so ask the user
  first. A branch that's checked out in a linked worktree (`git worktree`) isn't
  changed there: `remote` reports the worktree.
- A submodule (a nested repository with a commit checked out and an origin)
  has its files synchronized like any others, uncommitted changes included, and
  a repository of its own on each side, whose `.git` isn't synchronized:
  branches, stashes, and unpushed commits stay where they are, and `git` works
  in it on both sides. When one side checks out another commit, the other moves
  its detached `HEAD` there without touching files, fetching the commit from
  the origin in the background if it has to (it needs `git`, network access,
  and read access to the repository). Staged changes there stay staged where
  Git can keep them; otherwise `remote` warns that they were unstaged. Until a
  commit is pushed, the other side's `HEAD` stays behind and `remote` warns,
  but the files still arrive, so commands see them; only `git` there reports
  another commit and changes. Tell the user if Git state matters there, and
  never push for them without asking.
  `HEAD` also waits, with a warning, while a Git operation is in progress on
  that side, such as a merge, a rebase, or a commit whose message is being
  edited, and follows once it's finished or aborted.
- A side without the submodule gets a clone from its origin, and the flush
  waits until the clone has the other side's changes and nested submodules.
  Clones and fetches only use `https`, `http`, `ssh`, and `git` URLs, so a
  submodule whose origin is a local path or a `file://` URL fails with
  `transport 'file' not allowed`: tell the user it needs such an origin.
- If both sides check out different commits, two-way-safe sessions synchronize
  nothing in the submodule until both have the same commit checked out, and
  one-way-safe sessions synchronize its files but not its commit; both list a
  conflict in `remote --conflicts`. Two-way-resolved sessions follow alpha's
  commit instead. `remote` can't resolve the conflict: tell the user to check
  out the same commit on both sides, or to delete the submodule on the side
  whose commit and changes should be discarded (beta, in one-way-safe
  sessions), which then gets a clone. Once both have the same commit, a file
  that `git` there reports as changed (modified, deleted, or untracked) on only
  one side propagates from it, even if the commit changed that file; only a
  file changed on both sides is an ordinary file conflict.
- Deleting a submodule isn't synchronized: the side that still has it reports
  a problem, and the user removes it there by hand. In one-way-replica
  sessions, beta reports the same problem for a submodule that alpha has only
  as an empty directory (not initialized there).
- Inside a nested repository, only its own `.gitignore` files and exclude file
  apply, as for `git` run in it; the rules above it only decide whether the
  whole directory is ignored. Nested repositories without a commit or an origin
  are synchronized as ordinary directories, without their `.git`.
- Clones that the session makes use the other side's line ending settings.
  Existing checkouts with different `core.autocrlf` settings differ in every
  text file and conflict; suggest pinning line endings in `.gitattributes`.
- Tracked files that `.gitignore` ignores aren't synchronized; the side with
  the repository reports a problem that names the pattern to unignore them.
  Suggest it to the user rather than editing `mutagen.yml` yourself.
- Each side applies its own rules to what it receives, including paths that it
  doesn't have yet, so the `.git/info/exclude` of a repository on one side keeps
  the other side's copies of what it excludes away. `remote` warns (`ignored by
  this endpoint's own rules`): the path isn't written, while the rest of its
  directory still arrives, and so do `.gitignore` files themselves. This is by
  design and doesn't affect commands. If the file is needed on that side,
  `remote --pull <path>` there copies it, or suggest the pattern in the warning
  to the user. If that side already has the path, there's no warning, since the
  session simply doesn't track it.
- In one-way-replica sessions, beta keeps content that its rules ignored until
  a change of rules exposed it, with a problem (`isn't removed or overwritten
  automatically, since rules ignored it`). Never delete it yourself: tell the
  user, who deletes it on beta or ignores it again there (in beta's
  `.git/info/exclude`, or with `ignore.paths`).
- If a rule file can't be read, the session reports a problem, doesn't
  synchronize that file's directory until it's fixed, and `--pull` refuses to
  write there. The same goes for a rule file too large or complex to parse
  (`exceeds the rule file complexity limit`).

The rest of this section is for sessions that synchronize `.git`.

Mutagen doesn't synchronize modification times, so when `.git` is synchronized
(the session doesn't set `ignore.vcs`), the index never matches the other
side's files. Git commands that refresh the index then rewrite `.git/index`,
which synchronizes back, where local Git rewrites it again; rewrites on both
sides at once, such as by an editor's background `git status`, conflict. With
Git 2.53:

- `git status`, `git diff`, and `git describe --dirty` rewrite the index.
  `GIT_OPTIONAL_LOCKS=0` (or `git --no-optional-locks`) prevents it for
  `git status` only.
- `git rev-parse`, `git log`, and `git describe` without `--dirty` don't.

Compute Git state locally and pass it in, where local expansion is what you
want: `remote -e GIT_REV="$(git describe --always --dirty)" python train.py`.
If code on the other side must check for changes itself (such as experiment
tracking that records the revision), use
`GIT_OPTIONAL_LOCKS=0 git status --porcelain --untracked-files=no`, which is
empty for a clean tree, rather than `git describe --dirty`, for example by
exporting `GIT_OPTIONAL_LOCKS=0` in the prologue. Tools that run Git
internally, such as setuptools-scm, may still rewrite the index. If the other
side doesn't need the repository, suggest that the user set `ignore.vcs: true`.

## Execution paths and missing local outputs

`remote --nodes` reads daemon metadata for node hosts, roots, paths, and
availability. It neither executes commands nor synchronizes files.
`~/` is the target user's home. Use `remote --node <name> pwd` to resolve its
execution directory; this performs normal synchronization and execution.

Quote remote home paths, such as `remote -C '~/project' pwd`. If an absolute
`-C` path under your local home is missing on the executor, remote suggests
quoting `~` if that was your intent. It cannot detect prior shell expansion and
doesn't rewrite paths. Directory errors, including failed `~user` expansion,
exit with 126.

For a path missing locally, `remote --ignores` reports `not present locally`
and conditional file/directory results, without guessing its remote type.
Either candidate being ignored gives status 1; local access failures are errors.

`remote --pull` preserves regular-file mtime (including recursive files),
truncated to whole seconds, so a copy is never newer than its source. It uses
the executing endpoint's clock, so clock skew is retained. Files whose contents
match but times differ are atomically replaced, keeping their local permissions,
and counted as `metadata updated`; repeated pulls with matching content/time
are unchanged. Other added or replaced files get default permissions.
Directory/link timestamps and atime/ctime aren't preserved.
