# Hell's Gate iOS

Unofficial experimental native iOS adaptation of [Hell's Gate Recomp](https://github.com/florinp93/hells-gate-recomp), using ARM64 static recompilation, ReXGlue, SDL3 and MoltenVK.

## PortLibrary Exclusive — Custom iOS Development

This iOS adaptation was developed and compiled specifically for PortLibrary, with custom iOS integration and original mobile-specific additions built on the work of the Hell's Gate Recomp project by [florinp93](https://github.com/florinp93/hells-gate-recomp) and the ReXGlue, SDL3 and MoltenVK contributors.

PortLibrary's custom implementation includes the native iOS launcher, ISO import workflow, touch controller, graphics settings, controller management, automatic control hiding and FPS display. The R9 and R10 development builds were compiled locally for this project rather than repackaged from an existing iOS release.

Exclusive here refers to PortLibrary's custom adaptation and builds, not ownership of the original game or upstream technology.

## Choose a development version

| Version | Highlights |
| --- | --- |
| [R10 — Auto-Hide & FPS](r10/README.md) | Latest development version; automatic controller hiding, FPS display, save diagnostics and simplified launcher |
| [R9 — Native Launcher](r9/README.md) | Alternative with manual hide/show controls and pre-launch graphics settings |

## Requirements and status

Development target: iOS 27.0+, ARM64. A lawfully obtained compatible Xbox 360 game image and matching title update are required. Earlier builds reached gameplay on a physical iPhone in user testing; R10 passed 27 component checks in a Simulator harness. Actual FPS, graphics effects and save/load still need physical-device verification.

## Source companion

This repository contains the original iOS-specific modules for the two development versions. Shared ISO import modules and the bundle template are in `common/ios/`. Upstream integration changes and separately acquired dependencies are required; a fresh clone is not a standalone buildable game. No compiled IPA, game assets, title-update binaries, generated game code or upstream artwork are distributed here. The original game and upstream projects retain their respective rights. This project is not affiliated with the original game's publisher.
