# 2026-12-06: freeze at startup (one-off, not the RAM fault)

**Reported:** Dota froze right after launch instead of crashing. **Outcome:** one startup freeze + crash at 06:20,
then a relaunch at 06:24 ran ~47 min with no problem. RAM still at DDR4-2400 (no BIOS change, no package
updates since 2026-11-27).

## The 06:15–06:20 failure (before this capture started; from the Steam log and systemd-coredump)
| Time | Event |
|---|---|
| 06:15:41 | Dota starts (PID 9897), libraries load |
| 06:15:55–06:19:19 | **3.5 min of no output from the game**: this is the freeze |
| 06:19:19 | Panorama logs 26× `Video playback error (1): Failed to initialize manifest` and `videoplayer.cpp (233) : !m_strURL.IsEmpty() …` (videos requested with an empty URL) |
| 06:20:14 | SIGSEGV in `_V_strncmp` (libtier0) called from `libpanorama.so`; breakpad uploaded the dump to Valve |

`./analyze-core.sh 9897`: `segfault at 0 … error 4`, `SEGV_MAPERR`, `rdi = 0x0`, faulting instruction
`movzbl (%rdi,%rax,1),%ecx`. A **plain NULL string** passed to `strncmp`.

**Not the bit-60 RAM fault:**
- no register with a stray high bit; the address is exactly 0, not a non-canonical `0x1000…` pointer
- page fault (`SEGV_MAPERR`), not a general protection fault
- no `NVRM: Xid`, no `DEVICE_LOST`

Most likely a Panorama (UI) bug or a missing/stale video asset in the current Dota build. If it comes back,
try Steam → Dota 2 → Properties → Installed Files → **Verify integrity of game files**.
If it happens while running, do not kill the game at once: snapshot the threads first (`/proc/<pid>/task/*/wchan`,
or `gdb -p <pid> -batch -ex 'thread apply all bt'`).

## This capture (06:23–07:11)
- 06:24:07 Dota starts (PID 22488) and runs ~47 min. No segfault, no Xid, no coredump.
- `process-watch.log` lists a `gdb` line at 06:24:23: that was `analyze-core.sh` reading the old core, matched
  because its command line contains the Dota path. `capture.sh` now only matches the game binary itself.

## Files
Committed: `NOTES.md`, `coredump-9897-info.txt`, `gdb-core-9897.txt`, `nvidia-smi-1s.csv`, `cpu-sensors-5s.log`,
`process-watch.log`, `system-snapshot.txt`. Local only: `dumps/`, `journal-follow.log`, `steam-logs-follow.log`.
