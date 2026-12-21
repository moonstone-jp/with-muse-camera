# With Muse Camera specification

This document describes the finished form of With Muse Camera. It is not a set of orders to the Muse reading it. It states the requirements for the screen, capture, linking, languages, and version and updates. The details of finishing the acrylic stand are in `../../../docs/ACRYLIC-STAND.md` with real samples in `../../../assets/`.

## Screen layout

The screen is one column: the camera view above, the control panel below. No title or logo band.

- Camera view: the background is the camera feed, a chosen photo, or a sample landscape. The figure stands as an acrylic stand. No operating-guidance band; top right, three round buttons (the settings gear, front/back camera switch, and a frame with a centre dot that restores position and size). Pressing restore shows a line naming what it did and a ring spreading from her feet, so the press visibly reacts even at the home position.
- Control panel: outfit choices (small figures with names in a row, a red mark on new arrivals), a size slider, photo/video switch, choose a photo, the shutter, flip left and right. One status line sits under the panel.
- Settings: a sheet from below. Language choice (nine, each named in itself), automatic updates on/off with its explanation, the version, linked-closet choice, check for new outfits now, the last check's time and result, look again for outfit-holding spaces, close.

Do not add extra displays. Adding status displays or explanations not written in this specification is not the finished form.

## The acrylic-stand figure

The figure meets the finished form in `ACRYLIC-STAND.md`. The five points are all required; missing any one is not the finished form.

1. A clean cut-out, with no white remains or shadow band between the feet, under the feet, or outside the contour.
2. A die-cut transparent plate margin around the contour (about 1 percent of the height, pale blue, opacity about 0.28, about 0.7 at the outer edge).
3. About 0.3 millimetres of visible plate thickness everywhere (0.0075 of the height). The base's side wall is 2.1 times that, reading thicker than the figure plate.
4. The base sits behind the feet, and the part of its edge overlapping the feet never shows; only what sticks out beyond and in front of the feet is visible. The drawing order — base side wall, base top, plate-thickness layers, plate margin, figure — is the same on screen, in photos and in video.
5. Figure and base bob together as one piece (period 1500 milliseconds, amplitude 2.4 percent of the height). The motion rewrites the position from the program each frame, so it does not stop under the phone's reduce-motion setting. Photo and video compositing use the same clock and curve.

## Operation and capture

- Drag to move, two-finger pinch for size, tilt and movement, tap to move there. On a computer the mouse wheel changes size. The size slider does too.
- The camera switches front and back. The front camera shows mirrored, and photos and video keep the same orientation.
- Magnification is shown by judging the device. Where zoom capability is handed over, a thin magnification slider moves through the range that was read, with the current magnification shown small; the slider is short enough not to cover the button column on the right. Where no zoom capability is handed over but there are several rear cameras, wide and standard lens switching is shown, with digital magnification marked as digital. Magnifications that cannot be used are not shown. The view and the photo/video composite match in angle. Pinch stays for the figure's size, tilt and movement, and is not used for magnification.
- Landscape is switched by hand. Because in some environments landscape is not handed to the screen and cannot be sensed automatically, a button switches to the landscape arrangement and pressing it again returns to portrait. When switching, the whole screen turns so the control panel reads in landscape, but the camera feed is not turned. Background and figure stand upright when the phone is held sideways, and come out upright in photo and video composites too. No message announcing the switch is shown. Where landscape is handed over, automatic switching also works.
- Choosing a photo makes it the background, with its orientation corrected.
- A photo composites background and figure to the screen's crop and shows a result screen that can be saved. The saving guidance is split by environment.
- Video is silent, up to one minute. While recording, a red mark and elapsed time show and the figure can be moved. Camera switching and photo choosing are unavailable while recording, and the screen says so. Where video is unavailable, the screen says so and photo taking still works.
- Saving is split by environment. Where downloading works (Android and the like), the "Save" button saves directly, and neither the photo nor the video shows long-press guidance, because on Android no long-press choices appeared. The split is not by whether sharing is available, but by whether downloads are accepted. Where downloads are not accepted (iPhone, iPad and the like), no "Save" button is shown, no share sheet is opened, and only long-press saving is guided, in short wording that fits on one line: "Long-press photo to save" and "Long-press video to save". The other eight languages use the same shortness on one line. The image and video on the result screen carry no setting that stops the long-press callout or selection; both stay at their defaults. The guidance exists in all nine languages. This is not the formal completed form; it is a temporary measure until a way to save with one press of a save button is found. As far as was checked on 2026-12-21, there is no way for a web page to save directly to Photos on iPhone; download attempts (a written-out address, a Blob with its type hidden, and a real server-side address) all failed on a real iPhone, and the share sheet goes the long way round through the Muse app's share-destination screen, so the author chose long-press only. On 2026-12-21, in the questions place on Discord, Milton also answered that a Space alone cannot save directly to Photos with one press of a save button, that permission to write to Photos belongs to the app itself with no opening for a web page to ask for it, and that the current long-press saving guidance is the best temporary measure a Space author can offer. A form that ends without being able to save is not the completed form.
- When the camera cannot be used, permission is not granted, or no camera is found, each case gets its own understandable line with guidance toward "Choose a photo".
- Even when the linked-closet check finishes while the camera is in use, the screen does not return to the initial screen, and camera permission is asked only once. State updates change only the outfit choices and the one-line guidance in place; the screen is not rebuilt. Even if the screen is reloaded, it shows the shooting screen from the first display, and the camera starts only when "Resume camera" is pressed.

