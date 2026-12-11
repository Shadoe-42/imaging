---
title: Insta360 Luna Ultra
maker: Insta360 (Arashi Vision Inc.)
device_type: gimbal camera
manual: Luna Ultra User Manual, v1.1 (PDF built June 2026)
page_offset: printed page = PDF page minus 3
firmware_documented: manual v1.1 matches launch firmware (1.0.x). Latest known firmware is 1.2.7 (Nov 17, 2026). The Insta360 phone app shows the camera on 1.2.7, read by the creator on 2026-11-28, which matches the latest listed version
status: draft
---

# Insta360 Luna Ultra

A pocketable camera on a three-axis mechanical gimbal, with two lenses and a detachable touchscreen that doubles as a remote. Page references like `[M p.8]` use the manual's printed page numbers. Source tags are defined in `../../../tooling/verification.md`.

## Known gaps

The manual has **no specification table**. It does not state sensor size, resolutions, frame rates, bitrates, ISO or shutter ranges, or raw support. Specs in this guide come from the manual where it speaks, from Insta360's own support page where it does not `[S]`, and from third-party coverage where neither does `[T] ⚠️`.

## Firmware timeline

Source: the updatemystuff.com firmware tracker for the Luna Ultra. The creator checked it against Insta360's own release notes on 2026-11-27 and found them matching, so entries are tagged `[S]`. The tracker lists 1.1.8, 1.1.12, and 1.1.15 with near-identical notes, so the exact version that introduced each 1.1.x feature is soft.

| Version | Date | Changes that touch this guide |
|---|---|---|
| 1.2.7 | Nov 17, 2026 | Leica Portrait Mode, Insta360+ cloud storage, Moments Pro, Beginner Gimbal Mode, saved Beauty settings, five joystick speed levels, AF subject frame, better photo/video switching via a Custom Button |
| 1.1.22 | Oct 23, 2026 | More stable manual Ultra Telephoto calibration, better microSD compatibility, stability |
| 1.1.15 | Sep 23, 2026 | Up to 15x zoom, Ultra Telephoto support, Stage Mode, 4K30 vertical video, Quick Capture, video shutter speeds 1/15 s to 1/5 s |
| 1.0.288 | Jul 24, 2026 | Phone connection stability |
| 1.0.283 | Jul 18, 2026 | I-Log color preview, POV Head Tracker support when mounted upside down, zoom slider and remote touchscreen improvements, gimbal tracking, image quality |
| 1.0.47 | Jun 18, 2026 | Image quality, stability |

Companion device: the Mic Pro transmitter. Direct Bluetooth with the Luna requires transmitter firmware v1.0.0.0 or later `[S]`. A third-party tracker lists 2.2.0.4 (Nov 17, 2026) as the latest transmitter firmware `[T]` ⚠️.

Manual v1.1 describes launch firmware. Wherever a later update changes something this guide describes, the passage says so and cites `[S]`. The manual documents Quick Capture `[M p.13]`, and the 1.1.15 notes list it too, so treat the manual's description of it as possibly incomplete.

## Test list

Bench results from the creator are dated in the Bench log at the end of this guide. Items below are either resolved or still waiting.

1. **Zoom ceiling. Resolved.** The manual says 12x `[M p.8]`. The creator reports 1 to 15x on current firmware `[B]`, and the firmware timeline places the change at 1.1.15 `[S]`.
2. **Resolutions and frame rates. Mostly resolved.** 8K at 30 fps, 4K up to 120 fps, and 1080p up to 240 fps are confirmed `[B]`. The rest of the list is not in the manual or the support spec page. Read the full list from the swipe-up menu and record the other modes, including which combinations the gimbal and PureVideo allow.
3. **Raw stills. Mostly resolved.** The manual is silent. The creator reports the camera shoots DNG raw alongside or instead of JPG when selected, and an UltraPhoto DNG is 7680 x 4320 (about 33 MP) at about 80 MB, the same dimensions as the JPG `[B]`. A regular photo had no raw option to compare `[B]`. That contradicts one review's raw figure of about 9 MP `[T] ⚠️`, so the bench figure stands for UltraPhoto. Still to record: bit depth, and whether a plain photo outside UltraPhoto offers raw.
4. **Defaults. Resolved.** Every Baseline State row now has a default read after a factory reset on 2026-12-02 `[B]`. Metering reads Face Priority and Focus Mode reads AF-C, both matching the manual's option lists. The creator first misread both icons and corrected them.
5. **Factory reset. Resolved.** The manual does not document one. It is labeled Factory Reset, at the bottom of the Settings page, and asks for confirmation. It wipes every setting, including the Wireless Mic pairings, so both Mic Pro transmitters must be added again. It does not touch the SD card or the firmware `[B]`.
6. **Two Mic Pro transmitters direct to the Luna. Mostly resolved.** Insta360 lists the Luna as supporting direct Bluetooth with the Mic Pro and dual-mic connection `[S]`, and both transmitters connect without issue `[B]`. The older Mic Pro manual does not name the Luna. Still to record: whether the two voices land on separate channels or a mix, and how the link behaves at distance.
7. **Firmware version. Resolved.** The Luna is on 1.2.7, as shown in the Insta360 phone app on 2026-11-28 `[B]`, which is the latest listed `[S]`. Both Mic Pro transmitters are on 2.2.0.4, read by the creator on 2026-11-28 `[B]`, which matches the latest version a third-party tracker lists `[T]` ⚠️. The app reads the Luna's version from its last connection, so that number is only as fresh as that connection.
8. **Anker 5K power bank.** The camera charges at up to 15 V / 3 A `[M p.5]`. Whether that bank supplies that, and how fast it charges, is untested.
9. **Built-in audio sync.** Named in the Audio Settings list `[M p.13]` but never explained.
10. **Baseline State against installed firmware.** Re-run the table on the camera and correct any row that firmware 1.1.15 to 1.2.7 changed: gimbal modes and speeds, Beauty Mode defaults, Custom Button options.

