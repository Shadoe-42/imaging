---
title: Baseline settings for good outdoor light
scope: bright sun, light overcast, and open shade, outdoors, stills and video
status: draft
last_checked: 2026-12-11
---

# Baseline settings for good outdoor light

A starting point for each camera when the light is easy: you are not fighting darkness, so every setting can favor image quality over survival. A baseline is where you begin and where you return to, not a law. Source tags are defined in `../tooling/verification.md`. Sensor facts live in `sensors.md`, and its Sources table holds the web citations for both pages. The Luna Ultra ISO range is source W4 there.

The general principles below are the common practice among working shooters. They are explanation, so they carry no tag. Anything that states a fact about one of these cameras carries a tag.

## Known gaps

- **Nothing here is field-tested yet.** Every recipe-style value is a starting point to confirm on the camera. See the test list.
- **The Luna Ultra manual states no ISO or shutter ranges** `[M]`, so its ISO figure comes from a review `[T]` ⚠️.
- **The GO Ultra manual states nothing about ISO or shutter control.** What Pro mode offers is untested.
- **The iPhones are covered at the Camera app level only.** Third-party camera apps may offer manual shutter and ISO. Not tested here.
- **No ND filter for the HERO13 appears on `gear_list.txt`.**

## 1. Rules that hold across every camera

1. **Protect the highlights, then lift the shadows.** A blown sky has no data to recover. A dark shadow does. In good light the scene often holds more range than the camera, so expose for the brightest tone you care about.
2. **Sit at base ISO.** Base ISO is the camera's cleanest setting. Bright light gives you more exposure than you need, so there is no reason to climb. Where a camera lets you fix ISO, fix it.
3. **Set shutter by motion, not by habit.** For video, the 180 degree rule gives natural motion blur: shutter time is half the frame time, so 1/60 s at 30 fps and 1/120 s at 60 fps. For stills of moving subjects, go much faster, and for a panned subject such as a racecar, go slower on purpose.
4. **In bright light, ND filters replace the aperture.** On a fixed aperture camera, holding 1/60 s in full sun would overexpose, so the only way to keep the shutter slow is to cut the light with an ND filter.
5. **Fix white balance.** Automatic white balance wanders between clips and between cameras. A fixed value of about 5500 K matches midday daylight and keeps a multi-camera edit consistent. Shade and overcast read cooler, so expect to nudge it in post.
6. **Keep in-camera sharpening low.** Sharpening cannot be undone, and it is easy to add in the edit.
7. **Match frame rate across cameras.** The creator's standard is 30 fps, because 60 and 120 mix with it without odd cadence. This is a creator-stated standard, not yet a dated bench entry.

## 2. Per camera

### Panasonic G9 (original), stills

| Setting | Baseline | Why | Source |
|---|---|---|---|
| Mode | Aperture priority, or manual with Auto ISO capped | Lets you set depth of field and keep the shutter safe | `[Basic p.44]` for how manual and exposure compensation interact |
| ISO | 200 | The base of the list. 100 exists only through Extended ISO | `[Basic p.117]`, `[M p.194]` |
| Aperture | f/4 to f/5.6 for sharpness, f/8 for depth | On a small sensor, very small apertures lose sharpness to diffraction | general principle |
| Shutter | 1/500 or faster for people and animals. 1/60 to 1/250 for panned motion | Freezes motion, or blurs it on purpose | general principle |
| File | Raw | Most recoverable. Raw is always 4:3 on this camera | `[M p.187]` |
| Aspect ratio | 3:2, as the creator uses it | Composes like 35 mm film. See the note below | creator setting |
| Metering | 1728-zone multi | Reads the whole scene | `[Basic p.117]` |
| Shutter type | Mechanical, or electronic front curtain | Electronic shutter can distort fast horizontal motion and stripe under LED or fluorescent light | `[M p.199]` |
| Look controls | Photo Style neutral. Highlight Shadow, i.Dynamic, i.Resolution off | They change the JPEG and the screen preview, and they can mislead your exposure judgment | `[M p.188]`, `[M p.192]`, `[M p.193]` |
| Focus | AFS for still subjects. AFC for moving ones | Standard pairing | `[Basic p.116]` |

