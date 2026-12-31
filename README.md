# exlpo 14.05 — PS4 WebKit exploit host (USER)

## Credits

- **mansoor0x** — original userland + kernel exploit (`exlpo`): WebKit CSSFontFace UAF, DCE race, fake socket/file, kernel R/W, root and payload. All credit for the original exploit is his.
  - https://github.com/mansoor0x/exlpo
- **SiSTRo** — GoldHEN 2.4b19.3.
- **xiBryan** — fork, fixes and optimizations (this version).

We did not write the original exploit; we only fixed bugs and optimized it.

## Fixes

- **LOGSOCK**: `connect()` to `127.0.0.1:1` (fails immediately, no TCP timeout stall).
- **sigprocmask** (syscall 340) before DCE ioctls on park workers, main and rigs — avoids the `0x50ECE9` NULL deref panic.
- **FIX0 (P14)**: kernel ROP zeroes `fd_ofiles[1]` and `[2]` right after `procAddr` in STAGE14.
- **MOVFD**: moves the fake file from fd3 to a free fd (`dup(3)` + `close(3)` + `dup(logFd)`) and restores fd3 with a valid socket; STAGE14 uses `qFd` (0x81). `dup2` is blocked by PS4 policy (EPERM).
- **USER build**: no logs, beacons or telemetry; no AppCache.
- **Speed (P0–P12)**: native `indexOf` scan, async goldhen preload, early park worker spawn, batched scans/writes/spray/HIMAP, `wireAll` in `rpc_worker.js`, 35 parkRigs cap, enum to `0x212000000`.
- **Clean UI**: steps, state, timer, stopcard and START.

## Files

| File | Size | MD5 |
|---|---:|---|
| `index.html` | 160,591 B | `a61f0ef8ff45892d22dc0a1ea08bc537` |
| `rpc_worker.js` | 5,636 B | `988b64e2c6d7a0c17e320a6c8ebb2a31` |
| `goldhen.bin` | 326,808 B | `b07dd4ad3bee3da35b1a54be933ee8fd` |
| `f.ttf` | 32,768 B | `652a4dad351ad8b991ac8a342bbf60a4` |

Open `index.html` on PS4 (clean boot) and click **START**.
