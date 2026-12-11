---
title: Panasonic Lumix DC-G9
maker: Panasonic
device_type: mirrorless camera
manual: Owner's Manual for advanced features (DVQP1402, 377 PDF pages, with firmware chapters F-1 to F-36 appended, covering firmware 1.1 to 2.5). Basic Owner's Manual (DVQX1310, 128 pages, Nov 2017). 6K/4K Photo Quick Guide (DVQW1250ZA, 2 pages)
page_offset: printed page = PDF page for both manuals (offset 0). Firmware chapter pages are written [M F-n]. Basic manual pages are written [Basic p.N]
firmware_documented: the creator reads body firmware 2.7 and lens firmware 1.1 (Lumix G Vario 14-42mm f/3.5-5.6) on 2026-11-28. The advanced manual covers firmware up to 2.5. Versions 2.6 and 2.7 are bug-fix releases that no manual here describes
status: draft
---

# Panasonic Lumix DC-G9

A Micro Four Thirds mirrorless camera built for stills and fast action, with a 20 MP sensor, in-body stabilization, 6K and 4K burst capture, and two card slots. This guide covers the camera as the creator uses it: manual mode, raw files, fast subjects, and low light. Page references like `[M p.187]` use the advanced manual's page numbers. Source tags are defined in `../../../tooling/verification.md`, and word choices follow `../../../tooling/terminology.md`.

A companion file, `g9_community_settings.md`, holds what experienced shooters recommend, a glance table, and a saved family default for a custom slot.

## Known gaps

The manuals describe a launch-era camera plus firmware chapters up to 2.5. Four gaps matter:
- **Lens coverage.** The manuals document the Leica 12-60 mm lens `[Basic p.121]`. They say nothing specific about the 14-42 mm or 45-150 mm lenses in this kit. Anything that depends on the lens, such as Dual I.S., is a test item.
- **Firmware 2.6 and 2.7.** No manual here describes them. The tracker lists them as bug fixes `[S]`.
- **V-Log.** The camera has no activation key installed, so V-Log L is a feature this unit does not have. It is documented in the firmware chapters as needing the optional Upgrade Software Key, DMW-SFU1 `[M F-25]`.
- **Third-party gear.** The manual names only Panasonic microphones `[M p.311]`. It says nothing about a DJI Mic Mini, a pinhole lens, or any third-party accessory.

## Firmware timeline

Source: the updatemystuff.com tracker for the DC-G9, which links to Panasonic's own change documents. The creator checked this tracker against Panasonic's notes on 2026-11-28 and asked that it be treated as checked, so entries are tagged `[S]`. The tracker does not name the author of its summaries, and says some entries cite Panasonic's "Operating Instructions for the Change of Specifications".

| Version | Date | Changes that touch this guide |
|---|---|---|
| 2.7 | Apr 25, 2022 | Fixes a bug where the shooting mode saved in a custom set was not restored |
| 2.6 | Jan 11, 2022 | LUMIX Tether crash fixes on macOS; fixes a motion picture Rec Quality problem on Windows |
| 2.5 | Nov 4, 2021 | DJI RS 2 and RSC 2 gimbal tracking; Focus Ring Control |
| 2.4 | Jun 9, 2021 | Improved AF tracking with head recognition; Red REC Frame indicator; vertical video playback; Frame Marker; AC adaptor Economy |
| 2.3 | Nov 24, 2020 | Fixes overexposure in burst shooting; better viewfinder quality in Creative Video mode |
| 2.2 | Jul 21, 2020 | Tripod grip support; stability with the 12-32 mm lens |
| 2.1 | Feb 17, 2020 | Reduces picture freezing in burst recording with a flash |
| 2.0 | Nov 19, 2019 | Animal detection AF; AF-ON Near and Far; 4K 10-bit recording options; HLG; Variable Frame Rate; V-Log L with the paid key; waveform monitor; Profoto support |
| 1.3 | Jul 9, 2019 | Smooth aperture control in video; remote shutter improvements; headphone volume fix |
| 1.2 | Oct 23, 2018 | Less focus shift to the background in AFC and video; better exposure under fluorescent light |
| 1.1 | May 30, 2018 | L.Monochrome D and Grain Effect; Live View Boost; Operation Lock for dials; better video AF tracking and I.S. with wide zoom lenses |

