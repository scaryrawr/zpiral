# Samply captures

These captures compare the MultitouchSupport/CoreFoundation dynamic loader calls
before and after caching the `MtApi` handle and loading the default run loop mode
with `CFStringCreateWithCString`.

Both captures were recorded with a dev build at 10 kHz, `--main-thread-only`,
`--reuse-threads`, and `DYLD_PRINT_APIS=1` over 60 harness-driven starts. The
harness sends `SIGTERM` and waits for each `zpiral` process to exit.

- `before.json.gz` + `before.json.syms.json`: pre-fix code. `dlopen` appears under
  both `MtApi.load` and `load_default_run_loop_mode`; there are no `dlclose`
  samples.
- `after.json.gz` + `after.json.syms.json`: post-fix code. `dlopen` appears under
  `MtApi.load` and `dlclose` appears under `MtApi.close` via graceful signal
  shutdown.
- `before-firefox.png`: Firefox Profiler with `dlopen` highlighted under both
  old loader call sites.
- `after-firefox.png`: Firefox Profiler with `MtApi` highlighted, showing both
  `MtApi.load` and `MtApi.close` and their expanded `dlopen` / `dlclose` rows.
- `after-dlclose-firefox.png`: Firefox Profiler filtered to `dlclose`.

`DYLD_PRINT_APIS` logs from the 60-run capture runs showed:

| Build | runs | `dlopen(MultitouchSupport)` | explicit `dlopen(CoreFoundation)` | `dlclose` |
|---|---:|---:|---:|---:|
| Before | 60 | 120 (2/run) | 60 (1/run) | 0 |
| After | 60 | 60 (1/run) | 0 | 60 (1/run, paired) |

`zpiral` now watches `SIGINT`/`SIGTERM`/`SIGHUP`/`SIGQUIT`, breaks out of the run
loop, and runs defers in reverse order so `MtApi.close` closes the cached
MultitouchSupport handle on shutdown.

## Touch gesture handling flame graph

`touch-gestures.json.gz` (+ `.syms.json`) is a Samply capture of a temporary dev-build
harness calling the real `State.process_frame` path for 800,000 synthetic frames.
Each frame evaluates 16 configured gesture events against 5 synthetic fingers with
size-threshold filtering enabled. `touch-gestures-firefox.png` is the Firefox
Profiler Flame Graph view filtered with `process_frame`; `touch-gestures-flamegraph.png`
is a cropped, 2x view of the stack bars.

After optimizing gesture matching, direction counts are computed once per unique
size threshold per frame and each event just looks up its gesture count. The same
800,000-frame dev-build workload went from 0.71s to 0.16s of user CPU (~4.4x faster).
The updated stack shows:

`profile_touch` → `State.process_frame` → `count_motions` →
`motion_meets_size_threshold`, with `DirectionCounts.for_gesture` handling the
per-event lookup branch.
