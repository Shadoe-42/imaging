---
title: Panasonic Lumix DC-G9, community-recommended settings
maker: Panasonic
device_type: mirrorless camera
companion_to: g9_guide.md
firmware_documented: the creator reads body firmware 2.7 (2026-11-28). Community sources date from firmware 1.x to 2.x
status: draft
last_checked: 2026-12-11
---

# Panasonic Lumix DC-G9, community-recommended settings

A glance table of what experienced G9 shooters recommend, then a ready-made family default that can be saved to a custom slot, so the kids can pick up the camera and get a good result without touching a menu. Source tags are defined in `../../../tooling/verification.md`. Web citations follow its rule 8: every reference is in the Sources table at the end, by number, with the URL and the date it was read. Manual page numbers `[M p.N]` refer to the advanced manual in `g9_guide.md`.

## Known gaps

- **There is no single community consensus.** This table records where sources agree, where they split, and where only one source speaks. The Agreement column says which.
- **Most sources are blogs and forums.** A few are Panasonic's own articles, tagged `[S]`. Page ages at retrieval are in the Sources table, and several posts predate firmware 2.x.
- **Three sources are about the G9 II**, a different camera, and are marked in the Sources table. They are used only where the setting is not sensor-specific, and each use is flagged.
- **The AF Guidebook is an older edition.** The filename (1809) suggests September 2018, and the low-light page speaks about the GH5S. Section 3 records its scene recipes as published. Check each against the current manual and the camera menu before relying on it.
- **Nothing here is field-tested on your camera.** See the test list.

## 1. At a glance: what the community recommends

Agreement key: **Agree** means two or more independent sources say the same. **Split** means sources disagree. **One source** means a single voice, so treat it as a suggestion.

### Stills

| Setting | Community pick | Agreement | Where it lives | Sources |
|---|---|---|---|---|
| File quality | Raw plus Fine JPEG for everyday use. Raw alone is the editing choice | One source for the pairing | Rec > Quality `[M p.187]` | S3 (G9 II) |
| Picture size | Largest (L, 5184 x 3888). A normal raw is about 23 MB and a JPEG about 10 MB | Agree | Rec > Picture Size `[M p.186]` | S1, S16 |
| Aspect ratio | The sensor is 4:3. 3:2 is a crop for the JPEG. Raw is always recorded 4:3, and the playback screen shows grey bands for the chosen ratio | Fact, not opinion | Rec > Aspect Ratio `[M p.185]`, `[M p.187]` | manual, S21 |
| Mode | Aperture priority with Auto ISO for everyday work. Manual or aperture priority at a fixed ISO for landscape | Agree | Mode dial | S2, S3 (G9 II), S5 |
| Aperture, everyday | Wide, around f/4 as a start. One source leaves the aperture very wide for everyday shooting | Agree | Front dial | S2, S3 (G9 II) |
| Aperture, landscape | f/8 to f/11. Narrower than f/11 softens from diffraction | Agree | Front dial | S5 |
| ISO, everyday | Auto, upper limit 3200 | Agree | Rec > ISO Sensitivity (photo) `[M p.194]` | S2, S3 (G9 II) |
| ISO, landscape | 200 at f/8, check the histogram for clipped sky | One source | Rec > ISO Sensitivity (photo) `[M p.194]` | S5 |
| Minimum shutter, everyday | 1/200 to 1/250 | Agree, with two close values | Rec > Min. Shtr Speed `[M p.194]` | S2, S3 (G9 II) |
| ISO 100 | Usable. Measurements say it behaves as a real low-gain setting, not only a digital stretch | Split on interpretation | Custom > Extended ISO `[M p.206]` | S22, S23 |
| Photo Style | Standard or Natural. It changes only the JPEG, not the raw | Agree | Rec > Photo Style `[M p.188]` | S3 (G9 II), S15 |
| i.Dynamic and tone controls | Off for raw shooters. On for JPEG shooters. One comment says i.Dynamic reaches the raw | Split | Rec > i.Dynamic `[M p.193]` | S13, S14 |
| Focus lever | Set the AFS/AFF position to AFF in the menu, because the factory setting is AFS | One source | Rec > AFS/AFF `[M p.89]` | S6 |
| Focus, moving | AFC for people in motion. AFS for calm subjects | Agree | Focus lever `[M p.87]` | S3 (G9 II), S6 |
| AF Custom Setting | Panasonic publishes a recipe per scene. Set 1 is for children in motion and Set 4 is for car and bike racing. See section 3 | Maker source `[S]` | Rec > AF Custom Setting `[M p.90]` | S25 |
| Burst | Continuous I low (about 3 fps) and Continuous II high (12 fps) as two easy options | One source | Burst Shot 1 and 2 Setting `[M p.115]` | S2 |
| Stabilizer | On | Agree | Rec > Stabilizer `[M p.145]` | S3 (G9 II) |
| White balance | Auto to start | One source | White balance control | S3 (G9 II) |
| High Resolution Mode | Tripod only, still subjects only. Eight exposures merge into one 80 MP file (10368 x 7776) | Agree | Rec > High Resolution Mode `[M p.196]` | S16, S17, S18, S20, S21 |
| Custom slots | Build C1, C2, and C3 as saved starting points | Agree | Setup > Cust.Set Mem. `[M p.85]` | S2, S6, S8 |

