# Captain Felix's star shuttle

A space shuttle story game covering 1st to 5th grade math, with two science questions in every ten, and stories about friendship, courage, honesty and caring for the universe we share: 21 missions, 800 math questions and 152 science questions, a timed daily practice and two recorded narrators. It is a plain web page with no build step, no accounts and no tracking.

## Play

Open the GitHub Pages address, then add it to your Home Screen:

- iPhone and iPad: in Safari, tap Share, then Add to Home Screen.
- Android: in Chrome, open the menu, then Add to Home screen.

After the first visit has finished downloading, it works without internet.

## Progress

Progress stays on the device. To move it, open "For grown-ups" at the bottom of the star map, copy the progress code and add it on the other device.

## Parent lock and refresh

"For grown-ups" opens with a 4-digit PIN that you choose the first time. It is a child lock kept on the device, not strong security. Refresh, at the top of the star map, checks for a new version of the game.

## Files

- `index.html`: the whole game. Stories are in the `M` list, question makers in `G`.
- `voice/`: recorded lines, one `.mp3` per mission with a `.json` index of byte ranges. If you change a story, its line falls back to the device's own voice until it is re-recorded.
- `lib/`: abcjs, which draws the sheet music.
- `sw.js`: offline support. `manifest.webmanifest` and `icons/`: Home Screen app.

## Credits

Piano sounds rendered with the FluidR3 GM soundfont (MIT). Music by Bach, Beethoven, Mozart and Petzold (public domain), engraved with abcjs (MIT, see `lib/`). Narration made with the Kokoro text-to-speech model (Apache 2.0). Fonts: Baloo 2 and Lexend (SIL Open Font License, see `fonts/`).
