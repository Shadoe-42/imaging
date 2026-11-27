# Guide Framework

The specification for every device guide in this project. Adapted from the Music project's guide framework: same skeleton, with modules and patches translated into cameras and recipes.

## Header block

Every guide opens with a short header, then the sections below. Keep it light; add machine-readable fields only when a tool needs them.

```yaml
---
title: Maker + device name
maker: Maker name
device_type: gimbal camera | mirrorless camera | action camera | wireless mic | light | support
manual: file name, version, date
page_offset: printed page = PDF page minus N
firmware_documented: version, or "unknown"
status: draft | reviewed | field-tested
---
```

Under the header, list **Known gaps** (what the manual does not cover) and **Test list** (items waiting for a bench test). See `verification.md`. Word choice follows `terminology.md`.

## Canonical section order

1. **Lineage**
2. **Baseline State**
3. **Quick Start**
4. **Key Specifications**
5. **Essential Parameters**
6. **Why This Camera Earns Its Place**
7. **Recipes** (four)
8. **Common Mistakes**
9. **Advanced Learning Path**
10. **Pairs Well With**

Baseline State is new to this project and sits second on purpose. A reader who knows what silently shapes the image will make better use of everything after it.

## Section requirements

**Lineage.** Three or four prose paragraphs. Name specific people, years, and the instruments that came before. No vague sentences about "pioneering innovation". Facts not in the manual carry source tags.

**Baseline State.** The hidden-state inventory. A table of every setting, mode, button default, or physical attachment that silently changes what a file looks like, with: what it is, where it lives in the menus, what it does to the image, the documented default (or "not stated"), and the manual page. Follow the table with a **reset ritual**: the ordered checks to run before an important shoot. If the device has no documented factory reset, say so.

**Quick Start.** Two or three sentences of orientation, then numbered steps to a first usable result in under ten minutes.

**Key Specifications.** A `| Spec | Value | Source |` table. Every row carries a source tag. Where the manual has no spec table, say so and name where each figure came from.

**Essential Parameters.** Group by what the setting does to the image, not by menu order. One paragraph per group. Describe controls from the shooter's side: what changes in the picture or sound, not the label on the screen. Where a control departs from convention, say so before any recipe relies on it.

**Why This Camera Earns Its Place.** Exactly four prose paragraphs, no sub-headings. What this device does that the rest of the kit cannot, and where it loses to the rest of the kit. Honest trade-offs. Comparisons to other devices are interpretation and carry no tag unless they cite a spec.

**Recipes.** Four, in progression, the way Music progresses patches:
1. Basic, intentional, repeatable by a first-time user in ten minutes.
2. Introduces a key secondary feature.
3. Pushes toward an edge: low light, speed, extreme contrast.
4. A multi-device or multi-step setup using other gear in the kit.

Each recipe has: **Scene**, **Settings** (with source tags), **Why it works**, **What to expect**, **What can go wrong**. A recipe that depends on an untested claim says so at the top.

**Common Mistakes.** Three to six. Heading is a frustrated first-person quote ("Why did my camera just turn off?"). Body explains the mechanism, not just the fix.

**Advanced Learning Path.** A real progression, not "Phase 2". Each stage names the skill, a practice shot to try, and what success looks like.

**Pairs Well With.** Specific items from `gear_list.txt` first, then the maker's documented accessories. Note anything in the kit whose compatibility is unconfirmed.

## Language rules

- Plain, direct, no marketing language.
- No contractions in the guide text.
- Units: give both where the manual does. Temperatures in both scales.
- Do not tell the reader to "consult the manual" as a substitute for content. Cite the page instead.
- Safety statements from the manual are reproduced faithfully, in paraphrase, with the page. Never softened.
- Safety notes live inline, as one plain sentence at the point where the reader is about to act, with the page. No separate warning sections, no capital letters, no lecture. The aim is that a reader meets the rule exactly when it matters.