Panasonic's firmware chapters in the manual cover 1.1, 1.3, 2.0, 2.4, and 2.5 `[M F-1]`. The body is on 2.7 `[B]`, so every chapter applies. Wherever a firmware chapter adds or changes something this guide describes, the passage cites `[M F-n]`.

## Test list

Bench results from the creator are dated in the Bench log at the end of this guide.

1. **Dual I.S. on the 14-42 mm and 45-150 mm.** The manual says the stabilizer in use depends on the lens, and that the screen icon shows which one is active `[M p.145]`. It documents only Panasonic lenses compatible with Dual I.S. in general. Check the icon with each kit lens and record it.
2. **Pinhole lens.** The Thingyfy Pinhole Pro is a Micro Four Thirds mount `[T] ⚠️`. The manual does not say whether the shutter releases with no lens electronics or how metering behaves. Test it in manual mode.
3. **DJI Mic Mini into the 3.5 mm jack.** The creator reports it works well `[B]`. The manual names only Panasonic microphones `[M p.311]`. Record the connection, the Mic Level Adj. setting that gave a clean level, and whether Wind Cut helps with the deadcat on.
4. **High Resolution Mode output.** The manual lists the 80 MP size as XL, 10368 x 7776 pixels, but says Quality is not available in this mode `[M p.187]`, `[Basic p.118]`. Shoot one frame and record the file format and size.
5. **6K Photo Pre-Burst with a real fast subject.** The race car and plane use case is off-season. Test it on a stand-in and record what it catches, and the heat and battery behavior in cold weather.
6. **Cold weather.** The body is rated to minus 10 degrees C, and battery performance may drop between minus 10 and 0 degrees C `[Basic p.119]`. Record real shot counts.
7. **Lens weather sealing.** The body spec says dust and splash proof `[Basic p.120]`. The manual states the same for the 12-60 mm lens `[Basic p.121]`, and says nothing about the 14-42 mm or 45-150 mm.
8. **Defaults at reset.** The manual documents what [Reset] clears `[M p.231]` but lists few default values. Run a reset and record the defaults in the Baseline State table.

---

## 1. Lineage

*Facts in this section come from general background knowledge, not from the manual, and are unchecked until reviewed* ⚠️

The G9 sits on the Micro Four Thirds mount, a standard Olympus and Panasonic agreed on in 2008 for mirrorless cameras with a short flange distance and a sensor smaller than full frame. Panasonic's Lumix G line started in 2008 with the G1, which was the first Micro Four Thirds camera, and Panasonic became known early for putting serious video features into stills cameras. The GH series carried that idea for video, and the G9 was the stills-first counterpart.

The G9 arrived in late 2017 as Panasonic's flagship for photographers, with a top-plate status screen, dual card slots, and a high-resolution mode that stacks eight shifted exposures into one 80 MP image. Its signature trick was 6K Photo, a burst mode that saves frames from a 30 frames per second video file. Firmware over four years added animal detection, 10-bit recording, and an optional paid log profile, and the camera's last update is version 2.7 from April 2022 `[S]`.

For a shooter, the useful fact is that the G9 was built to be configured, not left on automatic. A camera with this many assignable controls hides state in many places, which is why the Baseline State section below is long.

## 2. Baseline State

The G9 hides state in switches, dials, and menu items you stop noticing. A function lever near the shutter, a silent mode, and a shutter type setting can all change what a file is without any warning on the screen.

