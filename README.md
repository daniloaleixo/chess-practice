<div align="center">

# ♟️ Chess Practice

### Drill your opening repertoire until it's automatic.

The board plays Black from a prepared repertoire. You find White's move.<br/>
Get one wrong and the line starts over. The lines you miss most come back most often.

<br/>

[![Live demo](https://img.shields.io/badge/▶%20Live%20demo-chess--practice-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://chess-practice-ebon.vercel.app)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![chess.js](https://img.shields.io/badge/chess.js-1.4-769656?style=for-the-badge)
![Vitest](https://img.shields.io/badge/tested%20with-Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Lichess](https://img.shields.io/badge/studies%20from-Lichess-000000?style=for-the-badge&logo=lichess&logoColor=white)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daniloaleixo)

<br/>

**[Try it](https://chess-practice-ebon.vercel.app)** ·
**[How a drill works](#-how-a-drill-works)** ·
**[Quickstart](#-quickstart)** ·
**[Repertoire](#-the-repertoire)** ·
**[Studies pipeline](#-studies-pipeline)** ·
**[Add a chapter](#-adding-a-chapter)**

</div>

---

## ✨ At a glance

<table>
<tr>
<td align="center"><h2>12</h2>chapters</td>
<td align="center"><h2>21</h2>lines to drill</td>
<td align="center"><h2>1 / (score + 1)</h2>weighting, so weak lines<br/>come up more</td>
<td align="center"><h2>0</h2>accounts or servers.<br/>Progress stays in your browser</td>
</tr>
</table>

- 🎯 **Active recall**: you play the moves yourself. Reading a line doesn't count.
- 🔁 **Spaced by mistakes**: a miss resets that line's score, so it comes back sooner.
- 🧱 **Chunked unlocking**: learn a line a few plies at a time, not all at once.
- 📊 **Eval bar**: cached Lichess cloud evals for every position.
- 🏹 **Author annotations**: the arrows and highlights from the original study comments.
- 💡 **Hint button** for when you're stuck. Using it means the line doesn't score.

---

## 🧠 How a drill works

```
pick a chapter ─► weighted random line ─► you play White ─┬─ ✅ correct ─► Black replies ─► …
                                                           │
                                                           └─ ❌ wrong ─► show the right move (1.5s)
                                                                          score = 0, restart line
finish without a hint ─► score + 1 ─► at 3 the line is ⭐ mastered
```

**Scoring.** Each line has a score. Lines are picked at random, weighted by `1 / (score + 1)`, so the ones you keep missing come up more. Finish a line without pressing Hint and its score goes up by 1. A wrong move sets it back to 0. A line at 3 shows as mastered in the sidebar.

**Chunks.** A chapter starts 4 plies deep. Every 3 correct completions open 2 more plies, until the whole line is unlocked. You can change both numbers under **Chunk settings** in the sidebar. The **From chunk** toggle above the board skips the moves you've already drilled and starts you at the last White move of the unlocked part.

**Persistence.** Progress lives in `localStorage` under `chess-practice:progress`, `chess-practice:chunk-settings` and `chess-practice:chunk-progress`. Clearing site data resets everything.

---

## 🚀 Quickstart

```bash
git clone https://github.com/daniloaleixo/chess-practice.git
cd chess-practice
npm install
npm run dev        # http://localhost:5173
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Vite dev server |
| `npm test` | Run the Vitest suite once |
| `npm run test:watch` | Vitest in watch mode |
| `npm run lint` | ESLint |
| `npm run build` | Production build into `dist/` |

At startup the app loads `public/studies-with-eval.json`. That file is checked in, so `npm run dev` works without regenerating anything.

---

## 📚 The repertoire

A White **London System** repertoire (`1.d4` · `Nf3` · `Bf4` · `e3`), built from public Lichess studies, with chapters for Black's main tries:

| Chapter | Lines | | Chapter | Lines |
| --- | :-: | --- | --- | :-: |
| Main Ideas | 1 | | King's Indian | 6 |
| London vs …Bf5 | 1 | | Grünfeld | 1 |
| London vs …cxd4 | 1 | | Benoni | 2 |
| London vs …Ne4 | 1 | | Benko | 3 |
| …d5 | 1 | | Dutch | 2 |
| Copycat | 1 | | Lit Defense | 1 |

[`london-system-lines.md`](london-system-lines.md) has reference notes on the ten best-known London lines.

---

## 🔧 Studies pipeline

```
studies/<chapter>/*.pgn ──build-studies──► public/studies.json ──fetch-evals──► public/studies-with-eval.json ──► app
            ▲
            └── extract-variations (split sidelines into their own PGNs)
```

```bash
node scripts/build-studies.js                 # studies/*.pgn -> public/studies.json
node scripts/fetch-evals.js                   # + Lichess cloud evals -> public/studies-with-eval.json
node scripts/extract-variations.js <file.pgn> # split sidelines into sibling _var_N.pgn files
```

- **`build-studies.js`** reads each PGN, cuts it down to the main line, and writes one entry per ply with its FEN, SAN move, and any arrow or highlight parsed from the move comment.
- **`fetch-evals.js`** adds a centipawn `cp` score to every position from the Lichess Cloud Eval API. It waits 1.1s between requests and keeps scores already in `studies-with-eval.json`, so after adding a chapter only the new positions are fetched.
- **`extract-variations.js`** is how sidelines get into the drill. The main-line parser drops anything in parentheses, so run this first: it writes each leaf of the variation tree as its own PGN next to the original.

Each folder under `studies/` is one chapter. The folder name is the chapter id, and its title-cased form is the label (`studies/kings-indian/` → "Kings Indian"). Add a `_name.txt` to the folder to set a different label.

---

## ➕ Adding a chapter

1. Export the Lichess study chapter as PGN into a new folder under `studies/`.
2. Optional: run `extract-variations.js` on it to pull out the sidelines.
3. Run `node scripts/build-studies.js && node scripts/fetch-evals.js`.
4. Commit the regenerated JSON in `public/`.

---

## 🗂️ Project layout

```
src/
├── App.jsx              # wiring
├── useDrill.js          # line selection, move validation, scoring, chunk advance
├── useProgress.js       # localStorage-backed scores and chunk state
├── PracticeBoard.jsx    # board, eval bar, hint, feedback
├── Sidebar.jsx          # chapter list, mastery bars, chunk settings
├── parseLine.js         # PGN -> SAN list
└── buildTree.js         # merge lines into a move tree (not wired into the UI yet)
scripts/                 # studies pipeline, each with a .test.js next to it
studies/                 # Lichess PGN exports, one folder per chapter
public/                  # generated studies JSON served to the app
```

---

## 🙏 Credits

- Opening lines come from public [Lichess](https://lichess.org) studies. Position evals come from the [Lichess Cloud Eval API](https://lichess.org/api#tag/Analysis).
- Built with [chess.js](https://github.com/jhlywa/chess.js) and [react-chessboard](https://github.com/Clariity/react-chessboard).

---

<div align="center">

## ☕ Support the project

If this helped you stop blundering in the opening, you can buy me a coffee.

<a href="https://buymeacoffee.com/daniloaleixo"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="50"/></a>

<sub>Made with ♟️ and ☕ by [Danilo Aleixo](https://github.com/daniloaleixo)</sub>

</div>