### Video

| Setting | Community pick | Agreement | Sources |
|---|---|---|---|
| Resolution | Record 4K whenever the editor can keep up. It lets you pan, zoom, and crop smoothly in post | One strong voice | S10 |
| Bit depth | 4K 30p, 25p, and 24p in 4:2:2 10-bit MOV, available since firmware 2.0 | Maker fact `[S]` | S11 |
| Profile | Cinelike D for high-contrast scenes and Cinelike V for flat light. Natural is a popular straight-out-of-camera choice | Split | S7, S8, S9, S10 |
| HLG | Mixed. One forum says it makes no sense for standard video. Another found it gave good dynamic range but left it for Cinelike D to cut grading | Split | S7, S8 |
| Natural tweaks | Two versions: contrast minus 2, sharpness minus 5, noise reduction minus 5, saturation minus 2. Or sharpness minus 1 with the rest at 0 | Split | S9 |
| Standard tweaks | Contrast minus 2 and saturation minus 2, leaving noise reduction and sharpness at default. Shadow plus 2 and highlight minus 2 for more dynamic range | One source | S8 |
| Exposure | Lean to the bright side, because shadows lift poorly | One source | S10 |
| Separate video setup | Save video settings in a custom slot, because photo and video picture profiles otherwise change each other | One source | S8 |
| Cinelike D warning | Cinelike D can give odd skin tones, and a flatter profile raises noise in low light | One source each | S8, S9 |
| V-Log | A paid upgrade on the G9 (about 100 US dollars). Not installed on your unit | Fact | S12, `g9_guide.md` |

## 2. Family defaults: C1 (general) and C2 (moving subjects)

Built from the community picks above, plus choices made for a child holding the camera. Rows marked **ours** are judgement calls, not community advice. Save the finished set to a custom slot with Setup > Cust.Set Mem. `[M p.85]`. The mode dial then recalls it, and the saved values return after you change them temporarily `[M p.86]`.

