---
layout: post
title: "StayUp v1.0: Native Swift Menu Bar Sleep Utility for macOS"
date: 2026-12-13
categories: [macOS, Swift]
tags: [macos, swift, menu-bar, iokit, utilities]
---

**StayUp v1.0** is a native macOS menu bar utility written in Swift that keeps your Mac and display awake for long downloads, builds, or presentations without changing system sleep timers or keeping a Terminal `caffeinate` process open.

<img width="326" alt="StayUp menu bar popover" src="https://github.com/user-attachments/assets/bae44a88-60e8-42c8-96e0-2c0d9be7b868" />
<img width="326" alt="StayUp active state and options" src="https://github.com/user-attachments/assets/5bab3368-43e8-4c2e-b8cf-aef258dc0496" />

[Demo Video](https://github.com/user-attachments/assets/4157a42c-7188-43f3-87ce-123ebf2e3216)

### Key Features

- **Duration Presets:** Quick selection for `30m`, `1h`, `2h`, `4h`, or `Until Off`
- **Clear Session State:** Shows `Idle` or `On` status directly in the menu bar popover
- **Battery Guard:** Configurable thresholds (`10%`, `15%`, `20%`, `30%`) to help protect battery charge
- **Launch at Login:** Optional startup toggle with no Dock icon
- **Single-Process Design:** Uses `IOKit` sleep assertions without background daemons, built as a Universal Binary targeting `macOS 13.5+`

### Download & Verification

- **Storefront:** [StayUp v1.0 on Gumroad](https://mrbilred.gumroad.com/l/StayUp) ($1.99 one-time purchase)
- **Installer:** Direct `.dmg` build (not notarized; allow on first launch under **System Settings > Privacy & Security > Open Anyway**)
- **SHA-256 Checksum:** `67aff5695fbffc6cb4defc802363fae04d2e5e1a8969113697451d7a4d0e38a7`

### Known Behavior & Roadmap

In **StayUp v1.0**, `statusMessage` (such as `"Timer finished; sleep restored."`) does not auto-clear when the app returns to idle. Because release build, hash, and walkthrough video for v1.0 are already published, v1.0 stays as shipped and it might be a hassle for me to go and clear this quirk 

Verify the `.dmg` checksum in Terminal before opening:

```sh
shasum -a 256 /path/to/StayUp.dmg
