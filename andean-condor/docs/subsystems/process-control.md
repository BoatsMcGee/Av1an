# Process Control and Cancellation

Two-stage cancellation, owned child processes, and atomic output publication.

## Cancellation

One `Cancellation` token per job; clones share state.

| State | Entered by | Effect |
|---|---|---|
| Running | `Cancellation::default()` | new work admitted |
| Graceful | first `request()` | no new scenes admitted; admitted scenes finish every pass |
| Forced | second `request()` | feeds stop, owned child trees are killed, waiters wake |

Transition is monotonic and saturating. The legacy `Arc<AtomicBool>` can only
request graceful shutdown.

| Call | Use at |
|---|---|
| `check()` | scene/sequence boundaries |
| `check_forced()` | inside active work (only force stops it) |
| `admit()` | once per scene; keep that view for its manual passes |
| `is_cancelled()` / `is_forced()` | polling |
| `forced()` | channel receive that should abort on force |
| `send(tx, value)` | channel send that aborts on force |
| `publish(commit)` | short critical section (rename, result enqueue) |

Rules:

- Never include child waits, decoding or callbacks inside `publish`.
- Errors carry `Cancelled::Graceful` or `Cancelled::Forced` as typed causes.
- No signal handlers are installed by the library; the embedding application owns them.

## Owned child processes

`core/process.rs::OwnedProcess` wraps every encoder, filter and muxer child.

| Platform | Mechanism |
|---|---|
| Unix | own process group (`process_group(0)`); `waitid(WNOWAIT)` verifies ownership; `SIGKILL` to `-pid` and `pid` |
| Windows | create suspended → assign to a kill-on-close Job Object → resume |

- A missing exec, or `SIGCHLD` set to `SIG_IGN`/`SA_NOCLDWAIT`, fails before
  spawn (external reaping would break ownership).
- `drop` kills the tree and reaps the direct child; `wait()` reports OS cleanup
  failures instead of hiding them.
- Child stdin must be piped or null: inherited TTY input can stop a background
  group.
- Native plugin calls already running cannot be preempted; they are allowed to
  finish.

## Output guards

`InterruptedOutput` owns a path it created. On forced shutdown it deletes the
file; `complete()` publishes the unit under the token, so "renamed" and
"cancelled" cannot both be true.

`core/output.rs`:

| Function | Guarantees |
|---|---|
| `admit_output` | rejects symlinks, aliases of declared sources (same inode/handle), existing files without consent, missing parent (when required) |
| `resolve_path` | resolves each existing component before interpreting `..` |
| `persist_output` | `persist` or `persist_noclobber`; a late file is never overwritten without consent |

## Error types

| Type | Meaning |
|---|---|
| `Cancelled::{Graceful, Forced}` | typed cancellation cause |
| `CaughtPanic` | worker thread panic with operation name |
| `EncoderProcessError` | per-pipe failures plus captured stdout/stderr |
| `InputError`, `VapourSynthError`, `SceneConcatenatorError`, … | per-domain failures |

## Files

| Path | Responsibility |
|---|---|
| `utils/cancellation.rs` | token, states, publish, send, process registry |
| `core/process.rs` | owned process, kill/reap, `InterruptedOutput` |
| `core/process/windows.rs` | suspended creation, Job Objects |
| `core/output.rs` | admission, path resolution, persisting |
| `utils/semaphore.rs` | worker and finished-scene permits |
