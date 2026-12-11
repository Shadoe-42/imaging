---
title: Apple iPhone 15 Pro Max
maker: Apple
device_type: phone camera
manual: not yet on disk. Plan: the photo and video sections of Apple's iPhone User Guide
page_offset: unknown until the manual is added
firmware_documented: unknown. iOS version not yet read from the device
status: stub
---

# Apple iPhone 15 Pro Max

A phone with three rear cameras and a 5x periscope telephoto, used here as a capable image-making device. This file is a stub: it records the camera hardware and where the full guide will come from. The sections required by `../../../tooling/guide_framework.md` are not written yet. Source tags are defined in `../../../tooling/verification.md`.

## Known gaps

- **No manual on disk.** The plan is to pull the camera and video chapters from Apple's iPhone User Guide, add the file under this folder, and record its version in `../../MANUALS.md`. Get it from Apple's support site, not a mirror.
- **Spec figures below come from Apple's tech specs page** (`support.apple.com`, iPhone 15 Pro Max), read on 2026-12-04 from a stored copy `[S]`, cited as W14 in `../../../concepts/sensors.md`. Apple does not state sensor size, so `../../../concepts/sensors.md` carries the third-party sizes.
- **iOS version and camera app behavior are not recorded.** Camera features change with iOS.

## Key Specifications

| Spec | Value | Source |
|---|---|---|
| Main camera | 48 MP, 24 mm, f/1.78, second-generation sensor-shift stabilization. Supports 24 MP and 48 MP photos | Apple `[S]` |
| Ultra Wide | 12 MP, 13 mm, f/2.2, 120 degree field of view | Apple `[S]` |
| 2x Telephoto | 12 MP, 48 mm, f/1.78, from the middle of the main sensor | Apple `[S]` |
| 5x Telephoto | 12 MP, 120 mm, f/2.8, 3D sensor-shift stabilization and autofocus, tetraprism design | Apple `[S]` |
| Optical zoom | 5x in, 2x out, 10x range. Digital zoom up to 25x | Apple `[S]` |
| Video | 4K at 24, 25, 30, or 60 fps. 1080p at 25, 30, or 60. Slow motion at 120 or 240 fps in 1080p | Apple `[S]` |
| Special video | Cinematic mode up to 4K HDR at 30 fps. Action mode up to 2.8K at 60 fps. HDR with Dolby Vision up to 4K60 | Apple `[S]` |
| Log and ProRes | Log video recording and Academy Color Encoding System are listed. ProRes up to 4K60 with external recording | Apple `[S]` |
| Still formats | HEIF, JPEG, and DNG, including Apple ProRAW | Apple `[S]` |

## Test list

1. Read the iOS version, and record it here.
2. Find which Log profile name the stock camera uses on this phone. The Apple page lists "Log video recording" without a name `[S]`.
3. Shoot the baseline in `../../../concepts/good_light_baselines.md` and record what the stock Camera app allows for shutter and ISO.

## Bench log

Empty.
