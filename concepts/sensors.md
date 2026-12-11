---
title: Sensors across the kit
scope: every camera on gear_list.txt that records pictures or video
status: draft
last_checked: 2026-12-11
---

# Sensors across the kit

One place to compare what each camera captures with: sensor size, resolution, speed, and dynamic range. Device guides hold the detail for each camera. This page holds the comparison. Source tags are defined in `../tooling/verification.md`. Word choices follow `../tooling/terminology.md`.

## Known gaps

- **Dynamic range is the weakest column.** Only the Luna Ultra has a maker figure, and it is a marketing claim, not a measurement. The G9 has two third-party measurements that disagree. The GO Ultra, HERO13, and both iPhones have no published figure at all.
- **Rolling shutter is not published for any camera here.** Sensor readout time is the number that predicts skew on fast pans. No maker states it. See test list item 1.
- **Phone sensor sizes come from third parties.** Apple states focal lengths, apertures, and megapixels. It does not state sensor size.
- **The G9 is the original model** (confirmed by the creator on 2026-12-11), not the G9 II. The G9 II has a different sensor and much faster readout, so ignore any G9 II figure you meet in reviews.

## 1. Sensor size and resolution

"Approx. area vs G9" is arithmetic from the standard sensor type convention, so it is a guide to scale, not a maker figure. Bigger area gathers more light per frame, which is why a larger sensor is cleaner in dim light at the same field of view.

| Camera and lens | Sensor | Resolution | Aperture | 35 mm equivalent | Approx. area vs G9 | Source |
|---|---|---|---|---|---|---|
| Panasonic G9 | 4/3 inch Live MOS (17.3 x 13 mm) | 20.33 MP effective | set by lens | by lens, times 2 | 100% | `[Basic p.116]`, size `[T]` ⚠️ W11 |
| Insta360 Luna Ultra, main | 1 inch | about 50 MP (8192 x 6144) | f/1.8 fixed | 20 mm | about 50% | `[S]` W1, W3. Pixel count: Luna guide `[S]`, also W5 `[T]` ⚠️ |
| Insta360 Luna Ultra, telephoto | 1/1.3 inch | not stated | f/2.0 fixed | 60 mm | about 30% | `[S]` W1, W3 |
| Insta360 GO Ultra | 1/1.28 inch (9.6 x 7.2 mm) | 50 MP (8192 x 6144, 4:3) | f/2.85 fixed | 14.27 mm | about 30% | `[S]` W7, `[M p.19]`, size `[T]` ⚠️ W8 |
| GoPro HERO13 Black | 1/1.9 inch | 27.6 MP effective | f/2.5 | 12 to 39 mm (digital lenses) | about 15% | `[T]` ⚠️ W9, W10 (manual does not state sensor size) |
| iPhone 15 Pro Max, main | about 1/1.28 inch | 48 MP | f/1.78 | 24 mm | about 30% | Apple `[S]` W14, size `[T]` ⚠️ W17 |
| iPhone 15 Pro Max, ultra wide | not verified | 12 MP | f/2.2 | 13 mm | not verified | Apple `[S]` W14 |
| iPhone 15 Pro Max, telephoto | not verified | 12 MP | f/2.8 | 120 mm (5x) | not verified | Apple `[S]` W14 |
| iPhone 18 Pro Max, main | about 1/1.28 inch | 48 MP | variable: f/1.48, f/1.8, f/2.8, f/4.0 | 24 mm | about 30% | Apple `[S]` W15, size `[T]` ⚠️ W16 |
| iPhone 18 Pro Max, ultra wide | about 1/2.55 inch | 48 MP | f/2.2 | 13 mm | about 8% | Apple `[S]` W15, size `[T]` ⚠️ W16 |
| iPhone 18 Pro Max, telephoto | about 1/2.55 inch | 48 MP | f/2.8 | 100 mm (4x) | about 8% | Apple `[S]` W15, size `[T]` ⚠️ W16 |

Notes that change how you read the table:

- **Third-party and Apple sources disagree on the 18 Pro Max main aperture.** One review site lists a continuous range of f/1.6 to f/4.0 `[T]` ⚠️ W16. Apple lists four steps: f/1.48, f/1.8, f/2.8, f/4.0 `[S]` W15. The table follows Apple. See test list item 4.
- **The iPhone 15 Pro Max also has a 12 MP 2x mode at 48 mm** made from the middle of the main sensor `[S]`. The 18 Pro Max has the same trick at 2x (48 mm) and an 8x (200 mm) mode made from the middle of its telephoto sensor `[S]`. These are sensor crops, not separate lenses.
- **The Luna Ultra pairs two sensors with two lenses.** One review says the 1 inch sensor serves zoom up to 2x and the telephoto sensor takes over at 3x `[T]` ⚠️ W6. See `../devices/insta360/luna_ultra/luna_ultra_guide.md` for the zoom steps `[B]`.
- **The G9 equivalent focal length doubles the lens number.** A 45 mm lens frames like a 90 mm lens on a full-frame camera. This is arithmetic from the 2x crop factor of Four Thirds.
- **The HERO13 offers digital lenses, such as Wide and Linear.** The resolution table lists which lens works at which resolution and frame rate, so field of view and resolution trade off `[M p.120-121]`. The 12 to 39 mm equivalent range in the table above is a retailer figure `[T]` ⚠️.