11. **Panorama mode. Mostly resolved.** The manual names a 360 Panorama and a 200 MP Scenic Panorama `[M p.16]` but not how to choose one. An icon at the middle left of the screen switches between 360 and Scenic `[B]`. The camera builds each one from many small frames while the gimbal head moves, then stitches them. For Scenic, the head steps left, then down in several steps, then slightly right, then down again, repeating for about 6 columns of 4 or 5 steps each (creator's estimate). The 360 uses the same stepping but sweeps a full circle `[B]`. Capture takes under 15 seconds for Scenic and under 30 seconds for the 360, and no seams or ghosting were seen in the riverfront shots `[B]`. All shots were on a monopod with the four-arm base extended `[B]`. Still to record: handheld results, and how the camera handles a moving subject or a stitch it cannot resolve. The outputs are 2:1 even though the camera was set to 16:9, so the aspect setting appears to apply to regular photos only. That is an inference, and untested with another setting.
12. **UltraPhoto.** Named in the manual but never explained `[M p.16]`. Bench shows 7680 x 4320 at 16:9 for both JPG (about 10 MB) and DNG (about 80 MB), against about 5 MB for a regular photo `[B]`. Still to record: what UltraPhoto does (multi-frame merge, extra resolution, or both), exposure time, and the pixel dimensions of a plain non-UltraPhoto still, which was not read. The review figure of 37 MP does not match the 33 MP bench size, so it may belong to another aspect ratio or mode, which is untested.
13. **Live Photo.** Confirmed as a 3-second MP4 `[B]`. Still to record: whether a still frame is saved with it, resolution, and whether it carries audio.
14. **Slow-Mo Live.** A separate gimbal-mode feature `[M p.19]`. Not yet tested.

---

## 1. Lineage

*Facts in this section come from general background knowledge, not from the manual, and are unchecked until reviewed* ⚠️

The idea of decoupling a camera from the operator's body goes back to Garrett Brown's Steadicam in the 1970s, which let a person walk while the picture stayed level. A handheld gimbal does the same job with motors and sensors instead of a spring-loaded arm, and the Luna Ultra shrinks it to something that fits in a jacket pocket.

The category that made that practical for ordinary shooters was the pocket gimbal camera, most visibly DJI's Osmo Pocket line, which put a small sensor and a three-axis gimbal into one handle. Insta360 came to this category from a different direction. The company made its name on 360-degree cameras and tiny wearable action cameras, and the Luna series is its entry into the gimbal space. Insta360's own support page gives the Luna Ultra a release date of June 10, 2026 `[S]`.

The optics carry Leica branding. The manual confirms Leica color profiles exist as a filter option, and notes they do not support intensity adjustment `[M p.14]`. Launch coverage describes the lenses as Leica co-engineered `[T] ⚠️`. For a shooter, the practical meaning is that the in-camera look is a designed color rendering, not just a neutral capture, which makes the Baseline State section below more important, not less.

## 2. Baseline State

The Luna Ultra shapes the image through a long list of silent settings. Most of them are one swipe or one accidental button press away. Run this inventory before any shoot that matters.

| Setting | Where it lives | What it does to the image | Default | Source |
|---|---|---|---|---|
| Color Mode | Swipe left from right edge, Pro mode | Standard, Dolby Vision, or 10-bit I-Log. I-Log gives wider grading room but needs post-production grading | Auto | `[M p.14]`, `[B]` |
| Beauty Mode | Image Settings | In-camera face smoothing and tone adjustment | Off | `[M p.14]`, `[B]` |
| Filters | Image Settings; right custom button | Applies a color profile with adjustable intensity. Leica profiles cannot be adjusted | Off | `[M p.14]`, `[B]` |
| Right custom button, short press | Custom Button Settings | Switches filters. Easy to press by accident | Switch filters | `[M p.9]`, `[B]` |
| Left custom button, short press | Custom Button Settings | Flips the gimbal 180 degrees. The Luna's own menu calls it Flip Camera | Flip gimbal | `[M p.8]`, `[B]` |
| Left custom button, double press | Custom Button Settings | Starts a 360 Panorama | 360 Panorama | `[M p.8]`, `[B]` |
| Right custom button, double press | Custom Button Settings | Recenters the gimbal | Recenter gimbal | `[B]` |
| Exposure, ISO, shutter | Image Settings, Pro mode | Some parameters can be auto while others are manual, so the camera can be in a mixed state | Auto, with everything else on auto after a reset | `[M p.15]`, `[B]` |
| Metering | Image Settings | Face Priority sets brightness from faces. Matrix balances the whole frame. | Face Priority | `[M p.15]`, `[B]` |
| White Balance | Image Settings | Fixed color temperature or auto | Auto, with everything else on auto after a reset | `[M p.15]`, `[B]` |
| Focus Mode | Image Settings | AF-C, AF-S, or Product Showcase | AF-C | `[M p.15]`, `[B]` |
| Breathing Compensation | Image Settings | Holds image magnification steady while focusing | Off | `[M p.15]`, `[B]` |
| Resolution and frame rate | Swipe up from bottom | Sets detail, file size, and which features are available | 4K at 60 fps | `[B]` |
| Aspect ratio | Swipe up from bottom | 16:9, 2.35:1, or 1:1 in landscape. 9:16 or 1:1 in portrait | 16:9 / 9:16 | `[M p.13]` |
| Shooting orientation | Shortcut menu | Landscape, Portrait, or Adaptive. Adaptive means screen rotation changes the capture | Follows the screen orientation | `[M p.12]`, `[B]` |
| Gimbal mode | Shortcut menu | Roll Lock, Roll and Tilt Lock, FPV, or FPV-V. Changes the feel of every shot | Beginner Mode, not Roll Lock | `[M p.17]`, `[B]` |
| Gimbal follow speed | Gimbal Mode page | Slow, Medium, or Fast | Medium | `[M p.17]`, `[B]` |
| Joystick speed levels | Gimbal settings | Five levels since firmware 1.2.7. The manual lists three | Medium | `[S]`, `[B]` |
| Beginner Gimbal Mode | Gimbal Mode page | Added in 1.2.7. Not in the manual's mode list. It is the default gimbal mode after a factory reset | On after reset | `[S]`, `[B]` |
| Saved Beauty settings | Image Settings | Added in 1.2.7. A saved value may be active without being visible | None saved after reset | `[S]`, `[B]` |
| Storage target | Shortcut menu, swipe left | Internal 47 GB or microSD. Decides where files land | Asks whether to use the card | `[M p.4]`, `[M p.12]`, `[B]` |
| Audio device | Audio Settings | Built-in mics or an external device | Internal mics | `[M p.13]`, `[B]` |
| Quick Capture | Shortcut menu | What wakes the camera from off, and which mode it uses | Records video at the default settings | `[M p.13]`, `[B]` |
| Wide-Angle Lens attached | Physical | Expands field of view to 108 degrees | off | `[M p.28]` |
| ND or Black Mist filter attached | Physical | Cuts light or softens highlights. Magnetic, so easy to forget | off | `[M p.28]` |
| Wind Guard clean | Physical | Debris can affect noise reduction | n/a | `[M p.34]` |

The manual documents **no factory reset** `[M]`, and the word "default" appears only for the button assignments and aspect ratios. The camera does have one, at the bottom of the Settings page. It wipes every setting, drops the Mic Pro transmitter pairings, and leaves the SD card and firmware alone `[B]`. It asks for confirmation, and returns the camera to out-of-the-box settings with everything on auto at 4K 60 fps `[B]`. Rows marked `[B]` in the Default column were read after a reset.

### Reset ritual

Run in this order before a shoot that matters:

1. **Physical.** Wipe the lens. Check the Wind Guard. Confirm whether the wide-angle lens, ND filter, or Black Mist filter is on, and that it is what you intend. The Wind Guard is a small part, so keep it clear of children `[M p.37]`.
2. **Shortcut menu** (swipe down from top). Storage Management, Shooting Orientation, Gimbal Mode and follow speed, Audio Settings, Wireless Mic, Custom Button Settings, Quick Capture.
3. **Image Settings** (swipe left from right edge). Basic or Pro. Beauty Mode off. Filter off unless intended. Color Mode on purpose. White Balance. Metering. Focus Mode.
4. **Shooting specs** (swipe up from bottom). Orientation, aspect ratio, resolution, frame rate.
5. **Shoot a short test clip.** Confirm the look matches what you expect before the real shoot.

The manual also describes QR Color Share, which turns a shot's image parameters into a poster QR code that another camera can scan `[M p.19-20]`. It is not tested here and this guide does not rely on it.

## 3. Quick Start

Get from the box to a stabilized first shot. The camera must be activated through the Insta360 app before first use `[M p.4]`.

1. Charge it. Use the included USB-C cable. It fast-charges with PD, QC, and DCP up to 15 V / 3 A `[M p.5]`. If it will not power on the first time, charge for at least 10 minutes first `[M p.5]`. After a hard shoot, let it cool before charging, and keep it out of a hot parked car `[M p.35]`.
2. Install the Insta360 app on your phone and keep Bluetooth and Wi-Fi on. Power on the camera by rotating the screen horizontal, or by holding the Shutter Button for 1 second `[M p.4]`.
3. Follow the app prompts to connect and activate `[M p.5]`.
4. Hold the camera steady and let the gimbal finish its power-on movement. The manual requires the gimbal to be able to rotate freely at startup `[M p.36]`. Do not force the motors by hand while the camera is off. If a lock slips, power on and off again and the gimbal recenters `[M p.2]`.
5. On the shooting page, leave everything on default, then check the Baseline State table for anything you want changed.
6. Press the Shutter Button once to start recording and once to stop `[M p.8]`.
7. Review the clip in the album by swiping right from the left edge `[M p.14]`.

**Convention worth knowing early:** rotating the screen to vertical while on the Home Page powers the camera off `[M p.5]`. On other pages it only changes the interface orientation. The screen is a power control, not just a display.

## 4. Key Specifications

| Spec | Value | Source |
|---|---|---|
| Release date | June 10, 2026 | `[S]` |
| Dimensions | 52.4 x 169.9 x 38.5 mm (2.06 x 6.69 x 1.52 in) | `[S]` |
| Weight | 233 g (Cosmic Black), 235 g (Stellar White) | `[S]` |
| Sensors | Main 1-inch. Telephoto 1/1.3-inch | `[S]` |
| Sensor effective pixels | About 50 MP (8192 x 6144) | `[S]` |
| Aperture | Main f/1.8. Telephoto f/2.0. Fixed, no variable aperture | `[S]` |
| Focal length, 35mm equivalent | Main 20 mm. Telephoto 60 mm | `[S]` |
| Minimum focus distance | Main 9 cm. Telephoto 15 cm | `[S]` |
| Zoom | 1 to 15x since firmware 1.1.15. 1 to 12x on earlier firmware, which the manual describes. Up to 22.5x with the Ultra Telephoto Lens accessory | `[B]`, `[S]`, `[M p.8]` |
| Zoom steps | 1x, 2x, 3x, 6x, 12x, 15x. At the 20 mm main lens that is 20, 40, 60, 120, 240, and 300 mm equivalent (arithmetic from the stated base, not read from the screen). The 3x step is the 60 mm telephoto lens | `[B]` |
| Zoom steps with Ultra Telephoto Lens | Each step multiplied by 1.5, to 22.5x, which is 450 mm equivalent. The creator confirms the figure but does not own the lens | `[S]`, creator-confirmed, untested |
| Max video | 8K at 30 fps, 4K up to 120 fps, 1080p up to 240 fps | `[B]` |
| Shooting modes | Video, PureVideo, Slow Motion, Timelapse, TimeShift, Panorama, Photo | `[M p.16-17]` |
| Color modes | Standard, Dolby Vision, 10-bit I-Log | `[M p.14]` |
| Aspect ratios | 16:9, 2.35:1, 1:1 landscape. 9:16, 1:1 portrait. Vertical 4K30 added in 1.1.15 | `[M p.13]`, `[S]` |
| Stills | UltraPhoto and 200 MP Scenic Panorama named in the manual `[M p.16-17]`. UltraPhoto shoots JPG, and DNG raw when selected, at about 10 MB per JPG and about 80 MB per DNG. UltraPhoto at 16:9 is 7680 x 4320 (about 33 MP) for both JPG and DNG. A plain photo is about 5 MB as JPG, with dimensions not read `[B]`. The 37 MP figure is from coverage and does not match, so it may belong to another aspect ratio or mode, which is untested | `[B]` / `[T]` ⚠️ |
| Scenic Panorama output | 20224 x 10112 JPG (about 204 MP, 2:1), 72.9 MB in one shot, shot with the camera set to 16:9 | `[B]` |
| 360 Panorama output | 8000 x 4000 JPG (32 MP, 2:1 equirectangular), about 19 MB. Spins in the Insta360 phone app. Shot with the camera set to 16:9. Opens as a flat, heavily distorted frame in an ordinary viewer | `[B]` |
| Live Photo output | 3-second MP4. The manual says Live Photos do not support UltraPhoto `[M p.16]` | `[B]` |
| Gimbal modes | Roll Lock, Roll and Tilt Lock, FPV, FPV-V | `[M p.17]` |
| Gimbal controllable range | Pan -57 to 235 deg. Pitch -57 to 120 deg. Roll -50 to 50 deg | `[S]` |
| Gimbal max control speed | 210 deg per second | `[S]` |
| Touchscreen | 2.0 in OLED, 318 x 564, 1000 nits, 60 Hz | `[S]` |
| Detachable remote preview range | Up to 20 m (66 ft), open and interference-free | `[M p.21]`, `[M p.36]` |
| Microphones | 4 total: 3 on the main unit, 1 on the remote | `[S]` |
| Battery | 1550 mAh main unit. 210 mAh remote | `[S]` |
| Battery life | 240 min at 1080p24, screen off, Wi-Fi off, 25 C | `[S]` |
| Charging | 80% in about 23 min, 100% in about 38 min at 15 V / 3 A | `[M p.5]`, `[S]` |
| Storage | 47 GB internal. microSD up to 2 TB (Lexar and SanDisk) | `[M p.4]`, `[S]` |
| Connectivity | USB-C 3.0. Wi-Fi 6 on the main unit. Bluetooth BR/EDR/BLE | `[S]` |
| Operating temperature | 0 to 40 C (32 to 104 F) | `[M p.35]` |
| Water and dust | Not waterproof, splashproof, or dustproof | `[M p.35]`, `[S]` |
| Wide-angle lens | Expands field of view to 108 degrees | `[M p.28]` |
| ND filter set (Insta360) | ND4, ND16, ND64 | `[M p.28]` |

## 5. Essential Parameters

**Exposure.** Basic mode gives you one exposure control. Pro mode adds ISO and shutter speed and lets you mix automatic and manual, for example fixing the shutter for motion rendering while letting ISO float `[M p.15]`. That mixed state is the one to watch: the camera can look fully manual while one value is still chasing the scene. Metering decides what the camera protects. Face Priority sets brightness by faces, which is right for a talking subject and wrong for a street scene where a face fills a corner of the frame. Matrix reads the whole image `[M p.15]`. The manual does not state ISO or shutter ranges. Firmware 1.1.15 lists slower video shutter speeds, 1/15 s to 1/5 s `[S]`.

**Color.** Three layers stack here. Color Mode sets the capture curve: Standard is ready to use, Dolby Vision is an HDR format, and 10-bit I-Log gives wider grading room but needs post-production grading `[M p.14]`. Filters then apply a color profile on top, with an intensity control, except for Leica profiles `[M p.14]`. White Balance is a fixed temperature or automatic `[M p.15]`. Pro mode also exposes saturation, sharpness, and contrast `[M p.14]`. A flat-looking file usually means log, not a fault. Firmware 1.0.283 added an I-Log color preview `[S]`, which helps you judge a log shot on the screen. A strange-looking file usually means a filter or Beauty Mode, not the sensor.

**Focus and focal length.** AF-C and AF-S carry their usual meanings, continuous and single autofocus. Product Showcase is listed in the manual with no further description `[M p.15]`. Breathing Compensation holds image magnification steady while focus changes, which keeps rack focus looking natural `[M p.15]`. Focal lengths change by tapping the focal length control, a quick push on the Zoom Slider, or a push-and-hold for smooth zoom `[M p.8]`, `[M p.12]`. The manual states a 12x maximum. Current firmware reaches 15x `[B]`. The fixed steps are 1x, 2x, 3x, 6x, 12x, and 15x, with the 3x step landing on the 60 mm telephoto lens `[B]`. The manual does not list them. Firmware 1.2.7 added an AF subject frame `[S]`.

**Motion.** The gimbal mode defines how the camera answers your hand. Roll Lock keeps the horizon level and lets pan and tilt follow you, which suits walking. Roll and Tilt Lock also fixes tilt for dolly and pan style shots. FPV follows handle movement in every direction. FPV-V does the same but stays perpendicular to the handle when recentered `[M p.17]`. Follow speed (Slow, Medium, Fast) sets how eagerly it follows, and is only active while recording. Firmware 1.2.7 adds five joystick speed levels and a Beginner Gimbal Mode `[S]`, so treat the manual's three speed options as launch firmware. Auto Tracking locks onto a subject by joystick, double tap, or drawing a box, and Smart Framing places the subject at a chosen point on a 3x3 grid `[M p.18-19]`. If the subject is lost, people are searched for indefinitely, pets time out after 10 seconds, and anything else after 5 seconds `[M p.19]`. The bench times match: about 10 seconds for animals and 5 seconds, within a tenth, for other subjects `[B]`. Drawing a box and double tapping performed the same by eye. A small subject locks poorly, and by feel it needs to fill roughly 10 to 15 percent of the frame, so zoom in or move closer before locking `[B]`.

**Format.** Orientation, aspect ratio, resolution, and frame rate live under a swipe up from the bottom `[M p.13]`. PureVideo is a separate shooting mode for low light, with reduced noise `[M p.16]`. Slow Motion is a high frame rate mode `[M p.16]`. Timelapse is for a stationary camera and TimeShift for hyperlapse while moving `[M p.16]`.

**Sound.** There are three microphones on the body and one on the detachable remote `[S]`. The Audio Settings let you choose the built-in mics or an external device `[M p.13]`. A Mic Pro receiver on a USB-C adapter is detected automatically `[M p.22]`. Mic Pro transmitters can also pair over Bluetooth, and the manual states up to two wireless microphones are supported `[M p.13]`, `[M p.22]`. Two transmitters connecting this way works in practice `[B]`. Firmware 1.1.15 added Stage Mode, with Stage Audio and Ambient Audio options, which the manual does not cover `[S]`.

**Storage and transfer.** Internal storage is 47 GB, or insert a microSD `[M p.4]`. Move files by the app, by NFC tap and transfer, by USB-C to a phone or computer, or by pulling the card `[M p.23-25]`. Power off before removing the card to avoid corruption `[M p.25]`.

## 6. Why This Camera Earns Its Place

The Luna Ultra's defining feature is that it stabilizes mainly by moving the camera. The manual calls it a three-axis mechanical gimbal with four modes tuned for walking, sports, and creative angles `[M p.17]`. It does not say whether electronic stabilization is also applied. For a shooter who covers everything from racecars to alleyways to family afternoons, that means usable handheld footage from a camera that stays in a pocket, with no rig and no setup time. Quick Capture lets you power on by rotating the screen and be recording almost immediately `[M p.13]`.

It also carries two sensors, so focal length changes between a main lens at 20 mm equivalent and a telephoto at 60 mm equivalent `[S]`. Few cameras this small give you a real second lens. The practical effect is that you can reframe a subject without walking, and the tracking system can hold it while you do `[M p.18-19]`.

The detachable touchscreen remote changes where you can put the camera. It previews at distance, controls shooting, and carries its own microphone `[M p.21-22]`. That makes low placements, high placements, and shots where you are in the frame practical. Combined with the magnetic and 1/4-inch mounting options in your kit, it is the one camera on the shelf designed around being placed rather than held.

It also loses in specific ways, and they matter. It is not waterproof, splashproof, or dustproof `[S]`, and the manual says it is intended for handheld use, not for motorcycling, cycling, or skiing `[M p.36]`. Sudden temperature or humidity swings can fog the inside of the body `[M p.36]`. The sensor is smaller than the G9's, there is no interchangeable lens, and the manual says nothing about raw stills. Against the Hero13 it gives up toughness. Against the GO Ultra it gives up size. Treat it as the grab-and-go camera for stabilized, flexible shooting in dry, moderate conditions, and let the others take the harsher or tinier jobs.

## 7. Recipes

### Recipe 1: Daylight walking shot

**Scene.** Walk and talk down a street, or follow a path, in good light.

**Settings.**
- Video mode, landscape, 16:9 `[M p.13]`.
- Gimbal Roll Lock, follow speed Medium `[M p.17]`.
- Basic mode, Beauty Mode off, no Filter, Standard color `[M p.14]`.
- Metering Matrix, focus AF-C `[M p.15]`.
- Resolution and frame rate: choose from the swipe-up menu. Higher resolutions use storage fast, and the internal 47 GB is limited for 8K `[M p.4]`, `[T] ⚠️`.

**Why it works.** Roll Lock keeps the horizon level while letting the camera follow your turns. Medium follow speed is the manual's suggestion for casual walking and everyday shooting `[M p.17]`. Matrix metering protects the whole scene instead of chasing a face.

**What to expect.** Steady footage with a natural horizon. Footage with Beauty Mode and filters off is as close as this camera gets to a neutral baseline.

**What can go wrong.** A bumped right custom button changes the filter mid-walk `[M p.9]`. Rotating the screen to vertical on the Home Page powers the camera off `[M p.5]`. Heavy rain or a storm is a day to leave it in the case `[M p.36]`.

### Recipe 2: Night alley, handheld

**Scene.** A narrow alley with mixed light: streetlights, shop windows, a dark far end.

**Settings.**
- PureVideo mode, which the manual positions for low light and night with reduced noise `[M p.16]`. A third-party launch note ties PureVideo to 4K at 60 fps `[T] ⚠️`, so confirm the available resolutions on the camera.
- Pro mode image settings `[M p.14]`. Set White Balance to a fixed temperature if auto drifts between light sources `[M p.15]`.
- Metering Matrix `[M p.15]`.
- Gimbal Roll Lock. Follow speed Slow if you are moving carefully, Medium at a normal walking pace `[M p.17]`.
- Optional: the Black Mist filter, which softens highlights and reduces sharpness `[M p.28]`.

**Why it works.** PureVideo is the camera's purpose-built low-light path. A fixed white balance stops the color from shifting as you pass from one light source to the next. Black Mist spreads bright lights into a glow, which suits streetlights.

**What to expect.** Cleaner shadows than standard video mode, with visible light sources that bloom if the filter is on.

**What can go wrong.** Auto exposure can pump as you walk from dark to bright. If you want to grade later, 10-bit I-Log gives more room `[M p.14]`, but the manual does not state how it behaves in low light, so shoot a test. Coming in from the cold to a warm room can fog the camera, so let it warm up in the cover first `[M p.36]`.

### Recipe 3: Fast subjects, a racecar, a dog, a kid on a bike

**Scene.** Something moving quickly across the frame while you stand still.

**Settings.**
- Video or Slow Motion mode. Slow Motion uses a high frame rate for overcranked footage `[M p.16]`. Check the swipe-up menu for the real rates.
- Gimbal follow speed Fast, which the manual suggests for sports and running pets `[M p.17]`.
- Auto Tracking by drawing a box around the subject, since a car is not a pre-detected human or pet `[M p.18]`.
- Pro mode: set shutter manually for the motion look you want. An ND filter lets you slow the shutter in bright light without overexposing `[M p.28]`.

**Why it works.** Drawing a box lets the tracker follow arbitrary objects. Double tap performed the same by eye on the bench, so use whichever is quicker `[B]`. Keep the subject at roughly 10 to 15 percent of the frame or larger, because smaller subjects lock poorly `[B]`. Fast follow speed keeps the camera from lagging behind a quick subject.

**What to expect.** A tracked subject that stays in the frame while you reposition with the joystick `[M p.18]`.

**What can go wrong.** The tracker gives up on non-human, non-pet subjects after 5 seconds without reacquiring them `[M p.19]`. A subject that disappears behind a fence post and reappears late is gone. Tracking is also limited in rapid movement, obstruction, and very low light `[M p.19]`. **Safety:** the manual says the camera is for handheld use and not for motorcycling, cycling, or skiing `[M p.36]`. Stand beside the road or track, do not mount it to the vehicle.

### Recipe 4: Two-person interview with two Mic Pro transmitters

**Status: partly bench-tested.** Both transmitters pair with the Luna over Bluetooth and connect without issue `[B]`. Channel behavior and range are still to be recorded.

**Scene.** You and another person, each wearing a transmitter, recording dialogue into the Luna.

**Settings.**
1. On the Luna, swipe down from the top, open Accessories or Wireless Mic, then triple-press the transmitter power button to enter pairing `[M p.23]`.
2. Repeat for the second transmitter. The Luna supports up to two wireless microphones `[M p.13]`, `[M p.22]`. Keep both transmitters on the same firmware.
3. Confirm in Audio Settings that the recording device is the external microphone `[M p.13]`.
4. After a factory reset, repeat steps 1 and 2, because the reset drops the transmitter pairings `[B]`.
5. Clip each transmitter to the speaker, and fit the deadcat outdoors. Insta360 calls it the Windshield, and one ships with each transmitter `[Mic Pro manual p.18]`.

**What the sources say.** Insta360's compatibility page lists the Luna Ultra with Bluetooth connection supported for the Mic Pro transmitter, requiring transmitter firmware v1.0.0.0 or later `[S]`. The Mic Pro product page says direct transmitter-to-camera audio works with the Luna Ultra and supports dual-mic connection `[S]`. The Luna manual agrees, stating up to two wireless microphones `[M p.22]`. The Mic Pro manual in the folder says direct Bluetooth supports one transmitter and does not name the Luna `[Mic Pro p.24]`, but that manual describes the product as it launched, before Luna support, so treat it as dated for this camera. Your bench result matches the official pages `[B]`.

**Your kit.** You have two transmitters and no receiver. The Luna Creator Bundle includes only the transmitter `[M p.2]`, and Mic Pro is sold in a transmitter-only package `[Mic Pro p.5]`. Direct Bluetooth is therefore your route, and it works. Without a receiver, the transmitters cannot feed the G9, because the Mic Pro manual's route to a digital camera goes through the receiver and a 3.5mm cable `[Mic Pro p.28]`. For the G9, use the DJI Mic Mini.

**Still to test.**
1. Do the two voices record to separate channels or to one mix? Record which.
2. How far apart can the two speakers and the camera be before dropouts?
3. Does a transmitter keep working when you put the camera in your pocket or on a magnetic mount?

**Backup.** Each transmitter can record internally as a safety backup if the wireless link drops `[Mic Pro p.2]`, `[Mic Pro p.49]`. Clap once at the start to sync the files later. A third-party tracker says firmware 1.1.0.7 changed internal recordings to keep only basic timecode and to apply the default processing algorithm `[T]` ⚠️. The manual describes separate original and processed files `[Mic Pro p.50]`, so check which files each of your transmitters actually saves. The manual describes automatic start and stop with camera recording only for Insta360 cameras such as the X5 `[Mic Pro p.49]`, so do not assume the Luna triggers it.

**What can go wrong.** A transmitter that is still paired to something else will not show up. Turn off other Bluetooth devices first, and restart the transmitter and the camera if it is missing `[Mic Pro p.25]`.

## 8. Common Mistakes

**"Why did my camera just turn off?"** Rotating the screen to vertical while on the Home Page triggers power-off `[M p.5]`. The screen rotation is wired to power, and the Adaptive Portrait/Landscape setting makes rotation meaningful for capture too `[M p.12]`. Hold the screen steady, or change orientation from the shortcut menu.

**"Where did my footage go?"** Files save to either the 47 GB internal storage or the microSD, depending on the Storage Management setting `[M p.4]`, `[M p.12]`. If you changed the target, files from different sessions land in different places. Check the target before you shoot and after you transfer.

**"Why is my footage flat and gray?"** You probably selected 10-bit I-Log, which captures a wide range and needs grading in post `[M p.14]`. Log footage is supposed to look flat. If you are not grading, use Standard. Newer firmware previews log with color on the screen `[S]`, but the recorded file still needs grading `[M p.14]`.

**"Why does the look keep changing?"** By default the right custom button switches filters `[M p.9]`, and the camera does not announce it. Beauty Mode also smooths faces in-camera `[M p.14]`. Clear both in the reset ritual, or remap the button in Custom Button Settings. Firmware 1.2.7 can also save Beauty settings `[S]`, so check whether a saved value is active.

**"Why did it lose the car?"** For subjects that are not people or pets, the tracker gives up after 5 seconds without finding the subject again `[M p.19]`. It is designed to hold on, not to guess. Keep the subject visible or re-draw the box.

**"Can I mount it on the bike or the car?"** The manual says no. It is intended for handheld filming and not for high-intensity activity such as motorcycling, cycling, or skiing `[M p.36]`. It is also not water-resistant `[M p.35]`. Use the Hero13 for those jobs.

## 9. Advanced Learning Path

1. **Know the baseline.** Run the reset ritual until it takes two minutes. Shoot a short test clip to confirm. *Success:* you can predict what a clip will look like before you press record.
2. **Gimbal literacy.** Walk the same route four times, once per gimbal mode. *Success:* you can say which mode a clip used just by watching it.
3. **Manual exposure.** Use Pro mode with a fixed shutter and floating ISO, then fixed everything. Add the ND filter in bright light. *Success:* consistent motion blur across a changing scene.
4. **Log and grading.** Shoot the same scene in Standard and 10-bit I-Log, then grade the I-Log clip to match. Link your result to the video production standards in `../../../../video`. *Success:* a graded clip you cannot tell from the Standard one, with more headroom.
5. **Multi-device audio.** Complete Recipe 4's bench test, then add timecode or clap sync with the Mic Pro internal recordings. *Success:* a recorded interview you can edit with no audio dropouts.

## 10. Pairs Well With

**In your kit, with the guide's confidence level:**
- **Battery Handle** (Creator Bundle) `[M p.26]`. Adds a 1000 mAh battery and a built-in tripod, with a 1/4-inch thread underneath.
- **1/4-inch Thread Handle** `[M p.27]`. Built-in tripod, standard thread.
- **Wide-Angle Lens** (Creator Bundle). Field of view to 108 degrees `[M p.28]`.
- **Ultra Telephoto Lens** (not in your kit). Supported since firmware 1.1.15. Multiplies each zoom step by 1.5, to 22.5x or 450 mm equivalent `[S]`. The creator confirms the figure, and the lens is still unavailable to buy.
- **SmallRig VND, CPL, and 1/4 Black Mist set.** Named for the Luna Ultra on its listing `[T] ⚠️`. Not in the manual. Test fit and check it does not vignette at the wide end of the zoom.
- **Insta360 Black Mist and ND filters.** The manual lists these as optional `[M p.28]`.
- **Mic Pro transmitters, two.** Both connect to the Luna over Bluetooth `[B]`. See Recipe 4. For the G9, use the DJI Mic Mini, which you report works well.
- **Protective Cover.** Stores the Mic Pro with back clip, the wide-angle lens, and a Black Mist filter `[M p.26]`.
- **Magnetic Mount accessory.** Attaches via the 1/4-inch Thread Handle `[M p.28]`.
- **Mounts and arms.** Your magic arm clamp kits, Super Clamp, Arca-Swiss adapter, and magnetic stands all use 1/4-inch or magnetic interfaces. Compatibility with the Luna's mounting latch is not documented `[M]`. The camera contains magnets, so keep it away from pacemakers `[M p.37]` and store it away from other magnetic objects `[M p.34]`.
- **Anker 5K power bank.** See test list item 8.

**Not compatible:** the Insta360 Ring Remote works with the X5 and GO Ultra only `[Ring Remote QSG v1.3]`, and the creator confirms it belongs with the GO Ultra. It will not trigger the Luna. Use the detachable touchscreen remote for that job `[M p.21]`.

**Cross-references.** Audio chain concepts will live in `../../../concepts/` once written. Video production standards are in `../../../../video`.

## Bench log

Results reported by the creator at the camera. The creator reports current firmware on every device as of 2026-11-27. The Luna was read as 1.2.7 and both Mic Pro transmitters as 2.2.0.4 on 2026-11-28. Other devices have not been read, so their rows say current.

| Date | Firmware | Result |
|---|---|---|
| 2026-11-27 | current | 8K at 30 fps is available. `[B]` |
| 2026-11-25 | 1.2.7 (creator-reported) | 4K up to 120 fps and 1080p up to 240 fps are available. Zoom steps are 1x, 2x, 3x, 6x, 12x, and 15x. `[B]` |
| 2026-11-27 | current | Two Mic Pro transmitters connect to the Luna over Bluetooth without issue. `[B]` |
| 2026-11-27 | current | Zoom range is 1 to 15x on current firmware. Original firmware was 1 to 12x. `[B]` |
| 2026-11-28 | 1.2.7 | Firmware read from the Insta360 phone app, which showed the Luna as current. It was the last device connected to the app. `[B]` |
| 2026-11-28 | transmitters 2.2.0.4 | Both Mic Pro transmitters are on firmware 2.2.0.4. `[B]` |
| 2026-11-27 | n/a | The Ring Remote is for the GO Ultra, not the Luna. `[B]` |
| 2026-11-27 | n/a | Creator compared the updatemystuff.com firmware tracker with Insta360's release notes and found them matching. `[S]` |
| 2026-11-27 | current | Insta360's compatibility page lists the Luna Ultra for direct Bluetooth with the Mic Pro transmitter and dual-mic connection. Matches the bench result. `[S]` |
| 2026-11-29 | current | Scenic Panorama: 20224 x 10112 JPG, 72.9 MB. About 204 MP, so the manual's 200 MP figure holds. `[B]` |
| 2026-11-29 | current | 360 Panorama: 8000 x 4000 JPG, about 19 MB. Spins in the phone app. Flat and heavily distorted in a laptop viewer, as expected for an equirectangular file. `[B]` |
| 2026-11-29 | current | UltraPhoto: about 10 MB per JPG and about 80 MB per DNG. The camera shoots JPG and DNG when raw is selected. Regular photo is about 5 MB JPG with no raw to compare. `[B]` |
| 2026-11-29 | current | Live Photo is a 3-second MP4. `[B]` |
| 2026-11-29 | current | UltraPhoto at 16:9 is 7680 x 4320 for both JPG and DNG. Plain photo dimensions not read. `[B]` |
| 2026-11-29 | current | Panorama capture is gimbal-driven. Scenic steps left, down 4 or 5 times, slightly right, down again, for about 6 columns, then stitches. The 360 does the same through a full circle. An icon at middle left switches between the two. Creator's estimate of counts. `[B]` |
| 2026-11-29 | current | Panorama capture time is under 15 s for Scenic and under 30 s for the 360. No seams or ghosting seen in the riverfront shots. All shots were on a monopod with the four-arm base extended. `[B]` |
| 2026-12-02 | current | The Luna has a factory reset, absent from the manual, at the bottom of the Settings page. It wipes every setting, including the Mic Pro transmitter pairings, which must be added again. It does not touch the SD card or firmware. `[B]` |
| 2026-12-02 | current | Drawn-box lock and double-tap lock performed the same by eye. Small subjects lock with more difficulty, and the creator's feel is that a subject needs to fill about 10 to 15 percent of the frame. Estimate by feel, not measured. `[B]` |
| 2026-12-02 | current | Auto Tracking gives up on a lost subject after about 5 seconds for non-human, non-animal subjects (measured within a tenth of a second) and about 10 seconds for animals. This matches the manual. `[B]` |
| 2026-12-02 | current | Factory Reset is labeled so, asks for confirmation, and returns the out-of-box state: everything auto, 4K 60 fps, Face Priority metering, AF-C focus, breathing compensation off, Adaptive orientation, internal mics, Quick Capture records video at default settings, the camera asks whether to use the card, gimbal Beginner Mode at Medium speed, Beauty Mode off, Filters off, Color Mode Auto. Custom buttons: left single Flip Camera, left double Enter 360 Pano, right single Switch Filter, right double Recenter gimbal. Joystick speed is Medium. `[B]` |