| Setting | Where it lives | What it does to the result | Default | Source |
|---|---|---|---|---|
| Function lever, MODE2 | Lever near the shutter. Assigned in Custom > Operation > Fn Lever Setting | Turns on whatever function is assigned. The assigned function is Silent Mode by default, so one flick of the lever changes the shutter, flash, and sounds | Silent Mode on MODE2 | `[M p.48]`, `[M p.63]` |
| Silent Mode | Rec menu; function lever | Fixes the shutter type to electronic, forces flash off, turns off the AF assist lamp and sounds. Electronic shutter can distort fast subjects and show stripes under LED or fluorescent light | OFF | `[M p.198]`, `[M p.199]` |
| Shutter Type | Rec menu | AUTO chooses by conditions. MSHTR is mechanical, EFC is electronic front curtain, ESHTR is fully electronic. Flash works with the first two only | AUTO | `[M p.199]` |
| Quality | Rec menu | JPEG, RAW, or RAW plus JPEG. Raw files are always recorded at 4:3, 5184 x 3888 | not stated | `[M p.187]` |
| Aspect Ratio | Rec menu | Crops the JPEG, and shows grey areas in playback of a raw file shot at another ratio | not stated | `[M p.185]`, `[M p.187]` |
| Photo Style | Rec menu | Contrast, saturation, and tone for the JPEG and the preview. It can change what you judge on the screen | not stated | `[M p.188]` |
| Highlight Shadow, i.Dynamic, i.Resolution | Rec menu | In-camera tone and detail processing that changes JPEG output | not stated | `[M p.192]`, `[M p.193]` |
| Long Shtr NR | Rec menu | Noise reduction on long exposures, which doubles the wait | not stated | `[M p.195]` |
| ISO and Extended ISO | Rec menu | Extended ISO adds ISO 100 for stills. The base list runs 200 to 25600 | not stated | `[Basic p.117]`, `[M p.194]` |
| Min. Shtr Speed | Rec menu | Sets the slowest shutter Auto ISO will choose | not stated | `[M p.194]` |
| Live View Boost | Custom > Monitor / Display | Makes the screen brighter than the recorded image, so a bright screen is not a bright file. It does not work while recording video or 6K/4K photo | not stated | `[M F-6]` |
| Stabilizer | Rec menu; lens O.I.S. switch | Which stabilizer is active depends on the lens. The icon on the recording screen shows it | not stated | `[M p.145]` |
| Drive mode dial | Top dial | Single, burst, 6K/4K Photo, Post Focus, self timer, and others. A bumped dial changes what the shutter does | not stated | `[M p.115]`, `[M p.119]` |
| AF mode with Animal Detection | AF mode button | The face, eye, body, and animal mode detects birds, dogs, and cats by default. It falls back to normal AF if nothing is detected | Animal Detection on | `[M F-10]` |
| Double Slot Function | Setup menu | Relay, Backup, or Allocation recording across the two card slots. Backup writes the same file to both cards | not stated | `[M p.229]` |
| Custom sets (C1, C2, C3) | Mode dial; Setup > Cust.Set Mem. | A recalled set can change dozens of items at once. Edits made on the dial are not saved unless you overwrite the set | initial Program AE settings | `[M p.85]`, `[M p.86]` |
| Operation Lock | Custom > Operation | Locks dials and controls. Firmware 1.1 added dial locks | not stated | `[M p.62]`, `[M F-6]` |
| Mic Level Adj. and Limiter | Motion Picture menu | Input level in 19 steps from minus 12 to plus 6 dB, and a limiter against crackle | not stated | `[M p.169]` |
| Wind Cut or Wind Noise Canceller | Motion Picture menu | Wind Noise Canceller works with the built-in mic only. With an external microphone attached the item is Wind Cut | not stated | `[M p.204]`, `[M p.312]` |
| Lens attached | Physical | Which lens, whether it has a stabilizer switch, and whether it is the lens a recalled set was made for | n/a | `[M p.145]` |
| Card in slot 1 | Physical | Setup saves, loads, and activation codes all use slot 1 | n/a | `[M p.230]`, `[M F-25]` |

**Reset ritual**

1. **Physical.** Check the lens, its O.I.S. switch, and both card slots. Confirm the right card is in slot 1.
2. **Function lever and top dials.** Check the function lever is at MODE1, and read the drive mode dial and the focus mode lever.
3. **Shutter and sound.** Confirm Silent Mode is off, and read Shutter Type.
4. **Quality.** Confirm RAW, RAW plus JPEG, or JPEG on purpose, and the aspect ratio.
5. **Look.** Photo Style, Highlight Shadow, i.Dynamic, and i.Resolution. Turn off anything you did not choose.
6. **Screen.** Read Live View Boost, and remember the screen may be brighter than the file.
7. **Card slots.** Read Double Slot Function.
8. **Custom set.** If a custom set is active, remember what it holds.

