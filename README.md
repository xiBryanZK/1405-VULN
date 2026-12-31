# exlpo 14.05 — PS4 WebKit exploit host (USER)

Static host for **PS4 14.05** (14.050.001) with the **USER** build of the
exploit (single page + payload + worker). Ready to be hosted on **GitHub
Pages** or any static HTTP server.

> **Main credit:** the original userland and kernel exploit is by
> **mansoor0x**. This repository is only a fork with bug fixes, optimizations
> and a cleaner hosting build. All credit for the original technique (WebKit
> CSSFontFace UAF, DCE race, fake socket/fake file, kernel R/W, root and
> payload chain) belongs to him.

## Credits

- **mansoor0x** — original **`exlpo`** exploit (userland + kernel): WebKit
  CSSFontFace UAF, DCE race, fake socket/fake file, kernel R/W, root and
  payload execution.
  - Upstream: https://github.com/mansoor0x/exlpo
  - X: [@ZeroMan_1](https://x.com/ZeroMan_1)
- **SiSTRo** — **GoldHEN** (`goldhen.bin` 2.4b19.3).
- **xiBryan** — fork, stability/performance fixes and packaging of this USER
  build for hosting.

This repository **does not claim authorship of the original exploit**; we only
fixed bugs and optimized what mansoor0x already built.

## Fixes and improvements in the xiBryan fork

- **LOGSOCK no longer stalls**: `connect()` now targets `127.0.0.1:1` (loopback,
  fails immediately with ECONNREFUSED) instead of the old hardcoded IP that
  could wait minutes for a TCP timeout.
- **DCE race kernel panic fix (`sigprocmask`)**: blocks signals with
  `sigprocmask` (syscall 340, `SIG_SETMASK`, 16×`0xff` mask) before the DCE
  ioctls in the park workers, main thread and rigs. This avoids the
  `sub_51C760` error path when a signal (`EINTR`/`ERESTART`) interrupts the
  `msleep`, which caused a NULL deref at `0x50ECE9` and shut the console down.
- **FIX0 (P14)**: kernel ROP (`buildFire`) zeroes `fd_ofiles[1]` and `[2]` as
  soon as `procAddr` is found in STAGE14, before the following scans and FIREs.
- **MOVFD (random STAGE14 panic fix)**: after winning the race, the fake file
  is moved from `fd3` to a free fd with `dup(3)` + `close(3)` + `dup(logFd)`,
  and a valid socket is put back into `fd3`. `dup2` is denied by the PS4
  security policy for our credential (EPERM), while `dup` is allowed. All of
  STAGE14 uses `qFd` (usually `0x81`). This eliminates the panics caused by
  WebKit background threads using fd3 while it was still the fake file.
- **No heavy logs/beacons in USER**: no `sendBeacon`, no `results.log`, no
  telemetry. The UI only shows the chain steps, state, timer and the stopcard.
- **Speed (P0–P12)**:
  - native `indexOf` in `scanOne`;
  - async preload of `goldhen.bin`;
  - park workers start spawning right after STAGE5;
  - batched scans (40 pages per call, 1 `write`/`recv` per batch);
  - batched low-memory writes through ROP;
  - batched socket spray;
  - batched HIMAP (8 mmaps per batch);
  - `wireAll` in `rpc_worker.js` (fewer RPCs per worker);
  - cap of 35 parkRigs;
  - memory enumeration up to `0x212000000`.
- **Clean UI for TV/PS4**: lightweight layout, exploit steps, big state,
  timer, stopcard with English messages and START button.
- **No offline AppCache**: removed to avoid stale cached builds and a
  persistent copy of the files on the console.

## Files

| File | Description | Size | MD5 |
|---|---|---:|---|
| `index.html` | exploit page (USER) | 160,591 B | `a61f0ef8ff45892d22dc0a1ea08bc537` |
| `rpc_worker.js` | worker with `wireAll` | 5,636 B | `988b64e2c6d7a0c17e320a6c8ebb2a31` |
| `goldhen.bin` | GoldHEN 2.4b19.3 | 326,808 B | `b07dd4ad3bee3da35b1a54be933ee8fd` |
| `f.ttf` | malformed font used by the UAF | 32,768 B | `652a4dad351ad8b991ac8a342bbf60a4` |

## Usage

1. Host the 4 files at the root of a static site (e.g. GitHub Pages). The page
   only uses relative paths (`rpc_worker.js`, `goldhen.bin`, `f.ttf`).
2. On the PS4 browser, open the URL (clean boot recommended, no GoldHEN
   loaded) and click **START**.
3. When the race is won, the exploit loads `goldhen.bin` automatically
   (ports 9090/3232/2121).
4. If **`RACE LOST — TRY AGAIN`** appears, clear browser cookies/data
   (browser menu → Settings → Delete cookies and data), reopen and try again —
   several attempts in the same boot may be needed. If the console freezes or
   shuts down, restart the PS4 before trying again.

Note: GitHub Pages serves over HTTPS; check that the PS4 14.05 browser accepts
the certificate/HTTPS. If it does not, use a plain HTTP host.

## Disclaimer

Study/research project for the PS4 community. All credit for the original
technique goes to **mansoor0x**; GoldHEN is by **SiSTRo**. Do not use it for
illegal purposes or to access PSN online services.