| Setting | Value | Why | Basis |
|---|---|---|---|
| Mode dial | C1 | One turn of the dial returns every setting below | `[M p.86]` |
| Recording mode | Aperture priority (A) | The most recommended starting mode. The child chooses depth with one dial | S2, S3 (G9 II) |
| Aperture, saved value | f/5.6 | Reachable at every zoom position on the 14-42 mm (f/3.5-5.6 per the gear list). Deep enough to forgive a missed focus point on a small sensor | **ours** |
| ISO | AUTO, lower limit 200, upper limit 3200 | Base ISO in good light, and a ceiling that keeps noise tidy | S2, S3 (G9 II), `[M p.194]` |
| Minimum shutter | 1/250 | Covers small hands and the 45-150 mm at long focal lengths. The camera may still go slower if exposure needs it `[M p.194]` | S2, S3 (G9 II) |
| Quality | Raw plus Fine JPEG | The child gets a picture that opens anywhere, and you keep the raw to edit | S3 (G9 II), `[M p.187]` |
| Picture size | L | Largest, per the community | S1 |
| Aspect ratio | 3:2 | Your standing choice. Raw stays 4:3 whatever you pick `[M p.187]`, so the raw keeps spare margin | creator setting |
| Photo Style | Standard | Neutral JPEG, and it does not touch the raw | S3 (G9 II), S15 |
| i.Dynamic, i.Resolution | Off | Raw-shooter advice. This row is the contested one | S13, **ours** |
| Focus | Lever on AFS/AFF, menu set to AFF, and face, eye, and animal detection on | Follows a moving child or dog without a menu visit | S6, `[Basic p.116]`, `[M F-10]` |
| Drive | Single shot | Fewer duplicates for the card, and it teaches timing. A burst stays one dial turn away | **ours** |
| Stabilizer | On | The community default | S3 (G9 II), `[M p.145]` |
| Shutter type | Mechanical shutter. Silent Mode off | Electronic shutter can stripe under LED light and skew fast motion `[M p.199]`, and Silent Mode forces it `[M p.198]` | **ours**, manual |
| White balance | Auto | Simple. Raw lets you fix it later | S3 (G9 II) |
| Metering | Multi | Reads the whole scene `[Basic p.117]` | guide |

**Lens note.** The 45-150 mm is believed to be f/4 to f/5.6, which also allows f/5.6 at every zoom position. That figure is not on the gear list and is unverified.

### C2: moving subjects

Panasonic's own recipe for children running in a park, in the second custom slot. It differs from C1 where the kids move faster than a single shot can keep up with. Rows not listed here match C1. Rows marked **ours** are judgement calls.

| Setting | Value | Why | Basis |
|---|---|---|---|
| Mode dial | C2 | One turn of the dial from C1 | `[M p.86]` |
| Same as C1 | Aperture priority at f/5.6, Auto ISO 200 to 3200, Raw plus Fine JPEG, size L, 3:2, Standard Photo Style, i.Dynamic and i.Resolution off, stabilizer on, mechanical shutter with Silent Mode off, Auto white balance, multi metering | Keeps the two slots easy to swap | see C1 |
| Minimum shutter | 1/500 | Running children need a faster shutter than the 1/250 in C1 | **ours** `[M p.194]` |
| Focus | Lever on AFC | Panasonic picks continuous focus for children in motion | S25 PDF p.13, `[M p.87]` |
| AF mode | Face/Eye Detection, with animal detection on | Panasonic's Scene 1 setting | S25 PDF p.13, `[M p.351]`, `[M p.343]` |
| AF Custom Setting | Set 1. Sensitivity 0, area switching sensitivity 0, moving object prediction +1. The guidebook calls this the camera's default, so check that nobody changed it | Panasonic's Scene 1 values | S25 PDF p.5 and p.13, `[M p.90]` |
| Drive | High speed burst | Panasonic's Scene 1 setting. A burst fills the card faster, so expect more culling | S25 PDF p.13, `[M p.115]` |

C1 uses the AFS/AFF lever on AFF with single shot, a community pick for general use. C2 uses Panasonic's recipe for moving kids. The two disagree on focus mode, and that is deliberate: each fits its own job.

## 3. Panasonic's AF recipes by scene

From the maker's AF Guidebook for the GH5, GH5S, and G9 `[S]`, source S25. Read from the scene pages on 2026-12-11. "Moving object prediction" is the guidebook's name for the setting that predicts where a moving subject goes next. Sets 1 to 4 are the AF Custom Setting presets `[M p.90]`. Scenes 5 to 7 name no custom set, so the three sensitivity values are entered by hand. Each value is set on a slider from minus 2 (Locked On) to plus 2 (Responsive), and the DISP button resets the set `[S25 PDF p.9]`. Sets 1 to 3 were confirmed on their definition pages (PDF pages 5 to 7). Set 4's definition page (PDF p.8) was only partly read, so its values rest on the scene page.

