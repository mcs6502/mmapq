# Porting to macOS (Darwin) — plan

Status: **plan, not implemented.** This document records what the 0.2.0 code
base actually depends on, where the Linux-only surface is, and what a port
would touch. Nothing here changes the on-disk format, the public API, or the
frozen feature set — the port is confined to the platform layer and the
runtime's shutdown path.

## Why the gate exists, and why it is wider than the code

Three places refuse non-Linux builds outright:

| Site | What it does |
|---|---|
| `include/mmap_platform.h` (`#if !defined(__linux__)`) | `#error "mmapq supports Linux only"` |
| `include/mmap_platform.h` (top) | Requires `-D_GNU_SOURCE` on Linux |
| `CMakeLists.txt` (`if(NOT CMAKE_SYSTEM_NAME STREQUAL "Linux")`) | `FATAL_ERROR "mmapq supports Linux only"` |

An audit of the actual syscall surface shows the gate overstates the Linux
coupling. The hot path is memory-mapped files plus lock-free atomics; the
only OS services used anywhere are:

- `mmap`/`munmap` with `MAP_SHARED`, `ftruncate`, `pread`/`pwrite` — POSIX,
  correct on APFS (zero-fill on first access and cross-process `MAP_SHARED`
  coherence hold on Darwin).
- pthreads: mutex, condvar, one-shots in `src/runtime.c` — portable except
  the three items below.
- `clock_gettime(CLOCK_MONOTONIC)`, `sched_yield`, `nanosleep`,
  `strdup`, `sysconf(_SC_PAGESIZE)` — all POSIX.
- No `epoll`, `eventfd`, `futex`, `fallocate`, `inotify`, `memfd`, `/proc`
  or `/sys` reads anywhere in `src/` or `include/`. The mapper runtime
  waits on a condvar, not an eventfd.

On-disk atomics: the documented guarantees (x86-64 `LOCK CMPXCHG`, ARM64
CASAL) hold unchanged on Apple Silicon and Intel Macs. The file format is
untouched by the port; a queue written on Linux reads on macOS and vice
versa.

## The four real gaps

### 1. The gates themselves — trivial

Remove (or condition) the `#error` in `mmap_platform.h` and the
`FATAL_ERROR` in `CMakeLists.txt` for `__APPLE__`. The `-D_GNU_SOURCE`
requirement is Linux-specific (it exists for `pthread_setname_np` and
`pthread_setaffinity_np`); the build simply does not define it on Darwin.
`CMAKE_C_EXTENSIONS ON` (gnu11) is harmless under Apple clang.

### 2. `pthread_setname_np` signature — one `#ifdef`

Linux: `pthread_setname_np(thread, name)`. Darwin:
`pthread_setname_np(name)` — names the calling thread only, no thread
argument, no return value. `mmapq_thread_set_name` in
`mmap_platform.h` needs a `#if defined(__APPLE__)` branch. Call sites name
their own threads, so the narrower Darwin contract is sufficient.

### 3. `pthread_timedjoin_np` — GNU-only, replaceable

`src/runtime.c` (`mmapq_runtime_close`) uses `pthread_timedjoin_np` to bound
the join of the mapper thread by a remaining-time budget (audit C-02: an
unconditional join could hang `close()` forever). Darwin has no timed join.
The surrounding code already contains the degrade path this needs: it
re-checks `rt->thread_done` and detaches on timeout. The Darwin shim is:

- if `thread_done` is observed (or the bounded `close_cond` wait, below,
  observes it), plain `pthread_join` — it returns immediately for an exited
  thread;
- otherwise detach, exactly as the Linux path does today.

No timed-join primitive is required; the condvar wait supplies the deadline.

### 4. Condvar clock — the fiddly one

`src/runtime.c` creates the mapper's close condvar with
`pthread_condattr_setclock(&cond_attr, CLOCK_MONOTONIC)`. Darwin's
`pthread_condattr_setclock` does not accept `CLOCK_MONOTONIC` (Darwin
condvars wait on `CLOCK_REALTIME` only). Two sites compute absolute
`struct timespec` deadlines from a monotonic deadline and must be adapted:

- the bounded close wait (`mmapq_runtime_close`, `pthread_cond_timedwait`);
- the timed join's remaining-budget conversion (already converts
  monotonic→realtime for `pthread_timedjoin_np` — the same conversion, so
  Darwin needs it in one more place, not a new kind of place).

Recommended shape: a platform helper —
`mmapq_cond_abstime(uint64_t deadline_monotonic_ns, struct timespec *out)` —
that emits a monotonic abstime on Linux and a realtime-converted abstime on
Darwin (read `CLOCK_REALTIME` once, add the remaining budget; the
conversion code at the timed-join site is the template). Both call sites
use the helper; Linux behaviour is bit-identical to today's.

## What does not get ported

- **Thread affinity.** Darwin has no affinity API; the existing no-op
  (`mmapq_thread_set_affinity_of` returns 0) stands. Benchmarks on macOS
  run unpinned — dev-loop quality, not comparable to pinned Linux numbers.
- **Performance parity.** `/tmp` on macOS is APFS, not tmpfs; page-fault
  costs and page-cache behaviour differ. The 0.2.0 performance figures
  remain Linux-only claims.
- **Any format, API, or tuning change.** The Anti-Pattern Ledger and the
  layout contracts are untouched; region sizes, header encoding, and the
  wire format are identical on both platforms.

## Verification plan

```bash
make                        # static library + binaries
./scripts/test.sh           # normal + release-flags loops
./scripts/test.sh --asan    # AddressSanitizer (supported on Apple clang)
```

Then the suite the port can break specifically:

- `test/test_crash_composition.c` and `test/multiprocess/` — cross-process
  `MAP_SHARED` coherence and torn-tail recovery are where a platform
  difference would first show.
- The runtime close path: force the join-timeout branch (a wedged
  executable) and check the detach-and-leak path on Darwin, plus that a
  healthy close never detaches.
- A long-running soak with the mapper idle, to catch any
  realtime-conversion error in the condvar deadline (an error there shows
  up as spurious immediate timeouts, i.e. premature detaches).

The torture suite (`torture/`) runs after the unit suite is green.

## Ecosystem follow-ups

- **mmapq-rs**: no source changes — `build.rs` compiles the C mirror
  (vendored in `c/`) with `cc`, which picks Apple clang; the Rust layer has
  no Linux-only cfgs. The submodule mirror must be updated in the same
  change that lands the C port.
- **mmapq-py**: setup.py compiles the same C sources; expect no changes
  beyond a build matrix entry.
- **Downstream consumers** (e.g. wire-gauge's `backend-mmapq`): flip their
  `cfg(target_os = "linux")` gates to include `target_os = "macos"` after
  this lands; until then they keep their stub behaviour on macOS.
