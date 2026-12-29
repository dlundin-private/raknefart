# Räknefart

A maths game for children (ages 6–13): calculate as fast as you can and race your own record. Sibling of Läsfart. Hobby project, played by the family on phones, tablets and computers.

Docs, code comments and commit messages are in English. The game itself is in Swedish.

## Principles (do not break these)
- All text the children see is in Swedish. Decimal comma in times (34,2).
- No ads, no pay-to-win, no purchases. You compete against yourself, never against other players.
- No Cloudflare and no backend. Everything lives in git.
- No build step. The whole game is `index.html` with inline CSS and JS. The files in the root are published exactly as they are, and `index.html` can be opened directly in a browser (without offline mode).
- Nothing is loaded from other sites. The fonts Fredoka and Atkinson Hyperlegible are in `fonts/` (SIL OFL, licence texts alongside) and load via `@font-face`. Do not link to Google Fonts: it sends the visitor's IP address to Google (GDPR). The game must still work with the fallback fonts.
- The game must work offline.

## Files
- `index.html` — the whole game.
- `sw.js` — service worker that stores all files for offline mode.
- `manifest.webmanifest` and `icons/` — let the game be added to the home screen.
- `fonts/` — the fonts (woff2) with their OFL licences.
- `CNAME` — custom domain for GitHub Pages.
- `CHANGELOG.md` — release notes, newest first. Add an entry whenever `VERSION` is bumped.
- `CLAUDE.md` — this file.

## Offline mode
`sw.js` stores the files in the `FILES` list on the first visit and then answers from the cache. **Bump `VERSION` in `sw.js` whenever a published file changes**, otherwise installed copies keep showing the old version. Add new files to `FILES`.

## Game modes
The mode is chosen with the tabs above the level list and applies to every level (`MODES`, the choice is saved in `state.mode`).
- **Lopp** (`race`): a fixed number of correct answers, as fast as possible. Record = best time, gives stars.
- **Minutjakt** (`sprint`): as many correct answers as possible in 60 seconds (`SPRINT`). A wrong answer costs 3 seconds. The ghost runs at record pace.
- **Tre liv** (`lives`): each problem has its own time limit, which shrinks with every correct answer down to a floor. A wrong or late answer costs a life. Three lives (`LIVES`). The finish flag is the record.

In Minutjakt and Tre liv the record is the number of correct answers, and they give no stars. Missed problems are collected and come back in every mode.

## Pace for younger children
Each player has a `young` setting ("8 år eller yngre"), chosen when the player is added and changeable above the level list. It belongs to the player, not the level, because older children also play the easy levels. The values are in `PACES`:

| | `normal` | `young` |
|---|---|---|
| Correct answers per race (`goal`) | 20 | 10 |
| Right answer shown (`right`) | 0.17 s | 0.6 s |
| Answer shown after a mistake (`wrong`) | 1.1 s | 2.5 s |
| Clock stops while the answer is shown (`hold`) | no | yes |
| Star limits (`star`) | `t` | `t × 1.5` |
| Tre liv, first time limit (`limit`) | `t[0] × 2` s | `t[0] × 4` s |
| Tre liv, factor per correct answer (`shrink`) | 0.94 | 0.97 |
| Tre liv, shortest time limit (`floor`) | `t[1] × 0.7` s | `t[1] × 2` s |

Records are saved separately per pace, since they cannot be compared. Stars and missed problems are shared.

## Rules
- The answer is checked automatically once the right number of digits is entered. No enter key.
- Wrong answer: +3 seconds (`PENALTY`), the right answer is shown, and the problem comes back 3 problems later.
- Missed problems are saved per player and level (max 12) and make up about 30 % of the problems in later rounds. They are removed when answered correctly on the first try.
- The ghost ("R") runs at the pace of the player's record on the level.
- Stars: 1 for finishing, 2 and 3 if the average time per problem is within the level's limits `t: [twoStars, threeStars]` (seconds).
- All levels are open. Nothing to unlock.

## Levels
The levels are in the `LEVELS` array. Each level:
```js
{ id:'gg1', name:'Gånger 2, 5 och 10', hint:'Från 8 år', t:[4,2.5], gen(){ return P('3 × 4', 12); } }
```
- `gen()` returns `P(question, answer, blank)`. With `blank = true`, `?` in the question marks where the answer goes (e.g. `'7 + ? = 10'`). Otherwise `question = ?` is shown.
- Use the real characters: `−` (minus), `×`, `÷`.
- Answers must be integers ≥ 0 with at most 4 digits.
- Never change the `id` of an existing level: saved records would be lost.
- `mix` picks at random from the other levels except the easiest ones. Update the filter when adding levels.

## Saved data
`localStorage`, key `raknefart-v1`, always inside try/catch:
```js
{ players:[{ id, name, young?: bool, levels:{ [levelId]: {
    best: ms|null, sprint?: count, lives?: count,         // normal pace
    best10?: ms, sprint10?: count, lives10?: count,       // young pace
    stars: 0-3, missed: [{q,a,blank}] } } }],
  current: playerId, mode: 'race'|'sprint'|'lives' }
```
The children's records must not disappear. If the structure changes, add a migration that reads the old data, and only change the key if necessary.

## Design
- Colours are CSS variables on `:root`, with dark mode via `prefers-color-scheme` and `data-theme`. Always use the variables.
- Fredoka for digits and headings, Atkinson Hyperlegible for body text (easy for children to read).
- The running track (blue track, yellow player token, chequered finish flag) is the game's signature.
- Respect `prefers-reduced-motion`. The digit keys react to `pointerdown` for speed, and the keyboard works on computers (digits, Backspace, Escape).
- Important: elements hidden with the `hidden` attribute that also have `display` set in CSS need a `[hidden]{display:none}` rule, otherwise they still show.

## Test after changes
1. Syntax check: `node -e "new Function(require('fs').readFileSync('index.html','utf8').match(/<script>([\s\S]*)<\/script>/)[1])"`
2. Open `index.html` in the browser: create a player, run a race, answer wrong at least once, check the result page, run again so the ghost shows. Also try Minutjakt and Tre liv (let the time run out), and both paces.
3. Check a narrow phone view (about 375 px) and both light and dark mode.
4. Offline (via a local server, e.g. `npx serve .`): load the page, turn off the network in DevTools and reload.

## Publishing
GitHub Pages publishes the `main` branch from the root (repo `dlundin-private/raknefart`). A push to `main` is live within a few minutes at https://raknefart.chandler.se (the `CNAME` file; the DNS record points to `dlundin-private.github.io`).

The `localStorage` data belongs to the domain. Do not change the domain, or every player starts over.
