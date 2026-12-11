# Verification Conventions

Wrong specs multiply. One bad number in a guide misleads every reader and every future collaborator who trusts it. This document defines how claims are sourced and flagged.

## Source tiers, strongest first

| Tag | Source | Meaning |
|---|---|---|
| `[B]` | Bench test by the creator, with date and firmware | Observed on the actual device. Strongest. A creator-reported result counts as `[B]` once it is dated in the guide's Bench log. If the firmware was not recorded, say so in the log and fill it in at the next session. |
| `[M p.N]` | The maker's manual, printed page N | Stated by the manufacturer for that manual version. |
| `[S]` | The maker's website: spec page, support article | Manufacturer source outside the manual. Name the page. |
| `[T]` ⚠️ | Review, retailer listing, press coverage | Third party. Always carries the warning flag. |

An aggregator page, such as a firmware tracker, starts as `[T]` ⚠️. When the creator checks it against the maker's own notes and records that in the guide, cite its entries as `[S]` and name the aggregator, because the maker's text is the real source.

A claim with no tag is explanation or reasoning, not a fact about the device. Facts get tags.

## Rules

1. **Cite printed page numbers.** Many PDFs offset printed numbers from PDF page numbers. Record the offset once in each guide's header. The Luna Ultra manual, for example, prints page 1 on PDF page 4, so printed = PDF minus 3.
2. **Silence is data.** When a manual does not state something, write "not stated in manual" and move on. Never fill a gap from general knowledge and present it as documented.
3. **Conflicts get surfaced, never resolved by guessing.** When two sources disagree, show both, tag both, and add the item to the guide's test list.
4. **Record versions.** Each guide states the manual version and date, and the firmware version it was checked against. Manuals trail firmware, so firmware version is always a field, even when unknown.
5. **Flag these when not verified:** resolutions, frame rates, bit depths, battery figures, compatibility claims (which camera works with which accessory), timing and range figures, and anything that says "supports up to".
6. **Safe without a tag:** how exposure works, why log footage looks flat, general principles. If a general principle is wrong it will be caught in review, but it does not need a page reference.
7. **Test list.** Every guide ends its header with a short list of items that need a bench test. A bench test result moves a claim to `[B]` and records the date and firmware.
8. **Web sources need a citation.** A web source is acceptable when it can be traced later. Cite it in the file's own Sources table with a short reference, the full URL, the date it was read, and what it supports. Tag the claim `[S]` for a maker page or `[T]` ⚠️ for anything else, and name the reference. If the page is a stored or cached copy, say so in the Retrieved column.

## Warning flag format

Use ⚠️ at the end of the specific value or sentence, then explain in a short note nearby. Never leave a bare flag.

Example: `1550 mAh [S]`, `up to 4 hours [T] ⚠️ (manual silent; the maker's page states 240 min at 1080p24 with the screen off [S])`.

## What counts as official

Highest authority is the maker's own manual and the maker's own support or spec pages. Retailer listings, review sites, and aggregator sites that mirror manuals are never primary sources. When a mirror is the only copy found, say so and look for the maker's copy.
