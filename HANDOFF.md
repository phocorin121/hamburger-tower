# HANDOFF: Hamburger Tower

## Owner rules (must follow)
- Beginner owner. Explanations in Japanese, simple words, one step at a time.
- Target market: USA. Japanese and English support planned. Offline use is the default.
- Do NOT delete existing features or designs without permission. Keep existing code and change only what is needed.
- Do NOT report unverified features as finished. Separate "bugs" from "improvement ideas".
- Do NOT start the Android implementation until the owner approves the UI.
- Final goal: publish on Google Play (ad monetization is proposed per app).

## What the game is
A stacking game like "Pancake Tower" (O!TOUCH) but with hamburger ingredients and a different look.
- A piece swings left and right at the top. Tap = drop.
- Order from the bottom: bun -> lettuce -> patty -> cheese -> bacon -> fried egg -> pickles -> tomato (then repeats).
- Game over: a piece misses the tower, or the tower becomes unbalanced and the upper part falls.
- Ending: a sesame bun drops onto the remaining tower, then the result screen shows "N 枚 ハンバーガー完成！".
- Score = number of dropped pieces (pieces that fell also count).
- Best score is saved with localStorage (key `hbtower`).

## Implemented in index.html (written, NOT yet verified on a real device)
- Title screen (Play / How to play), HUD (current / best), result screen
- New-record stamp + confetti, share buttons (X / Facebook / LINE via URL), Back / Play again
- Thin pieces with cute faces, checkered tablecloth background
- Auto zoom-out so the plate stays visible as the tower grows
- BGM and sound effects (WebAudio, ON/OFF button at the top right)
- Balance check: for each layer, the center of mass of the layers above must stay on the layer below

## Please check (review checklist)
1. Every button works: Play, How to play / Close, Play again, Back, sound ON/OFF, the 3 share buttons.
2. Screen transitions: title -> play -> game over -> result -> title / play again.
3. Dropped pieces do not slide sideways after landing (a previous bug was fixed).
4. The plate is always visible, even for very tall towers (50+ pieces).
5. Best score is kept after reloading.
6. Sound starts only after the first tap (browser rule) and stops when the tab is hidden.
7. Share buttons: check whether they open correctly on GitHub Pages and on a phone.
8. Layout on small phones (about 360 px wide) and large phones; safe-area (notch) handling.

## Known limits / ideas (not bugs)
- Japanese only for now. English text is planned.
- Sound is simple generated tones. Real BGM files may be better for the Android version.
- Idea: difficulty curve, daily goal, more ingredients, ad placement after the result screen.

## Next steps
1. Owner reviews the Web prototype UI and approves (or requests changes).
2. Fix bugs found in the checklist (minimal edits).
3. After approval only: Android implementation, test on a real device, prepare Google Play release.
