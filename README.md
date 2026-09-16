# Chess Practice

A browser drill for memorizing chess opening lines. The board plays Black from a
prepared repertoire and you have to find White's move; get one wrong and the line
restarts. The repertoire shipped here is the London System, taken from public
Lichess studies in `studies/`.

## Running it

```bash
npm install
npm run dev      # http://localhost:5173
npm test         # vitest
npm run lint
npm run build
```

The app fetches `public/studies-with-eval.json` at startup. That file is checked
in, so `npm run dev` works without regenerating anything.

## How a drill works

Pick a chapter in the sidebar and the board loads a line from it. Lines are
chosen at random, weighted by `1 / (score + 1)`, so lines you keep getting wrong
come up more often. A correct move advances the line and Black replies
immediately. A wrong move shows the right one for 1.5 seconds, resets that line's
score to 0, and starts it over. Finish a line without pressing Hint and its score
goes up by 1; at 3 the line counts as mastered in the sidebar.

Lines are unlocked in chunks rather than all at once. A chapter starts at 4 plies
deep, and every 3 correct completions extend it by 2 more plies until the full
line is open. Both numbers are editable under "Chunk settings" in the sidebar.
The "From chunk" toggle above the board skips the moves you have already drilled
and drops you at the last White move of the unlocked prefix.

Alongside the board there is an eval bar fed by cached Lichess centipawn scores,
a hint button, and the arrows and square highlights authored in the original PGN
comments (toggleable via "Show annotations").

Progress lives in `localStorage` under `chess-practice:progress`,
`chess-practice:chunk-settings`, and `chess-practice:chunk-progress`. Clearing
site data resets everything.

## Studies pipeline

`studies/` holds Lichess PGN exports, one folder per chapter. The folder name
becomes the chapter id and its title-cased form becomes the chapter name, so
`studies/kings-indian/` shows up as "Kings Indian". Drop a `_name.txt` in the
folder to override that label. Currently 12 chapters.

```bash
node scripts/build-studies.js                 # studies/*.pgn  -> public/studies.json
node scripts/fetch-evals.js                   # + Lichess cloud evals -> public/studies-with-eval.json
node scripts/extract-variations.js <file.pgn> # split sidelines into sibling _var_N.pgn files
```

`build-studies.js` reads each PGN, strips sidelines down to the main line, and
records one entry per ply with its FEN, SAN move, and any arrow/highlight
annotation parsed from the move comment.

`fetch-evals.js` adds a `cp` score to every position from the Lichess Cloud Eval
API. It sleeps 1.1s between requests and reuses scores already present in
`studies-with-eval.json`, so re-running after adding a chapter only fetches the
new positions.

`extract-variations.js` is the way to get sidelines into the drill: the main-line
parser throws away anything in parentheses, so run this on a study first and it
writes each leaf of the variation tree as its own PGN file next to the original.
Then re-run `build-studies.js`.

## Adding a chapter

1. Export the Lichess study chapter as PGN into a new folder under `studies/`.
2. Optionally run `extract-variations.js` on it to pull out sidelines.
3. `node scripts/build-studies.js && node scripts/fetch-evals.js`.
4. Commit the regenerated JSON in `public/`.

## Layout

- `src/useDrill.js` - line selection, move validation, scoring, chunk advance
- `src/useProgress.js` - localStorage-backed scores and chunk state
- `src/PracticeBoard.jsx` - board, eval bar, hint, feedback
- `src/Sidebar.jsx` - chapter list, mastery bars, chunk settings
- `src/parseLine.js`, `src/buildTree.js` - PGN to SAN list, and merging lines into a move tree (not wired into the UI yet)
- `scripts/` - the studies pipeline, each with a `.test.js` beside it
- `london-system-lines.md` - reference notes on the ten main London lines