| Scene | PDF page | Focus | AF area | Burst | Custom set | Sensitivity | Area switching | Moving object prediction |
|---|---|---|---|---|---|---|---|---|
| 1 Basic situations, children running in a park | 13 | AFC | Face/Eye Detection | High speed | Set 1 | 0 | 0 | +1 |
| 2 Airplane or train | 14 | AFC | 1 Area, small | High speed | Set 2 | +1 | -1 | 0 |
| 3 Group sports | 15 | AFC | 1 Area, small | High speed | Set 3 | -1 | +1 | +2 |
| 4 Car or bike race | 16 | AFC | 1 Area, small | High speed | Set 4 | 0 | +1 | +2 |
| 5 Wildlife | 17 | AFC | 1 Area, middle | High speed | none | +2 | +1 | +2 |
| 6 Portraits | 18 | AFS | Face/Eye Detection | Single | none | 0 | 0 | +1 |
| 7 Low light | 18 | AFS | 1 Area, middle | Single | none | 0 | 0 | +1 |

What the guidebook says about why, in short:
- **Set 1:** the basic setting with high versatility. The guidebook calls it the camera's default and recommends it for most moving-subject scenes. Typical subjects listed are children, ballet, horseback riding, and bicycles `[S25 PDF p.5]`.
- **Set 2:** a higher sensitivity holds a subject that moves in one direction. Widen the area or return sensitivity to 0 for handheld work.
- **Set 3:** a lower sensitivity stops the camera from refocusing when another player blocks the subject.
- **Set 4:** area switching at +1 follows a subject that changes speed and direction.
- **Wildlife:** sensitivity at +2 grabs a subject that suddenly enters the frame.

## 4. Where sources split, and what to do

| Question | The two views | What to do for now |
|---|---|---|
| i.Dynamic on raw | Off for raw shooters `[S13]`. Another comment says it reaches raw `[S14]` | Keep it off. Test list item 1 |
| Cinelike D or Natural | Flat and gradable `[S8]`, `[S10]`. Natural looks good straight out of camera `[S9]` | For ungraded clips use Natural. For graded clips use Cinelike D |
| HLG | Complicated for standard video `[S7]`. Good dynamic range `[S8]` | Skip it unless you grade for HDR |
| ISO 100 | A real low-gain setting `[S22]`, `[S23]`. Panasonic lists it as extended `[M p.206]` | Use it in good light and compare against 200 |

## 5. First-time setup: saving C1 and C2

Do this once, with an adult holding the camera. The kids then touch only the mode dial. The steps follow the manual `[M p.85]`, `[M p.86]`. The manual text shows some menu labels as icons, so the exact wording on the screen is a test item.

1. **Set up C1.** Put the camera in the C1 settings from section 2, starting with the mode dial on A. The manual says to choose the recording mode and the menu settings before saving `[M p.85]`. The menu locations are in the section 1 tables.
2. **Save it.** Go to MENU > Setup > Cust.Set Mem. and choose the custom set that will hold C1 `[M p.85]`. The manual says up to five sets can be registered, and shows C3 as a group of sub-slots such as C3-1, which you pick from the Custom Mode menu `[M p.85]`, `[M p.86]`. Which set maps to C1 and which to C2 is a test item.
3. **Set up and save C2.** Change the camera to the C2 settings from section 2, add the physical controls below, and register into a second custom set the same way.
4. **Check both.** Turn the mode dial to C1, then to C2, and read the screen for the values you expect.
5. **Change a slot later.** Set the camera the way you want it and register over the old set. Changes made while the dial sits on C1 or C2 do not stick, and the saved values return `[M p.86]`.

**Not saved by a custom set `[M p.85]`.** From the Custom menu: Menu Guide, Face Recog. data, and the Profile Setup setting. From the Setup menu: everything except Night Mode. From the Playback menu: Rotate Disp., Picture Sort, and Delete Confirmation. Anything you rely on in those places has to be set by hand.