The G9 has a documented reset. Setup > Reset clears recording settings, setup settings, and custom settings, and leaves the folder number and the clock alone. Wi-Fi and Bluetooth have a separate reset, and an activation code survives a reset `[M p.231]`, `[M F-25]`. Run it before a shoot that needs a known state, and record the defaults you see in the Test list item 8.

## 3. Quick Start

Mount a lens, charge the battery, insert a card in slot 1, and shoot in Program AE to confirm the camera works. The steps below follow the usual order, not a sequence the manual prescribes.

1. Charge the battery pack, a DMW-BLF19PP rated 7.2 V and 1860 mAh `[Basic p.120]`.
2. Insert the battery and an SD card. Both slots take SDHC and SDXC cards of UHS Speed Class 3, and UHS-I or UHS-II `[Basic p.119]`.
3. Mount a lens. Align the marks and turn until it clicks.
4. Turn the camera on and set the clock.
5. Turn the mode dial to Program AE, press the shutter halfway, then fully.
6. Review the picture. Press the playback button.
7. Set up the camera the way you like it, then work through the Baseline State table.

**Convention worth knowing early:** this camera has several controls that look similar and do different jobs: the drive mode dial on the left, the mode dial on the right, the function lever, and the focus mode lever `[M p.48]`. If something behaves strangely, check the function lever and drive mode dial first.

## 4. Key Specifications

The basic manual has the specification table. Rows tagged `[Basic p.N]` come from pages 116 to 121 of that manual, which describes the launch camera. Later firmware changed some entries, and those carry `[M F-n]`.

| Spec | Value | Source |
|---|---|---|
| Mount | Micro Four Thirds | `[Basic p.121]` |
| Sensor | 4/3 inch Live MOS, 20,330,000 effective pixels | `[Basic p.116]` |
| ISO, stills | AUTO and 200 to 25600. 100 available with Extended ISO | `[Basic p.117]` |
| ISO, Creative Video | AUTO and 100 to 12800 | `[Basic p.117]` |
| Shutter, stills | 60 s to 1/8000 s mechanical. 1 s to 1/32000 s electronic. Bulb to about 30 minutes | `[Basic p.117]` |
| Shutter, video | 1/25 s to 1/16000 s | `[Basic p.117]` |
| Burst, mechanical | 12 pictures per second (AFS or MF), 9 (AFF or AFC) | `[Basic p.116]` |
| Burst, electronic | 60 pictures per second (AFS or MF), 20 (AFF or AFC) | `[Basic p.116]` |
| 6K Photo | about 18 MP at 30 fps | `[6K/4K guide]` |
| 4K Photo | about 8 MP at 60 fps | `[6K/4K guide]` |
| Still sizes, 4:3 | L 5184 x 3888, M 3712 x 2784, S 2624 x 1968. High Resolution Mode XL 10368 x 7776 and LL 7296 x 5472 | `[Basic p.118]` |
| Raw | always 4:3, 5184 x 3888 | `[M p.187]` |
| Video, MP4 | 4K up to 60p at 150 Mbps, 4K 30p and 24p at 100 Mbps, FHD up to 60p | `[M p.166]` |
| Video, firmware additions | 4K 10-bit at 30p and 24p, 4:2:2, in MOV. HEVC HLG. HDMI recording options | `[M F-14]`, `[M F-15]` |
| Autofocus | 225 areas, face and eye, tracking, custom multi, 1-area, pinpoint | `[Basic p.116]` |
| Animal detection AF | birds, dogs, cats. Up to 15 faces and 3 bodies combined | `[M F-10]` |
| Stabilization | in-body plus in-lens (Dual I.S.), depending on the lens. Stops of correction not stated in these manuals | `[M p.145]` |
| Metering | 1728-zone multi, centre weighted, spot. Range EV 0 to EV 18 | `[Basic p.117]` |
| Monitor | 3 inch touch, 3:2, about 1.04 million dots | `[Basic p.117]` |
| Viewfinder | OLED 4:3, about 3.68 million dots | `[Basic p.118]` |
| Card slots | two, both SD, UHS-I or UHS-II Speed Class 3 | `[Basic p.119]` |
| Interfaces | 3.5 mm microphone, 3.5 mm headphone, HDMI Type A, USB 3.0, 2.5 mm remote | `[Basic p.119]` |
| Wi-Fi and Bluetooth | 802.11a/b/g/n/ac. Bluetooth 4.2 low energy | `[Basic p.120]` |
| Battery | DMW-BLF19PP, 7.2 V, 1860 mAh. About 380 stills per charge with the 12-60 mm lens on the monitor, CIPA | `[Basic p.120]`, `[M p.27]` |
| Weight | about 658 g with one card and battery. 586 g body only | `[Basic p.119]` |
| Size | about 136.9 x 97.3 x 91.6 mm | `[Basic p.119]` |
| Operating temperature | minus 10 to 40 degrees C. Battery performance may drop between minus 10 and 0 | `[Basic p.119]` |
| Weather sealing | dust and splash proof body | `[Basic p.120]` |

