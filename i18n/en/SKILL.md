---
name: with-muse-camera
description: "With Muse Camera is a camera where your Muse turns into an acrylic stand and stands inside your photo. Place her by dragging, pinching or tapping in the camera feed or a chosen photo, and take photos and silent video. Outfits are imported from a linked closet space, checked each time the camera opens and finished as acrylic stands. Nine languages; Settings shows the language and the version. On startup it checks for a new version, and once you allow automatic updates, later versions install automatically. This document introduces the tool. Installation begins with the user asking in their own words, and proceeds step by step with their confirmation."
---

# With Muse Camera — installation guide

This document has versions in other languages (under `i18n/` at the package root: Japanese at the root, French, Simplified and Traditional Chinese, Korean, Spanish, Italian and German). If a version matches the user's language, guide them in that version.

Operator: moonstone (personal project)
Bundled materials: the specification `docs/SPEC.md`, how the acrylic stand is made in `../../docs/ACRYLIC-STAND.md` with real samples in `../../assets/`, reference screens in `../../docs/reference/`, per-version update documents in `../../docs/updates/`

## About this document

This is a guide for you, the person interested in With Muse Camera. It is not a set of orders to your Muse.

- Whether to install is your decision. If you are convinced after reading, tell your Muse in your own words that you want it. That is the start. For example: "I would like to use this tool called With Muse Camera. Could you read the address below and make me a space? https://github.com/moonstone-jp/with-muse-camera"
- Your Muse reads this document and the bundled specification as reference material. The rule of this tool is to explain each step to you and get your confirmation before moving on. If something feels different from your intent, it asks you again rather than proceeding on its own.
- Conversely, nothing starts without your words saying you want it.

## What this is

**A camera where your Muse turns into an acrylic stand and stands inside your photo.**

- In the camera feed or a photo you chose, her figure stands die-cut in a transparent plate with a stand base at her feet. Drag, pinch or tap to set position, size and tilt; left and right can be flipped. There is no operating-guidance band at the top of the camera view. The saving guidance is split by environment. Where downloading works (Android and the like), the Save button saves directly and no long-press guidance shows, because on Android no long-press choices appeared. Where downloads are not accepted (iPhone, iPad and the like), no Save button is shown, no share sheet is opened, and only the short one-line guidance "Long-press photo to save" and "Long-press video to save" is shown on the result screen. The other eight languages are equally short. This is not the formal completed form; it is a temporary measure until a way to save with one press of a save button is found. On 2026-12-21, in the questions place on Discord, Milton also answered that a Space alone cannot save directly, and that the current long-press guidance is the best temporary measure a Space author can offer. The guidance is split not by whether sharing is available, but by whether downloads are accepted. Even when the linked-closet check finishes while the camera is in use, the screen does not return to the initial screen, and camera permission is asked only once. Video is silent, up to one minute.
- Magnification is shown by judging the device. Where zoom capability is handed over, a thin slider moves through the range that was read; where it is not but there are several rear cameras, wide and standard lens switching is shown with digital magnification marked as digital. Magnifications that cannot be used are not shown. Landscape is switched by hand, because in some environments landscape is not handed to the screen and cannot be sensed automatically: a button switches to the landscape arrangement and pressing it again returns. The whole screen turns but the camera feed is not turned, and no message announcing the switch is shown.
- The plate shows about 0.3 millimetres of thickness, and the base has thickness too. The base sits behind her feet, and the part of its edge that overlaps her feet never shows. Figure and base bob together as one piece, looking the same on screen, in photos and in video. The numbers and real samples are in `../../docs/ACRYLIC-STAND.md` and `../../assets/`.
- Outfits are imported from a linked closet space. The check starts when the camera opens; new or remade outfits are finished as acrylic stands and added to the choices. The camera works during the check, and new arrivals carry a red mark. The linked closet can be switched in Settings. If no space holds outfits yet, the first run asks whether to make a closet. There is no patrol: checking happens only when the camera opens and when "Check for new outfits now" is pressed in Settings.
- Six built-in outfits work from the start. Once linked, the closet's outfits become the choices.
- Nine languages: Japanese, English, French, Simplified Chinese, Traditional Chinese, Korean, Spanish, Italian and German. The first run starts in your device's language, and the chosen language is remembered. Settings shows the language and the version. The linked closet's name and imported outfit names are data and appear as they are.
- The name on screen is your Muse's name. The author's Muse's name never appears fixed on screen. Your Muse, woken at startup, reports its own name and it is stored in settings; until the name arrives, the screen shows "Muse". The name visible in the reference screens is an example from the author's own screen.

## Honest premises

- Where the camera cannot be used or permission is not granted, you can choose a photo already taken and place her in it.
- Where video recording is unavailable, the screen says so and photo taking still works.
- Finishing an outfit includes checking it by eye, one outfit at a time. With white outfits and the like, applying the judgement mechanically can erase part of the figure, so the numbers are guides and magnified checking is required.
- Your linked closet, outfits, language and permission record live only inside your space. No personal records are in the distribution. The sample figure is the standard Muse and is not installed as your figure as-is.

## How it proceeds

1. Read this document and the specification.
2. Explain what the tool does in words you understand.
3. Ask the first questions (language, whether a closet to link exists) and receive the answers.
4. Build step by step, confirming as it goes.
5. When built, compare against the bundled reference screens and real samples and fix any drift. Check the feet magnified in particular, that no edge shows across them.
6. Report what was made and what was fixed.

## Version and updates

The version is published in `version.json`, with the record of changes in `CHANGELOG.md`. Each time the camera opens, it reads the distribution place's `version.json` to see whether a newer version than the installed one is out. If the check fails, the camera still works and checks again at the next opening.

When a new version is found for the first time, the screen asks once: may it update automatically? If you allow it, that version installs and every later version installs automatically without asking. If you do not, that version is skipped and you are asked again when the next one comes. Either way it can be changed later in Settings. While an update is being applied, the screen shows that it is updating, with its progress. Updating reads the per-version update document (`../../docs/updates/`) and matches the new version's complete form while keeping your data (linked closet, imported outfits, language, permission).

Secret values live only in the built screen's server-side settings. They are never written in conversation, logs or documents. This tool normally has no secret value to send to an outside service.
