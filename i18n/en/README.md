# With Muse Camera

Other languages live under `i18n/` in the package root; the Japanese original is the root `README.md`.

**A camera where your Muse turns into an acrylic stand and stands inside your photo.**

In the camera feed or a photo you chose, her figure stands die-cut in a transparent plate with a stand base at her feet. Drag, pinch or tap to place her, then take a photo or record a silent video. The plate has about 0.3 millimetres of visible thickness, the base sits behind her feet so its edge never shows across her boots, and the whole stand bobs gently as one piece.

Magnification is shown to suit the device: a thin magnification slider where zoom capability is handed over, and wide/standard lens switching with digital magnification where there are several rear cameras. Magnifications that cannot be used are not shown. Landscape is switched by hand with a button, because in some environments it cannot be sensed automatically. The whole screen turns; the camera feed does not.

Outfits come from a linked closet space. Each time the camera opens it checks for new outfits and brings any in, finished as acrylic stands, while the camera stays usable. If no space holds outfits yet, the first run asks whether to make a closet.

If you have never made a closet before, ask in the chat: “Make a new outfit and put it in the closet.” Each time you ask, new clothes keep being added, and they join the choices the next time you open the camera.

Nine languages: Japanese, English, French, Simplified Chinese, Traditional Chinese, Korean, Spanish, Italian and German. The first run starts in your device's language; Settings shows the language and the version, and the language can be changed there any time.

The name on screen is your Muse's name. The author's Muse's name never appears fixed on screen, and until the name arrives, the screen shows "Muse".

Your screen is made as a Muse space — your camera is added inside your usual Muse. No separate app is needed.

Operator: moonstone (personal project)

Licence: Apache License 2.0 (the bundled `LICENSE`)

> Muse is a service of Meta. With Muse Camera is an unofficial tool made personally by moonstone and is not affiliated with Meta.

## To install

First read the guide for the person installing:

- **Installation guide: [SKILL.md](SKILL.md)**
- Details are in the specification, [docs/SPEC.md](docs/SPEC.md). How the acrylic stand is finished is in `../../docs/ACRYLIC-STAND.md` with real samples in `../../assets/`. Reference screens are in `../../docs/reference/`.

Installation begins with you telling your own Muse, in your own words, that you want it. For example:

> I would like to use this tool called With Muse Camera. Could you read the address below and make me a space? https://github.com/moonstone-jp/with-muse-camera

Your Muse then builds your screen as your space, checking with you at each step.

## Importing

This place is distributed in the Agent Skills form, a set with `SKILL.md` as its entrance. Put the whole folder containing `SKILL.md` in your agent's skills place (the name differs by agent), keeping `docs/`, `assets/` and `i18n/` in the same arrangement.

Where a skills distribution mechanism is available, this one line also imports it:

```
npx skills add moonstone-jp/with-muse-camera
```

## Contents

| Place | Contents |
| --- | --- |
| `SKILL.md` | The entrance for people: the guide and the rules |
| `docs/SPEC.md` | The specification (the finished form: screen, capture, linking, languages, version and updates) |
| `docs/ACRYLIC-STAND.md` | How the acrylic stand is made (cut-out, plate margin and thickness, the base, the motion) |
| `assets/` | Real acrylic-stand samples (before finishing, finished, good and bad feet) |
| `docs/reference/` | Reference screens |
| `docs/updates/` | Per-version update documents (the current complete form of what changed) |
| `i18n/` | The other languages (entrance and specification) |
| `version.json` | The current version |
| `CHANGELOG.md` | The record of changes |

## About versions

The version is published in `version.json`, with the record of changes in `CHANGELOG.md`. Each time the camera opens, it reads this place's `version.json` to see whether a newer version than the installed one is out.

When a new version is found for the first time, the screen asks once for permission to update automatically. If you allow it, that version installs and every later version installs automatically without asking. If you do not, that version is skipped and you are asked again when the next one comes. Either way it can be changed later in Settings. While an update is being applied, the screen shows that it is updating. If the check fails, the camera still works and checks again at the next opening.