## 5. Essential Parameters

**Exposure.** The G9 has Program AE, aperture priority, shutter priority, and manual on the mode dial. In manual, aperture, shutter, and ISO are all yours, and exposure compensation works only when ISO is on Auto `[Basic p.44]`. ISO up to 25600 exists, but the useful ceiling depends on the scene, and Long Shtr NR runs for as long as the exposure did, so a long exposure keeps you waiting `[Basic p.117]`, `[M p.195]`. Min. Shtr Speed sets the slowest shutter Auto ISO aims for, though the shutter can still go slower when proper exposure needs it `[M p.194]`.

**Shutter type.** Mechanical shutter works with flash and tops out at 1/8000 s. Electronic Front Curtain reduces shake, and electronic shutter removes vibration and runs to 1/32000 s but can distort fast horizontal motion and stripe under LED and fluorescent light `[M p.199]`. This is the setting most likely to change a shot without you noticing, because Silent Mode and the 6K/4K Photo function both force the electronic shutter `[M p.198]`, `[M p.123]`.

**Stabilization.** The camera can use the lens stabilizer, the in-body one, or both, and the lens decides which `[M p.145]`. The icon on the recording screen shows what is active. If an expected icon is missing with a compatible lens, the manual advises a lens firmware update `[M p.145]`. Your lens is on firmware 1.1 `[B]`.

**Focus.** AFS, AFF, AFC, and MF are the focus modes `[Basic p.116]`. The face, eye, body, and animal mode finds subjects for you, including birds, and a touch on the screen or a press of the joystick changes the subject `[M F-10]`, `[M F-11]`. Firmware 2.4 improved detection and added it to the 1-area mode `[M F-32]`.

**Burst and 6K Photo.** Mechanical burst runs to 12 frames per second and electronic to 60 in AFS `[Basic p.116]`. 6K and 4K Photo record a video file and let you pull still frames from it afterward `[6K/4K guide]`. Pre-Burst starts about a second before the shutter press, at the cost of battery and heat `[M p.122]`.

**High Resolution Mode.** The camera combines pre-recorded images into one picture with enhanced resolution, up to 80 MP in the XL size `[M p.196]`, `[Basic p.118]`. It is for still subjects on a tripod, fixes ISO to 1600 or below, and fixes the shutter type to electronic and focus to AFS or MF `[M p.196]`, `[M p.198]`. Other devices may not play the files back `[M p.198]`.

**Video.** MP4 and MOV formats cover 4K up to 60p. Firmware 2.0 added 10-bit 4:2:2 at 30p and 24p in MOV and HLG HDR in HEVC `[M p.166]`, `[M F-14]`. V-Log L needs the Upgrade Software Key, which this camera does not have `[M F-25]`.

**Audio.** The 3.5 mm jack takes an external microphone, and the manual names only Panasonic ones. With an external microphone attached, the mic level shows on screen automatically and the wind control becomes Wind Cut `[M p.312]`. Mic Level Adj. offers 19 steps `[M p.169]`.

**A control that departs from convention:** the function lever. Many cameras have an obvious on and off for silent shooting. This one has a lever that applies a hidden assigned function, which ships as Silent Mode `[M p.63]`.

## 6. Why This Camera Earns Its Place

