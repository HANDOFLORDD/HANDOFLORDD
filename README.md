<div align="center">

# HANDOFLORDD

### The Rusty Windows Suite — Pure-Rust, Zero-Bloat Open-Source Apps for Windows 11
**Replacing ~1.5 GB of Electron, iCUE &amp; Armoury Crate bloat with tiny native Rust binaries · Zero telemetry · Always free (`GPL-3.0`)**

[![Website](https://img.shields.io/badge/Website-handoflordd.github.io-f97316?style=for-the-badge)](https://handoflordd.github.io/)
[![Architecture Blog](https://img.shields.io/badge/Engineering%20Blog-Read%20Deep--Dive-10b981?style=for-the-badge)](https://handoflordd.github.io/blog/pure-rust-windows-apps.html)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-0ea5e9?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0.en.html)

</div>

---

## Featured Pure-Rust Windows Apps

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/HANDOFLORDD/rustynotch">
        <img src="https://raw.githubusercontent.com/HANDOFLORDD/rustynotch/main/assets/rustynotch-logo.png" width="76" alt="RustyNotch" /><br />
        <b>RustyNotch</b>
      </a><br />
      <sub><b>Dynamic Island &amp; Desktop Notch</b></sub><br /><br />
      <a href="https://github.com/HANDOFLORDD/rustynotch/releases"><img src="https://img.shields.io/github/downloads/HANDOFLORDD/rustynotch/total?color=f97316&label=Downloads&style=flat-square" alt="RustyNotch downloads" /></a><br /><br />
      <b>1.9 MB</b> pure-Rust Direct2D notch · <b>~15 MB RAM</b> · 60–360 Hz VSync · Per-App WASAPI Mixer, Quick Controls, File Shelf, Focus &amp; Sports · Auto-hides at 0% CPU in games.<br /><br />
      <a href="https://github.com/HANDOFLORDD/rustynotch">GitHub</a> · <a href="https://rustyard.store/apps/onyx/">Rustyard</a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/HANDOFLORDD/lumenrgb">
        <img src="https://raw.githubusercontent.com/HANDOFLORDD/lumenrgb/main/assets/lumen-logo.png" width="76" alt="LumenRGB" /><br />
        <b>LumenRGB</b>
      </a><br />
      <sub><b>SignalRGB &amp; iCUE Alternative</b></sub><br /><br />
      <a href="https://github.com/HANDOFLORDD/lumenrgb/releases"><img src="https://img.shields.io/github/downloads/HANDOFLORDD/lumenrgb/total?color=10b981&label=Downloads&style=flat-square" alt="LumenRGB downloads" /></a><br /><br />
      <b>~2–5 MB</b> tray RAM · <b>708+ native USB HID devices</b> + 4 DDR4/DDR5 SMBus RAM families via anti-cheat safe <b>PawnIO</b> · 60 FPS Oklab 2D shaders · 0.0% static CPU.<br /><br />
      <a href="https://github.com/HANDOFLORDD/lumenrgb">GitHub</a> · <a href="https://rustyard.store/apps/lumenrgb/">Rustyard</a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/HANDOFLORDD/rustystreams">
        <img src="https://raw.githubusercontent.com/HANDOFLORDD/rustystreams/main/app/assets/logo.png" width="76" alt="RustyStreams" /><br />
        <b>RustyStreams</b>
      </a><br />
      <sub><b>Native Stremio Addon Client</b></sub><br /><br />
      <a href="https://github.com/HANDOFLORDD/rustystreams/releases"><img src="https://img.shields.io/github/downloads/HANDOFLORDD/rustystreams/total?color=0ea5e9&label=Downloads&style=flat-square" alt="RustyStreams downloads" /></a><br /><br />
      Pure Rust + Slint (Skia GL) + lazy <code>libmpv</code> · <b>~100–155 MB</b> during 1080p playback (~4–6× less than Stremio) · <b>17 ms</b> mpv init · Zero login · 1-click offline Stremio migration &amp; OLED UI.<br /><br />
      <a href="https://github.com/HANDOFLORDD/rustystreams">GitHub</a> · <a href="https://rustyard.store/apps/rustystreams/">Rustyard</a>
    </td>
  </tr>
</table>

---

## Install All 3 Apps in One Command (Scoop)

```powershell
scoop bucket add handoflordd https://github.com/HANDOFLORDD/scoop-bucket
scoop install handoflordd/rustynotch handoflordd/lumenrgb handoflordd/rustystreams
```

All three apps are also available with verified GitHub Actions provenance on the [**Rustyard Store**](https://rustyard.store/).

---

## Engineering Philosophy

- **Native first:** Direct2D, DirectComposition, WASAPI, USB HID, PawnIO, and Slint/Skia — never bundle a 300 MB Chromium browser for a desktop utility.
- **Gaming-respectful:** Zero anti-cheat conflicts (no legacy `WinRing0.sys`), near-zero background CPU/GPU, and zero invisible click-stealing overlays.
- **Free forever:** Strong **GPL-3.0** copyleft, zero accounts, zero paywalls, zero telemetry.