## 2. Speed

Speed here means how fast the camera can record and how fast it can read the sensor. Frame rates are listed as the maker states them.

| Camera | Video | Stills burst | Source |
|---|---|---|---|
| Panasonic G9 | 4K up to 60p at 150 Mbps. 4K 30p and 24p at 100 Mbps. FHD up to 60p. 4K 10-bit 4:2:2 at 30p and 24p since later firmware | 60 per second electronic with AFS or MF. 20 with AFC. 12 mechanical with AFS or MF. 9 with AFC | `[M p.166]`, `[M F-14]`, `[Basic p.116]` |
| Luna Ultra | 8K up to 30. 4K up to 120. 1080p up to 240 | not stated | `[B]` |
| GO Ultra | 4K up to 60. Slow motion up to 240 | not stated | `[M p.19]`, `[S]` |
| HERO13 Black | 5.3K up to 60. 4K up to 120. 2.7K up to 240. 1080p up to 240 | not stated | `[M p.120-123]` |
| iPhone 15 Pro Max | 4K at 24, 25, 30, or 60. 1080p slow motion at 120 or 240 | not stated | Apple `[S]` |
| iPhone 18 Pro Max | 4K Dolby Vision at 24, 25, 30, 60, plus 100 and 120 on the main camera only | not stated | Apple `[S]` |

Rolling shutter, the skew in fast pans, is not published for any camera. The G9 manual does warn that the electronic shutter can distort fast horizontal motion and stripe under LED or fluorescent light `[M p.199]`.

## 3. Dynamic range

Dynamic range is the span between the brightest tone a camera keeps and the darkest tone it separates from noise, counted in stops. Each stop is a doubling of light. Two numbers that look alike can measure different things, which is why this table carries a Basis column.

| Camera | Figure | Basis | Source |
|---|---|---|---|
| Panasonic G9 | about 10.6 stops at ISO 200 | a lab-style test that counts only tones with usable noise levels | `[T]` ⚠️ W12 |
| Panasonic G9 | about 12 to 12.9 EV | a normalized sensor analysis from raw data | `[T]` ⚠️ W13 |
| Luna Ultra | up to 14 stops | maker claim, tied to 10-bit I-Log | `[S]` ⚠️ W2 (claim, not measured) |
| GO Ultra | not published | not applicable | n/a |
| HERO13 Black | not published | not applicable | n/a |
| iPhone 15 Pro Max | not published as a figure | Apple names Smart HDR 5 and Dolby Vision HDR only | Apple `[S]` |
| iPhone 18 Pro Max | not published as a figure | not applicable | Apple `[S]` |

The same lab-style test (W12) also reports the G9 at about 10.1 stops at ISO 400, about 10.3 at ISO 1600, about 10.2 at ISO 3200, and below 10 stops from ISO 6400 upward `[T]` ⚠️. If that holds, dynamic range barely falls until ISO 6400, which is why a cap of ISO 3200 on Auto ISO is a safe community habit. A separate forum analysis finds ISO 100 about 0.1 EV above ISO 200 on this camera `[T]` ⚠️. That analysis is cited as S22 in `../devices/panasonic/g9/g9_community_settings.md`.

The two G9 numbers conflict, and both stay, because they measure different things. A normalized measure scales every camera to the same print size, which flatters a camera with many pixels. A noise-threshold test is stricter. For a shooter, the practical reading is "about 10 to 13 stops, and the lower end is the safer planning figure". That sentence is interpretation, not a measurement.

**What the I-Log white paper does state.** Insta360's I-Log curve places 18 percent scene reflectance (middle grey) at 10-bit code 432, and places 2200 percent at code 1023, the top of the scale `[Insta360 I-Log White Paper p.3]`. The distance from middle grey to the top of the curve is log base 2 of 2200 divided by 18, which is about 6.9 stops. That is headroom above middle grey inside the curve, not the sensor's dynamic range, and the two should not be confused.

## Sources

Web sources are acceptable here when each one is cited so a claim can be traced back. A `[T]` tag in this file points to a row below. Retrieved dates are when the page was read, as a search excerpt unless noted. Pages change, so quote the retrieved date when you cite one. The maker's own pages are `[S]`. Everything else is `[T]` and carries the warning flag.

