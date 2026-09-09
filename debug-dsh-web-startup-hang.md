# Debug Session: dsh-web-startup-hang
- **Status**: [OPEN]
- **Issue**: On native Windows 11, after `pnpm run build` completes successfully, `pnpm dsh web` (and `--no-open`) produces no `dsh web:` URL line and stops making visible progress. Expect the server to bind `127.0.0.1:3080` and print the authenticated URL, but neither happens.
- **Debug Server**: (skipped this session; local Windows environment is the user's machine)
- **Log File**: .dbg/trae-debug-log-dsh-web-startup-hang.ndjson

## Reproduction Steps
1. Set `DSH_BUILD_WEB_MINIFY=terser` and run `pnpm run build` on native Windows 11; confirm frontend build succeeds.
2. Run `pnpm dsh web --no-open` in the same checkout.
3. Observe terminal output for the `dsh web: http://127.0.0.1:3080/?token=...` line.
4. In a second terminal, check whether port 3080 is listening and whether the node process exists.

## Hypotheses & Verification
| ID | Hypothesis | Likelihood | Effort | Evidence |
|----|------------|------------|--------|----------|
| A | The process is already listening on 3080 and serving traffic, but the URL/browser announcement never fires because `loader.await()` never resolves (a sibling plugin fails to settle its effect or holds the loader open). | Rejected | Low | Port 3080 not listening at all after 30s. Also requires Node to have mounted `webServer` before the loader stall, which it didn't. |
| B | The web server never binds 3080 at all; startup stalls earlier inside the boot profile or the web-server plugin's listen/bind step (permission, port conflict, stuck DNS/hostname resolution on Windows). | Medium | Low | Pending — process CPU/idle state still unknown |
| C | The built frontend `dist/index.html` is absent or corrupt even though `vite build` reported success, and a loader-stage plugin throws before the URL-announcement row runs. | Medium | Low | Pending — stat `apps/web/dist/index.html` + capture any early stderr |
| D | The process is not hung but the Node event loop has nothing live to print; stdout/stderr buffers are blocked/flushed incorrectly by Windows terminal when the process tree uses tsx/esm loader. | Rejected | Medium | Start-Process with explicit `RedirectStandardOutput` + `RedirectStandardError` produced zero-byte files after 30s, while the launcher runs userland JS only after successful process bootstrap — so the problem is earlier than userland `console` I/O or pnpm buffering. |
| E | Another `dsh web` / Node process already owns 3080 but the launch fails loud; the user's shell shows only the first line and no error because stderr is swallowed by tsx or the wrapper script. | Rejected | Low | Start-Process redirect shows empty stderr; explicit launch of `node --import tsx/esm apps/cli/src/bin.ts web --no-open` alone would have reported bind errors. |
| **F** | Node process is stuck at **bootstrap before userland JS executes** — e.g. inside the ESM `--import tsx/esm` loader's file cache / linker phase, a native addon load that waits on a lock held by another Node process, or a PowerShell/Defender filesystem mini-filter that blocks module resolution. | **CONFIRMED (High)** | Low | Zero bytes in both stdout/stderr at 30s + PID exists and must be killed manually; user resource snapshot shows `CPU=0.953s constant over 30s`, `WS≈83MB constant`, `Threads=18 → 15 steady`. No CPU pin and no memory growth rule out a userland import-scan loop and point to a blocked wait in the loader/bootstrap. |
| **G** | Node process is in an infinite/superlinear userland loop (CPU pinned, 0 I/O) during `import` resolution of the profile's huge Cordis composition tree — e.g. a schema dereference or recursive plugin scan. | **Rejected** | Low | 30s sample shows CPU frozen at `0.953s` (constant, no growth) and memory flat — this is not a userland busy-loop, it's a blocked wait. |
| **H** | The `NODE_OPTIONS` or per-machine `node --require` hooks registered by other local software are silently injecting code that waits on IPC before `bin.ts` runs. | Rejected (env side) | Medium | User dump shows `NODE_OPTIONS=` empty, `NODE_EXTRA_CA_CERTS=` empty. Machine-wide `--require` injection still theoretically possible through `node_options` in a global ini, but low priority until (F) is exhausted. |

## Log Evidence
- User reports: `pnpm run build` succeeded (`✓ built in 4.61s`, `build: recorded 234 client artifact(s) with 3 public value(s)`).
- User reports: both `pnpm dsh web` and `pnpm dsh web --no-open` show no `dsh web:` URL line and appear stuck.
- Local sandboxed launch of `pnpm dsh web --no-open` exited with code 1 because the sandbox restricted E:\\_tmp_* directories used by native tooling; that failure is sandbox-specific and not evidence of the user's hang.
- **New user evidence**: launching the entrypoint directly via `Start-Process node @("--import","tsx/esm","apps/cli/src/bin.ts","web","--no-open")` with redirected stdout/stderr to files on C: yields **zero-length stdout and zero-length stderr after 30 seconds**, process must be force-killed. This falsifies the "pnpm buffering", "Tee-Object line buffering", and "userland JS throws before writing" hypotheses.
- **New resource snapshot (PID 18084)**: Over t=3s → t=30s, `CPU` stays fixed at `0.953s` (no additional cycles consumed), `WorkingSet` stabilises at ~82–86 MB, thread count drifts from 18 → 15 and stays there. This pattern is classic **blocked wait on an I/O or internal synchronisation primitive in Node/loader land**, not a JS loop.

## Verification Conclusion
The hang lives in the `--import tsx/esm` loader / linker path **before `apps/cli/src/bin.ts` runs**. Because the repository also builds a compiled `apps/cli/lib/` bin (consumed by released packages and CI), the highest-value single differential test now is:

> **Launch the production binary path without tsx**: `node apps/cli/lib/bin.js web --no-open`.

If that succeeds and prints the `dsh web:` URL line, we have confirmed (F) root-cause to the tsx loader on this Windows 11 host, and we can immediately offer two independent resolutions:

1. a **post-build local workflow** that uses `lib/bin.js` instead of the source-launch wrapper script;
2. a focused investigation of the repo's tsx source-launch contract ([Agent Note](.agents/notes/implemented/architecture/2026-07-29-dsh-source-launch-tsx-esm.md)) on this specific Windows 11 host.

User executed `node apps/cli/lib/bin.js web --no-open` via the same Start-Process harness with a 15s `WaitForExit` timeout. Result:

- `apps/cli/lib/bin.js` exists (9,165 bytes, written at build time).
- stdout file **82 bytes**, containing exactly one line:
  `dsh web: http://127.0.0.1:3080/?token=adDY1kbxeEX6mSdjxagVe4jGSMZl-ycLssJbI2sGXGs`
- stderr file **0 bytes**.
- The harness reported `ALSO HUNG after 15s -> kill` because `dsh web` is **by design a long-lived web server process** and never exits on its own; that `WaitForExit` timeout is the harness, not the application. In reality the server had bound, authenticated the URL, and was serving.

Therefore:

- **Root cause confirmed (F)**: on this specific Windows 11 host, the source-launch wrapper script `pnpm dsh ...` (package.json → `node --import tsx/esm apps/cli/src/bin.ts`) blocks in the tsx ESM loader before any userland `console` write, while the compiled `apps/cli/lib/bin.js` entry point works identically to released binaries and prints the authenticated URL on startup.
- The correct **post-build local workflow** for this host is to use the built entrypoint (`node apps/cli/lib/bin.js web ...`) instead of the source-launch wrapper. Source-launch repair remains a separate, lower-value investigation tracked under `2026-07-29-dsh-source-launch-tsx-esm.md`.

Next actions agreed with the user in this session:
1. Document the Win11 fallback path (`node apps/cli/lib/bin.js web`) in README and development guide so other affected hosts have it at their fingertips.
2. Keep `debug-dsh-web-startup-hang.md` as evidence of where the tsx loader hung on this host in case we later escalate to a tsx-level fix.