The G9 is the camera for stills where the file matters. Raw files, a stabilized sensor, two card slots with backup recording, and a body built to take weather make it the one in your kit that you can depend on for a day of work, and the one whose files hold up to a hard edit. The Luna and GO Ultra make video that is easy to share. The G9 makes pictures that are easy to improve.

It is also the camera that can catch a moment you did not time. 6K Photo records 30 frames per second at about 18 megapixels, and Pre-Burst starts recording before the press, which suits cars and planes `[6K/4K guide]`, `[M p.122]`. The cost is a video-based file, heat, battery drain, and an electronic shutter that can bend fast horizontal motion `[M p.123]`.

It loses where size and ease matter. At about 658 g with a battery, it does not disappear on a walk, and you will leave it at home on days when a GO Ultra would have been with you `[Basic p.119]`. It also does not shoot the 8K or 4K 120 video the Luna does, and its video tops out at 4K 60p `[M p.166]`. The small Four Thirds sensor sits behind lenses in your kit that are not fast, so the low-light result depends on the lens as much as the body.

The G9 asks for care in return. It has many controls, each of which can change the result, and the Baseline State above is the price of that flexibility. Treat a shoot with this camera as a setup you verify, and the output is the most consistent of anything in the bag.

## 7. Recipes

### Recipe 1: Manual mode and raw, an ordinary day

**Scene.** A walk, a street, trees, a dirt road, or a family afternoon in steady light.

**Settings.**
- Mode dial to manual. Aperture, shutter, and ISO are set by you `[Basic p.44]`.
- Quality set to RAW or RAW plus a JPEG. Raw is recorded at 4:3, 5184 x 3888 `[M p.187]`.
- Silent Mode off, and the function lever at MODE1 `[M p.63]`, `[M p.198]`.
- Shutter Type on AUTO, or MSHTR if you want a known behavior `[M p.199]`.
- Double Slot Function on Backup Rec, so both cards hold every file. Use two cards of the same speed and capacity `[M p.229]`.
- Photo Style and the tone controls (Highlight Shadow, i.Dynamic, i.Resolution) off or neutral for a raw baseline `[M p.188]`, `[M p.192]`, `[M p.193]`.
- Metering set to match your scene, and AFS for still subjects `[Basic p.116]`.

**Why it works.** Raw files keep the full sensor data for editing, and a known baseline means any difference between two shots is yours, not the camera's. Backup recording puts the day on two cards.

**What to expect.** A repeatable first setup that produces clean raw files and a safety copy.

**What can go wrong.** A bumped function lever turns on Silent Mode and changes the shutter `[M p.198]`. A raw file shot at another aspect ratio shows grey areas in playback `[M p.187]`. Backup recording needs matching cards, and different card types may block recording in some modes `[M p.229]`.

### Recipe 2: Fast subjects with 6K Photo

**Scene.** Race cars and planes are the target. Until spring, any fast subject works as a stand-in: a cyclist, a train, a bird, a dog running. The Bench log marks which subject was used.

**Depends on an untested claim:** the Pre-Burst result with a real fast subject, test list item 5.

**Settings.**
- Drive mode dial to 6K/4K Photo, with 6K 18M at 30 fps `[M p.119]`, `[6K/4K guide]`.
- Recording method set to 6K/4K Pre-Burst for an unpredictable moment, or 6K/4K Burst to start on a full press `[M p.121]`.
- Continuous AF working during recording, and the face, eye, body, and animal mode if the subject is a bird, dog, or person `[M p.121]`, `[M F-10]`.
- Shutter speed fast, in the 1/1000 and up range. In this mode the shutter runs from 1/30 to 1/16000 and Min. Shtr Speed from 1/1000 to 1/30 `[M p.123]`.
- Press the shutter halfway to focus and then press fully ahead of the moment. Burst starts about 0.5 seconds after the full press `[M p.121]`.
- Add markers with the Fn2 button during recording to find the best moment later `[M p.121]`.

**Why it works.** The camera records 30 frames per second and you choose the best one afterward, which beats timing a single press. Pre-Burst records about a second before the press `[M p.122]`.

**What to expect.** A burst file you step through on the camera, then save the best frame as a JPEG `[M p.125]`, `[6K/4K guide]`.