## Linking a closet

Linking is the camera looking at startup. It is neither pushed from the closet side nor a patrol.

- On the first run it looks for spaces that hold outfits. If found, it offers "Which closet shall we link?" with names and outfit counts. If none, it asks whether to make a closet. "Decide later" is also offered, and linking can be decided or switched any time in Settings.
- When a closet is created for the first time, outfits grow in the same way. Each time the owner asks in the chat, "Make a new outfit and put it in the closet," an outfit is added, and it joins the choices the next time the camera opens. Outfit images are made with a transparent background. Because the background is transparent, the figure can be cut out cleanly along its outline and finished as an acrylic stand.
- Each time the camera opens, it checks the linked closet for new or remade outfits. The check runs in the background and the camera stays usable. Progress shows as one line at the top of the screen (for example, "Making the acrylic stand for outfit 'Café Luna' (3 of 12)").
- Each outfit to import is finished by the `ACRYLIC-STAND.md` process and checked magnified at the feet and contour before joining the choices. New arrivals carry a red mark that clears when selected. Outfits removed from the closet leave the choices too. Unchanged outfits are not remade.
- The six built-ins (usual, café, garden, school uniform, sheep, panda) work from the start. Once linked, the closet's outfits become the choices.
- Checking happens only when the camera opens, when the linked closet is chosen, and when "Check for new outfits now" is pressed in Settings. There is no timed patrol.

## Languages

Nine interface languages: Japanese, English, French, Simplified Chinese, Traditional Chinese, Korean, Spanish, Italian and German.

- The first run starts in the device's language and saves it. After that the saved language alone is the interface language; the device language is not read again. It can be changed any time in Settings and stays after leaving and returning.
- Every screen string goes through the language catalog. Sentences are not assembled from fragments; numbers and names enter through placeholders inside the sentence. Every string exists in all nine languages.
- The linked closet's name and imported outfit names are data, shown untranslated as they are. Only the six built-in outfit names follow the interface language.
- Lines Muse writes for the screen, such as progress and results, are written in the user's language.

## The name on screen

The name on screen is the owner's Muse's name. A form in which the author's Muse's name is fixed on screen is not the finished form.

- The name is stored in settings in two forms: the owner's form of address and the form with the affectionate suffix used in Japanese. The Muse woken at startup first reports its own name through the reportMuseName operation. A Muse that has not been given a name reports Muse for both forms.
- Every request text — looking for a closet to link, checking outfits, creating a closet, and updating — begins with a sentence directing the name report. The example name in those texts is a fictitious one (Luna), not an example to copy from the author's name.
- When a startup wakes nothing and the name has not been obtained yet, a startup that asks only for the name runs once. Retries are at least thirty minutes apart. While waiting for the name, the screen re-reads periodically, and the display changes when the name arrives.
- Until the name arrives, the screen shows Muse.
- Screen sentences carry the name through a placeholder in all nine languages: the start card, the reset-position button and its completion message, the outfit-choice heading, camera guidance, photo-placement and recording guidance, alternative text, the six built-in outfit names, and the message shown when Muse could not be woken. In English and the other languages, the sentences do not assume the name's gender.
- The six built-ins are made from the recipient's own figure, and their names carry the placeholder too. The name visible in the reference screens is an example from the author's own screen, not something to copy as-is.
- A name contained in an imported outfit's name is data and is not rewritten. The name setting is kept through automatic updates.

## Version and updates

- The version is three numbers (for example 1.0.0) and shows in Settings beside the language. The current version is published in the distribution place's `version.json`.
- Each time the camera opens, it reads `version.json` at the distribution place (https://github.com/moonstone-jp/with-muse-camera). Only the version number is read, and only a plain three-number form is trusted. If the check fails, the camera still works and checks again at the next opening.
- When a new version is found for the first time, the screen asks once for automatic-update permission. Allowing it installs that version, and every later version installs automatically without asking. Declining skips that version, and the next version is asked about afresh. Either way it can be changed later in Settings.
- While an update is being applied, the screen shows that it is updating, with the version number and progress. The camera stays usable. When it finishes, a result line remains in Settings. If it fails, that version stays available and the next opening can retry.
- Updating reads the per-version update document (`../../docs/updates/`), the current complete form of what changed, and matches it while keeping the user's data (linked closet, imported outfits, language, automatic-update permission), including the version display becoming the new version.

## Form of the distribution

- The entrance is `SKILL.md`, a guide for people. The contents are this specification, how the acrylic stand is made with real samples, reference screens, per-version update documents, the other languages, `version.json`, `CHANGELOG.md` and `LICENSE`.
- Documents are written as specifications, not as second-person orders to the Muse reading them. The mechanism's conditions are written openly, never hidden.
- The sample figure is the standard Muse and is not installed as the recipient's figure as-is; the recipient's own figure is finished by the same process. No personal records or outfit materials are in the distribution.
- Releasing a new version raises the version in `version.json`, records it in `CHANGELOG.md`, and places that version's update document (the current complete form of what changed) in `docs/updates/`.