**Physical controls.** The focus mode lever and the drive mode dial are hardware, not menu items `[M p.87]`, `[M p.114]`. The manual pages read do not say whether a custom set stores them. Until test list item 8 settles it, treat these as steps for a person: C1 wants the lever on AFS/AFF, and C2 wants the lever on AFC and the drive dial on burst.

**Kid card (draft, ours).** Three lines for the camera bag:
- Dial on C1 for anything.
- Dial on C2 when someone is running. Also flip the focus lever to AFC and turn the drive dial to burst.
- Look at the picture, then try again. Every setting is saved in the camera.

## Test list

1. **i.Dynamic and raw.** Shoot the same scene with i.Dynamic off and on, in raw only. Compare the files in the raw developer.
2. **ISO 100 against 200.** Shoot a high-contrast scene at both in raw and compare highlight and shadow detail.
3. **High Resolution Mode and raw.** The manual says Quality is unavailable while High Resolution Mode is set `[M p.187]`. One review says a regular raw can be saved alongside `[S18]`. Confirm which is true, and note the output file size.
4. **Cust.Set Mem. steps.** Walk through saving C1 and record the exact menu labels, because the manual shows icons in place of some labels.
5. **Kit lens aperture.** Confirm the 45-150 mm maximum aperture at both ends of the zoom.
6. **Check the AF Custom Setting values on the camera.** The guidebook's definition pages confirm Sets 1 to 3 and the minus 2 to plus 2 slider. Open the G9 menu, confirm Set 1 reads 0, 0, and +1, and record the exact menu labels, because the guidebook is a 2018 edition. Also confirm whether the sets act in AFS and AFF or only in AFC, which the guidebook does not say in the pages read.
7. **The family defaults.** Have each kid shoot a day with C1, and a day of moving subjects with C2, and record what went wrong. Check whether the 1/500 minimum shutter in C2 is too slow or too fast.
8. **What a custom set stores.** After saving C2, flip the focus lever to AFS/AFF and the drive dial to single, then turn the mode dial away and back to C2. Record whether either control comes back on its own. Also record which saved set maps to C1 and C2 and the exact menu labels on the screen.

## Sources

Reference numbers S4 and S19 are unused. Retrieved 2026-12-11 as search excerpts, not full pages, unless noted. "Age" is how old the page was at retrieval, as the search tool reported it. Sources marked G9 II are about the successor camera. The maker's own pages are `[S]`. Everything else is `[T]` ⚠️.