**Check your exposure with the histogram.** The screen can look brighter than the file `[M F-6]`. Pull the exposure down until the right edge of the histogram stops touching the wall.

**Note on 3:2 and raw.** The manual states that raw images are always recorded at 4:3 (5184 x 3888), and that playback of a raw shows grey bands for the aspect ratio chosen at capture `[M p.187]`. So the 3:2 setting frames your composition and crops the JPEG, while the raw file keeps the full 4:3 sensor area. That makes the extra top and bottom a free margin for straightening. Opening one raw in the raw developer would confirm it. See test list item 1.

**More G9 settings.** Community-recommended values, and a saved family default, are in `../devices/panasonic/g9/g9_community_settings.md`. One finding there changes this table: measurements suggest ISO 100 is a real low-gain setting and is usable in good light, so treat it as an option, not a penalty.

### Insta360 Luna Ultra, video

| Setting | Baseline | Why | Source |
|---|---|---|---|
| Mode | Pro | Gives ISO, shutter, and white balance by hand | `[M p.14-15]` |
| Resolution and frame rate | 8K30 if you plan to crop later. 4K30 otherwise. 4K120 for slow motion | The creator's own standard | creator-stated. Availability of 8K30, 4K120 is `[B]` in the Luna guide |
| Color Mode | 10-bit I-Log in good light | Widest grading room, and good light costs you nothing | `[M p.14]` |
| ISO | 100 | Review lists a native range of 100 to 6400 | `[T]` ⚠️ |
| Shutter | 1/60 at 30 fps | 180 degree rule | general principle |
| Aperture | Fixed. f/1.8 main, f/2.0 telephoto | No variable aperture | `[S]` |
| ND | Required in full sun. Insta360 ND4, ND16, ND64 are listed. Your SmallRig VND 1-5 is on the gear list | Holds the shutter at 1/60 | `[M p.28]`, `gear_list.txt` |
| White balance | Fixed, near 5500 K | Avoids drift | `[M p.15]` for the fixed option |
| Filters and Beauty Mode | Off | They bake a look into the file | `[M p.14]` |

**An exposure target for I-Log.** Insta360's I-Log curve puts middle grey, an 18 percent grey card, at 10-bit code 432 `[Insta360 I-Log White Paper p.3]`. On a scale where 1023 is the top, 432 is about 42 percent. If the camera or your editing software shows a waveform or a code value, a grey card in the same light should land near that mark. The white paper does not say what ISO or shutter behavior to expect.

**A common rule that is not tested here.** Many shooters expose log footage about one stop brighter than the standard profile would suggest, to keep shadows clean. Whether that fits I-Log on this camera has not been checked. See test list item 2.

### Insta360 GO Ultra, video

| Setting | Baseline | Why | Source |
|---|---|---|---|
| Resolution and frame rate | 4K30. 4K60 when you want slow motion | The camera tops out at 4K60 | `[M p.19]` |
| Aperture | Fixed f/2.85 | | `[S]` |
| ND and CPL | Use the kit you own: ND8, ND16, ND32, and a CPL | Holds shutter speed in sun, and the CPL cuts glare on water and sky | `gear_list.txt` (fit untested) |
| Auto PureVideo | Off for a baseline | It switches between Video and PureVideo by ambient light, so two clips from one walk can look different | `[S]` |
| Color | I-Log is available from firmware 1.2.19 | Same reasoning as the Luna | `[S]` |
| ISO and shutter | Not stated in the manual | Check what Pro or manual controls exist on the camera | test list item 3 |

### GoPro HERO13 Black, video