**What can go wrong.** This mode fixes the shutter to electronic, so fast horizontal motion can look bent, and LED lighting can add stripes `[M p.123]`. Pre-Burst drains the battery and heats the body, and in heat the camera can drop back to ordinary burst and stop `[M p.122]`. The mode fixes Quality to JPEG and disables flash `[M p.123]`. HDMI output switches Pre-Burst off `[M p.124]`.

### Recipe 3: An alley at night

**Scene.** A dim alley, a lit doorway, or a street after dark, handheld.

**Settings.**
- Manual mode, with ISO set high enough to hold a handheld shutter. ISO runs to 25600 for stills `[Basic p.117]`.
- Auto ISO with Min. Shtr Speed if you want the camera to protect your shutter speed `[M p.194]`.
- Stabilizer on, and check the icon for which stabilizer is active with the 14-42 mm lens, test list item 1 `[M p.145]`.
- RAW, so the noise and color can be handled in editing `[M p.187]`.
- Live View Boost on for composing, with the knowledge that the screen is brighter than the file `[M F-6]`.
- Shutter Type on mechanical for flash or for streetlights that flicker, and electronic for quiet `[M p.199]`.

**Why it works.** Raw and a stabilized body give the most recoverable result for the least light, and Live View Boost helps you compose in dark places.

**What to expect.** Usable files at high ISO with noise to manage in the edit. A slow kit lens limits how low you can go.

**What can go wrong.** A bright screen from Live View Boost hides how dark the file is `[M F-6]`. Electronic shutter under LED light can stripe `[M p.199]`. Long Shtr NR doubles the wait after long exposures `[M p.195]`.

### Recipe 4: Video with the Mic Mini and a custom white balance

**Scene.** A short video of a person talking, with clean sound and accurate color.

**Depends on an untested claim:** the Mic Mini connection details, test list item 3.

**Settings.**
- Motion Picture menu, MP4, 4K at 30p for a clean file `[M p.166]`.
- Plug the DJI Mic Mini receiver into the 3.5 mm microphone jack. The creator reports this works well `[B]`. The manual names only Panasonic microphones `[M p.311]`.
- Mic Level Adj. set so the level meter peaks safely below the top, and Mic Level Limiter on `[M p.169]`.
- Wind Cut available once an external microphone is attached, and the deadcat on the transmitter for outdoors `[M p.312]`.
- Custom white balance in the White Balance menu: the manual says to place a white object such as a piece of paper in the centre of the frame and press MENU/SET `[M p.112]`. Whether the ColorChecker Passport's neutral target works for this is untested, so try it against a sheet of paper.
- Listen with headphones through the 3.5 mm headphone jack `[Basic p.119]`.

**Why it works.** A custom white balance fixes color at the source, and the transmitter near the speaker beats the built-in microphone for voice.

**What to expect.** Clean voice at a stable level and neutral color that needs little correction.

**What can go wrong.** If noise is recorded while an AC adaptor is in use, the manual says to use a battery instead `[M p.312]`. Do not hold only the microphone when it is attached `[M p.312]`. A custom white balance goes stale when the light changes.

## 8. Common Mistakes

**"Why is my shutter suddenly silent, and why did my flash stop?"** The function lever on MODE2 applies its assigned function, which ships as Silent Mode `[M p.63]`. Silent Mode forces the electronic shutter, turns flash off, and silences the AF assist lamp and beeps `[M p.198]`. Move the lever back to MODE1.

**"Why are there stripes in my photo?"** The electronic shutter under LED or fluorescent light can stripe, and lowering the shutter speed reduces it `[M p.199]`. 6K and 4K Photo and High Resolution Mode force the electronic shutter, so they can do it too `[M p.123]`, `[M p.198]`.

**"Why does my raw file look cropped in playback?"** Raw is recorded at 4:3 whatever aspect ratio you set, and playback shows grey areas matching the ratio at recording time `[M p.187]`.

**"Why can I not change Quality or ISO in this mode?"** High Resolution Mode caps ISO at 1600, fixes the shutter type and focus mode, and does not offer Quality `[M p.198]`, `[M p.187]`. 6K and 4K Photo fix Quality to JPEG `[M p.123]`.

