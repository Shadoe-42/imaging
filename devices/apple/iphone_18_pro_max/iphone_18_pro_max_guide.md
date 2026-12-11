---
title: Apple iPhone 18 Pro Max
maker: Apple
device_type: phone camera
manual: not yet on disk. Plan: the photo and video sections of Apple's iPhone User Guide
page_offset: unknown until the manual is added
firmware_documented: unknown. iOS version not yet read from the device
status: stub
---

# Apple iPhone 18 Pro Max

A phone with three 48 MP rear cameras, and the first iPhone with a mechanical variable aperture on the main camera. This file is a stub: it records the camera hardware and where the full guide will come from. The sections required by `../../../tooling/guide_framework.md` are not written yet. Source tags are defined in `../../../tooling/verification.md`.

## Known gaps

- **No manual on disk.** The plan is to pull the camera and video chapters from Apple's iPhone User Guide, add the file under this folder, and record its version in `../../MANUALS.md`. Get it from Apple's support site, not a mirror.
- **Spec figures below come from Apple's iPhone 18 Pro tech specs page** (`apple.com`, regional edition), read on 2026-12-10 from a stored copy `[S]`, cited as W15 in `../../../concepts/sensors.md`. That page lists one camera set for both the 18 Pro and the 18 Pro Max, so no camera spec here is Pro Max only. Apple does not state sensor size, so `../../../concepts/sensors.md` carries the third-party sizes.
- **Third-party sources disagree with Apple on the main aperture range.** See `../../../concepts/sensors.md`.
- **iOS version and camera app behavior are not recorded.**

## Key Specifications

| Spec | Value | Source |
|---|---|---|
| Main camera, "Fusion Main" | 48 MP, 24 mm, variable aperture f/1.48, f/1.8, f/2.8, f/4.0, second-generation sensor-shift stabilization. Also enables a 12 MP 2x telephoto at 48 mm | Apple `[S]` |
| Ultra Wide, "Fusion Ultra Wide" | 48 MP, 13 mm, f/2.2, 120 degree field of view | Apple `[S]` |
| Telephoto, "Fusion Telephoto" | 48 MP, 100 mm (4x), f/2.8, tetraprism design. Also enables a 12 MP 8x telephoto at 200 mm, f/2.8 | Apple `[S]` |
| Optical zoom | 8x optical-quality in, 2x optical out, 16x optical-quality range. Digital zoom up to 40x | Apple `[S]` |
| Video | 4K Dolby Vision at 24, 25, 30, and 60 fps, plus 100 and 120 fps on the main camera only | Apple `[S]` |
| Pro video | ProRes up to 4K at 120 fps with external recording. ProRes RAW. Apple Log 2 | Apple `[S]` |
| Still formats | Apple ProRAW is listed among the rear camera features | Apple `[S]` |

## Test list

1. Read the iOS version, and record it here.
2. Record which apps expose the four aperture steps, and how the stock Camera app picks one.
3. Confirm what Apple Log 2 requires on the phone: storage, settings, and which camera and resolution combinations support it.

## Bench log

Empty.
