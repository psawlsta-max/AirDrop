# AirDropFX

A Metal visual signature inspired by AirDrop for **iOS 16 rootless** (`arm64`).  
Top-edge glow, ripples, and fluid reflections at the heart of `SpringBoard`—designed to complement the moment without getting in the way.

---

## Overview

**AirDropFX** (`com.nyxvil.airdropfx`) brings the luminous feel of AirDrop to life through native GPU rendering (`CAMetalLayer` + `CADisplayLink`). The effect blooms from the top of the screen, falls back cleanly without any dark overlay if screen capture is unavailable, and tears itself down completely when finished.

- **Graphics engine**: pure MSL Metal shader — warm glow, shockwave ripple, radial blur, and soft flash
- **Discreet integration**: targeted injection into `SpringBoard` and `sharingd`
- **Triggers**:
  - Opening the Control Center AirDrop module (`CCUIAirDropMenuModuleViewController`)
  - Manual Darwin notification (`com.airdropfx.trigger`)
  - Presentation hooks related to AirDrop / Sharing
- **Built-in diagnostics**: lightweight log at `/var/mobile/airdropfx_event.txt`

---

## Compatibility

- **Device**: iPhone running **iOS 16.x** (tested on iPhone 8)
- **Jailbreak**: **Dopamine rootless** (`iphoneos-arm64`)
- **Package**: `com.nyxvil.airdropfx_0.0.39-1+debug_iphoneos-arm64.deb`

---

## Installation

### Via Sileo

Download the `.deb` from the **Releases** tab, open it in **Sileo**, install, and respring.

### Via NewTerm / SSH

```bash
dpkg -i /var/mobile/Documents/com.nyxvil.airdropfx_0.0.39-1+debug_iphoneos-arm64.deb
killall -9 SpringBoard
```

---

## Usage & Testing

Trigger the animation manually:

```bash
notifyutil -p com.airdropfx.trigger
```

View the event log:

```bash
cat /var/mobile/airdropfx_event.txt
```

Clear the log and restart `SpringBoard`:

```bash
: > /var/mobile/airdropfx_event.txt && killall -9 SpringBoard
```

---

## Contacts

- [Instagram](https://www.instagram.com/mecipsa628/)
- [TikTok](https://www.tiktok.com/@luxur857?_r=1&_t=ZS-9CPjmfZ2Zb6)
- [Discord](https://discord.gg/VAdZ8YWF)

---

## Author

**Nyxvil** — `com.nyxvil.airdropfx`
