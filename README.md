<div align="center">

# HANDOFLORDD

### Pure-Rust, Zero-Bloat Open-Source Software for Windows 11
**Native GPU performance · ~15 MB RAM instead of 500 MB Electron · Zero telemetry · Always free (GPL-3.0)**

</div>

---

## Featured Projects

| App | What It Replaces | Highlights | License |
| --- | --- | --- | --- |
| **[Onyx](https://github.com/HANDOFLORDD/onyx)** | NotchNook · Boring Notch · EarTrumpet · Dropover | **1.3 MB** pure-Rust Direct2D Dynamic Island & Desktop Notch — 360 Hz VSync, Per-App WASAPI Mixer, File Shelf, Interactive Focus Wheel, Multi-Sport Live Scores, auto-hides in games | `GPL-3.0` |
| **[Lumen](https://github.com/HANDOFLORDD/lumen)** | SignalRGB · iCUE · Armoury Crate · OpenRGB | Pure-Rust universal PC RGB controller (Fans, RAM, Motherboards, Keyboards, Mice) — **~2–5 MB** tray RAM, zero subscriptions, anti-cheat safe | `GPL-3.0` |
| **[RustyStreams](https://github.com/HANDOFLORDD/rustystreams)** | Stremio Desktop | Ultra-lightweight native Rust + Slint + `libmpv` Stremio addon client — **3–4× faster startup**, **~92% less idle RAM**, zero login, zero telemetry | `GPL-3.0` |

---

## Install via Scoop (Windows)

```powershell
scoop bucket add handoflordd https://github.com/HANDOFLORDD/scoop-bucket
scoop install onyx
```

---

## Philosophy

- **Native first:** Direct2D, DirectComposition, WASAPI, and Rust — no bundled Chromium browsers for simple utilities.
- **Gaming-respectful:** Background apps should stay out of your way, use near-zero CPU/GPU, and never steal FPS or clicks.
- **Free forever for everyone:** Strong **GPL-3.0** copyleft, zero accounts, zero paywalls, zero tracking.