| Setting | Baseline | Why | Source |
|---|---|---|---|
| Protune Shutter | 1/(2 x fps), which is 1/60 at 30 fps and 1/120 at 60 fps | The 180 degree rule, offered as an option | `[M p.139-140]` |
| ISO | Set ISO Minimum and ISO Maximum to the same value, 100 | Locks ISO. Options run from 100 to 6400 | `[M p.142]` |
| EV Comp | Not available once Shutter is set by hand. Default is minus 0.5 with Shutter on Auto | Adjusts brightness inside the ISO range | `[M p.140]` |
| White Balance | 5500 K, or Native for the least correction in post | | `[M p.141]` |
| Color | Natural is the default. Flat has a longer curve for grading | | `[M p.144]` |
| Sharpness | Low if you plan to sharpen in the edit | The manual says so | `[M p.143]` |
| Bit Depth | 10-bit for 4K and above. It also turns on GP-Log. Not available in 9:16 | | `[M p.138]` |
| Bit Rate | High, up to 120 Mbps at 5.3K and 4K | | `[M p.139]` |
| Frame rate and resolution | 5.3K30 or 4K30 for flexibility. 4K60 for road footage | 5.3K60, 4K120, 2.7K240 are the headline modes | `[M p.120-123]` |
| ND | None on the gear list | A fixed ISO and a 1/60 s shutter will overexpose in sun without one | see test list item 4 |

**The trap in this table.** Locking the shutter at 1/(2 x fps) and ISO at 100 leaves no automatic way to cut light in full sun. The picture will clip. Either use an ND filter, or let Shutter go back to Auto, which also gives you EV Comp back. For fast road footage, a quicker shutter is a normal choice that trades blur for sharpness.

### iPhone 15 Pro Max and iPhone 18 Pro Max

| Setting | Baseline | Why | Source |
|---|---|---|---|
| Camera | The main camera, 24 mm, 1x | The largest sensor and the best light gathering of the three on each phone | Apple `[S]` for 24 mm |
| Stills format | HEIF for convenience. Apple ProRAW at 48 MP when you plan to edit hard | Apple lists HEIF, JPEG, and DNG capture | Apple `[S]` |
| Video | 4K at 30 fps | Matches the creator's standard | Apple `[S]` for availability |
| HDR video | Dolby Vision HDR is available up to 4K60 on the 15 Pro Max | Wide range, but it needs a compatible display for viewing | Apple `[S]` |
| Log video | The 15 Pro Max page lists Log video recording. The 18 Pro Max page lists Apple Log 2 | Grading room | Apple `[S]` |
| Aperture, 18 Pro Max only | Four steps, f/1.48 to f/4.0. Stop down in bright light, or leave it to the app | A smaller opening lets in less light, which helps hold exposure in sun | Apple `[S]`, test list item 5 |

Neither phone has a documented manual shutter control in the stock Camera app that this page can cite. A third-party camera app is the usual route to a fixed shutter and ISO. Not tested here.

## 3. Multi-camera shoots

Set every camera to the same frame rate, the same shutter angle, and the same fixed white balance before anyone presses record. Mismatched color temperature and a shutter that differs by a stop are the two defects that show up on the cut between cameras. If one camera must run auto, make it the B camera.

## Test list

1. **G9 raw crop.** The manual says raw is always 4:3 `[M p.187]`. Open one raw shot at 3:2 in the raw developer and confirm the pixel size of 5184 x 3888.
2. **Luna Ultra I-Log exposure.** Shoot a grey card at several exposures in I-Log and read the code values. Record which exposure puts the card near code 432, and whether a brighter exposure is cleaner in the shadows.
3. **GO Ultra manual controls.** Open Pro or manual settings and record what ISO and shutter ranges the camera offers, with firmware version.
4. **HERO13 ND.** Check for a compatible ND filter set for the HERO13, and shoot the same scene with and without it at 1/(2 x fps). Page numbers for the HERO13 rows were read from the PDF text, so confirm them against the printed pages.
5. **iPhone 18 Pro Max aperture.** Record which app exposes the four aperture steps, and how the stock Camera app chooses one.
6. **Multi-camera match.** Shoot one scene on every video camera with the baselines above and compare color and motion blur on a timeline.

## Bench log

Empty. Add dated entries here with the firmware version in use.