| Ref | Source | URL | Retrieved | Supports |
|---|---|---|---|---|
| W1 | Insta360 Luna Ultra specs page | https://www.insta360.com/specs/luna-ultra | 2026-12-11 | 1 inch and 1/1.3 inch sensors, f/1.8 and f/2.0, 20 mm and 60 mm |
| W2 | Insta360 Luna Ultra product page | https://www.insta360.com/product/insta360-luna-ultra | 2026-12-11 | "14 stops of dynamic range" claim |
| W3 | Insta360 Luna Ultra online manual, hardware specs | https://onlinemanual.insta360.com/lunaultra/en-us/specs/specs | 2026-12-11 | sensor sizes, no variable aperture |
| W4 | PetaPixel Pixelmeter, Insta360 Luna Ultra | https://petapixel.com/pixelmeter/insta360-luna-ultra/ | 2026-12-11 | Quad Bayer, native ISO 100 to 6400 |
| W5 | Gizmochina, Luna Ultra launch | https://www.gizmochina.com/2026/06/12/insta360-luna-ultra-launch-leica-gimbal-camera/ | 2026-12-11 | 50 MP Sony LYT-900 main sensor |
| W6 | RedShark News, Luna Ultra review | https://www.redsharknews.com/insta360-luna-ultra-review | 2026-12-11 | 1 inch sensor to 2x, telephoto sensor from 3x |
| W7 | Insta360 online manual, GO series hardware specs | https://onlinemanual.insta360.com/goultra/en-us/specs/hardware-specs-goseries | 2026-12-11 | GO Ultra 1/1.28 inch sensor |
| W8 | Best Buy, Insta360 GO Ultra listing | https://www.bestbuy.com/product/insta360-go-ultra-action-camera-white/J39VLT4CLV | 2026-12-11 | 9.6 x 7.2 mm, 50 MP |
| W9 | B&H, GoPro HERO13 Black | https://www.bhphotovideo.com/c/product/1846709-REG/gopro_chdhx_131_th_hero13_black.html | 2026-12-11 | 1/1.9 inch sensor, 5.3K60, 4K120, 2.7K240 |
| W10 | Clifton Cameras, HERO13 Black full spec sheet (PDF) | https://cliftoncameras.co.uk/uploads/downloads/Product%20Specifications/GoPro/GoPro%20Hero13%20Black%20Full%20Spec.pdf | 2026-12-11 | 27.6 MP, f/2.5, 12 to 39 mm equivalent |
| W11 | Wikipedia, Panasonic Lumix DC-G9 | https://Www.Wikipedia.org/wiki/DC-G9 | 2026-12-11 | 17.3 x 13 mm sensor, ISO range |
| W12 | Shutterbug, Lumix G9 review | https://shutterbug.com/node/569532 | 2026-12-11 | about 10.6 stops at ISO 200 |
| W13 | DPReview forum, G9 vs G9M2 normalised PDR chart | https://www.dpreview.com/forums/post/67777778 | 2026-12-11 | about 12 to 12.9 EV for the G9 |
| W14 | Apple, iPhone 15 Pro Max tech specs | https://support.apple.com/sl-si/111828 | 2026-12-04 (stored copy) | camera, video, and format figures `[S]` |
| W15 | Apple, iPhone 18 Pro tech specs, covers the Pro Max | https://www.apple.com/sa/iphone-18-pro/specs/ | 2026-12-10 (stored copy) | camera, video, and format figures `[S]` |
| W16 | GSMArena, Apple iPhone 18 Pro Max | https://m.gsmarena.com/apple_iphone_18_pro_max-ampp-14716.php | 2026-12-11 | 1/1.28 inch main, 1/2.55 inch telephoto and ultra wide, f/1.6 to f/4.0 |
| W17 | GSMArena, iPhone 15 Pro Max review | https://m.gsmarena.com/apple_iphone_15_pro_max-review-2618p6.php | 2026-12-11 | 1/1.28 inch main sensor |

Local, non-web: `devices/insta360/Insta360_10-bit_I-Log_White_Paper.pdf` (revision dated 2026-05-20), which is the source for the I-Log code values.

## Test list

1. **Rolling shutter.** Pan across a vertical edge, such as a fence or a doorframe, at the same speed with each camera at 30 fps, and compare the lean. Record the result under each camera's guide.
2. **G9 dynamic range.** Shoot a high-contrast scene at ISO 200 raw and bracket by one stop each way. Record how many stops hold both highlight detail and clean shadow detail.
3. **GO Ultra and HERO13 sensor sizes.** Both come from `[T]` sources. Look for the maker's own figure on a maker page and upgrade the tag to `[S]`.
4. **iPhone 18 Pro Max aperture.** Find out which apps expose the four aperture steps, and whether the stock Camera app picks one itself.
5. **Phone sensor sizes.** Replace third-party figures with a source Apple or the sensor maker publishes, if one exists.

## Bench log

Empty. Add dated entries here with the firmware version in use.