| Ref | Source | URL | Age | Used for |
|---|---|---|---|---|
| S1 | Wim Arys, Panasonic Lumix G9 settings, tips and tricks | https://www.wimarys.com/panasonic-lumix-g9-settings-tips-tricks/ | 117 days | largest picture size, native 4:3 |
| S2 | Ewen Bell, Custom Settings for Lumix G9 | https://ewenbell.com/blog/Custom_Settings_for_Lumix_G9 | about 3300 days, page also marked September 2024 | everyday setup, ISO cap, shutter, burst, custom slots |
| S3 | Lookcraft, Lumix G9 II best settings (G9 II) | https://lookcraft.de/en/blog/lumix-g9-ii-best-camera-settings.html | 70 days | raw plus Fine JPEG, f/4, ISO 3200 cap, 1/250 |
| S5 | TechnoWifi, G9 landscape photography | https://www.technowifi.com/photography/panasonic-lumix-g9-landscape/ | 117 days | f/8 to f/11, ISO 200, histogram |
| S6 | Wicked Dark Photography, Lumix G9 setup | https://wickeddarkphotography.com/2020/09/06/lumix-g9-setup-ch-ch-ch-ch-changes/ | about 1900 days | AFS/AFF lever behavior, custom slots |
| S7 | DPReview forum, Best HLG LUT for the G9 | https://www.dpreview.com/forums/thread/4444263 | about 2600 days | Cinelike D against HLG |
| S8 | DPReview forum, G9 video and photo style changing each other | https://www.dpreview.com/forums/thread/4526187 | about 2200 days | video profiles, custom slots, shadow and highlight |
| S9 | DPReview forum, picture profile and settings for video 4K | https://www.dpreview.com/forums/threads/picture-profile-and-settings-for-video-4k-gx9.4591911/ | about 1950 days | Natural profile tweaks |
| S10 | Mu-43 forum, G9 settings for a Galapagos trip | https://www.mu-43.com/threads/settings-for-panasonic-g9-on-galapagos-trip.103700/ | about 2800 days | record 4K, Cinelike D and V, bright exposure |
| S11 | Panasonic New Zealand, DC-G9 support page `[S]` | https://www.panasonic.com/nz/support/product-archives/product-archives-consumer/cameras-camcorders/lumix-g-mirrorless-dslm-cameras/dc-g9.html | not stated | firmware 2.0 10-bit 4:2:2 |
| S12 | DPReview, Lumix G9 II review (G9 II) | https://www.dpreview.com/reviews/panasonic-lumix-dc-g9-ii-review/ | 35 days | V-Log is a paid upgrade on the G9 |
| S13 | Talk Photography, Panasonic i.Dynamic | https://www.talkphotography.co.uk/threads/panasonic-i-dynamic-is-it-worth-it.766089/ | not stated | off for raw, on for JPEG |
| S14 | PhotoJoseph, i.Resolution, i.Dynamic, i.ISO | https://photojoseph.com/node/19881 | not stated | one comment says i.Dynamic reaches raw |
| S15 | Panasonic UK, Photo Styles (GH5 article) `[S]` | https://www.panasonic.com/uk/consumer/cameras-camcorders/lumix-g-compact-system-cameras-learn/article/using-photo-styles-for-beginners-and-advanced-users.html | not stated | styles change only the JPEG |
| S16 | Panasonic UK, High Resolution Mode with the G9 `[S]` | https://www.panasonic.com/uk/consumer/cameras-camcorders/lumix-expert-advice-learn/product-guides/high-resolution-mode-with-g9.html | not stated | raw 23 MB, 80 million pixels is not 80 MP of detail |
| S17 | Panasonic North America, G9 High Resolution Mode `[S]` | https://help.na.panasonic.com/?p=413332 | not stated | lower shutter speed may reduce horizontal stripes |
| S18 | Photography Life, Panasonic G9 review | https://photographylife.com/reviews/panasonic-g9/3 | not stated | static subjects only, regular raw saved alongside |
| S20 | Digital Trends, Panasonic Lumix G9 review | https://www.digitaltrends.com/digital-camera-reviews/panasonic-lumix-g9-review/ | not stated | eight exposures, half-pixel shift, tripod |
| S21 | Panasonic Middle East, DC-G9 `[S]` | https://www.panasonic.com/mea/en/consumer/cameras-camcorders/lumix-g-micro-four-thirds-system/cameras/dc-g9.html | not stated | image sizes by aspect ratio |
| S22 | DPReview forum, How reliable are Photons to Photo data, G9 against Canon 6D II | https://www.dpreview.com/forums/post/67798905 | not stated | ISO 100 dynamic range about 0.1 EV above ISO 200 |
| S23 | DPReview forum, G9 II dynamic range against the original G9 | https://www.dpreview.com/forums/thread/4771660 | not stated | analogue gain at ISO 100 about half that at ISO 200 |
| S24 | Panasonic Australia, LUMIX AF page `[S]` | https://www.panasonic.com/au/consumer/lumix-cameras-lenses/technologies/af.html | not stated | where the AF Guidebook PDF is listed, under the GH5, GH5S, and G9 heading |
| S25 | Panasonic, LUMIX AF Guidebook for GH5, GH5S, and G9, PDF `[S]` | https://www.panasonic.com/content/dam/common/Global/Learn-More/lumix-af-guidebook/LUMIX_AF_Guidebook_1809.pdf | filename suggests September 2018 | scene recipes in section 3. 39 pages, 24.4 MB. Opened by the creator and read from the scene pages (PDF pages 13 to 18) and the set definition pages (PDF pages 5 to 9) on 2026-12-11. Not downloaded to disk |

## Bench log

Empty. Add dated entries here with the firmware version in use.