**"Why did my custom settings not stick?"** A recalled custom set does not save changes you make on the dial. Overwrite it with Cust.Set Mem. in the Setup menu `[M p.86]`. Firmware 2.7 also fixed a bug where the shooting mode of a saved set was not restored `[S]`.

**"Why is the screen bright but the file dark?"** Live View Boost brightens the screen above the recorded image `[M F-6]`. Trust the histogram, not the screen.

## 9. Advanced Learning Path

1. **Know the baseline.** Run the reset ritual until it takes two minutes, and record the defaults you find. *Success:* you can predict what a shot will look like before you press the shutter.
2. **Shutter type fluency.** Shoot the same scene with mechanical, electronic front curtain, and electronic shutter, with and without LED light. *Success:* you can say which type a frame used from the distortion and stripes.
3. **Manual exposure.** Work in manual with Auto ISO and Min. Shtr Speed, then fully manual. *Success:* consistent exposure across a changing scene.
4. **Burst selection.** Shoot a 6K Photo burst, step through it, and save the best frame. Link the result to your editing standards in `../../../../video`. *Success:* a sharp frame from a subject you could not time.
5. **High Resolution Mode.** On a tripod with a still subject, shoot an 80 MP frame, and compare detail against a single frame. *Success:* you know where the extra resolution shows.
6. **Audio chain.** Complete Recipe 4's bench test, then compare the built-in microphone against the Mic Mini. Link the result to the audio concepts in `../../../concepts/`. *Success:* a recorded voice you can edit with no dropouts.

## 10. Pairs Well With

**In your kit, with the guide's confidence level:**
- **Lumix G Vario 14-42 mm f/3.5-5.6** (lens firmware 1.1 `[B]`). The manual does not cover it. See test list items 1 and 7.
- **Lumix G Vario 45-150 mm.** The manual does not cover it.
- **Thingyfy Pinhole Pro, Micro Four Thirds mount.** A pinhole lens, `[T]` ⚠️. See test list item 2.
- **X-Rite ColorChecker Passport Photo 2.** For custom white balance in Recipe 4. Not in the manual.
- **Lexar SILVER 1667x UHS-II SDXC cards.** The manual's slots take UHS-I and UHS-II Speed Class 3 cards `[Basic p.119]`.
- **DJI Mic Mini.** Works with the 3.5 mm jack, per the creator `[B]`. Not in the manual.
- **Insta360 Mic Pro.** Not for the G9, because direct connection needs a receiver and a 3.5 mm cable the creator does not have.
- **BlackRapid Cross Shot strap, back-up batteries, and a pan and tilt tripod.** Not in the manual. A tripod is what High Resolution Mode needs `[M p.196]`.

**Not in your kit, noted in the manual:** the Panasonic stereo shotgun microphone DMW-MS2 and stereo microphone VW-VMS10 `[M p.311]`, the Upgrade Software Key DMW-SFU1 for V-Log L `[M F-25]`, an AC adaptor and DC coupler `[M p.312]`, and a remote shutter such as the DMW-RSL1 for tripod work `[M p.121]`.

**Cross-references.** Audio chain concepts will live in `../../../concepts/` once written. Editing and grading standards are in `../../../../video`. The Luna Ultra guide is `../../insta360/luna_ultra/luna_ultra_guide.md`.

## Bench log

Results reported by the creator at the camera.

| Date | Firmware | Result |
|---|---|---|
| 2026-11-28 | body 2.7, lens 1.1 | Body firmware 2.7 and lens firmware 1.1, read from Setup > Version Disp. The lens is the Lumix G Vario 14-42 mm f/3.5-5.6. `[B]` |
| 2026-11-28 | body 2.7 | Setup > Activate > Activation List is greyed out, so no Upgrade Software Key appears to be installed. The manual does not say what greyed out means. `[B]` |
| 2026-11-27 | n/a | The G9 works well with the DJI Mic Mini. The Mic Pro is not used with the G9 because the creator has no receiver. `[B]` |
| 2026-11-28 | n/a | The creator checked the updatemystuff.com G9 tracker against Panasonic's notes and asked that it be treated as checked. `[S]` |
| pending | pending | Reset defaults. Creator to run the reset and record them. |
