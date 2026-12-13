# Candy Crush

A match-3 puzzle game in **one self-contained HTML file** — vanilla JavaScript
and Canvas 2D, zero dependencies, zero external requests — with 60 levels in
three goal types (reach a target score, clear the jelly, drop the ingredients)
on an 8 × 8 board of six candy colours. Its AI is not a heuristic that scores
the immediate match: for **every legal swap** it clones the board and
**simulates the entire cascade to the end** — gravity, refills, chained
special-candy beams and delayed wrapped-candy blasts included — then scores
the resulting end state against the level goal (jelly damage, ingredients
dropped or descended, specials created, raw clears). Near the end of a jelly
or drop level it switches to a deeper 2-ply search (with a third ply on the
best branch) to find create-then-use setups a single ply misses. That same
search drives the attract mode that plays by itself on load and the toggleable
Auto-AI that can take over a real game at any time.

![Gameplay](gameplay.gif)

*Attract mode: the cascade-simulating AI plays alone behind the title screen.*

## How to run

- **Local:** open `index.html` (a redirect) or `Candy Crush.html` directly in
  any modern browser. No build step, no server, no install.
- **Live:** <https://linhtruong.com/game/candycrush>

The game starts in attract/demo mode. Click, tap, or press Space to open the
level select; any pointer input during a game also switches Auto-AI off.

## How to play

Swap two adjacent candies so that three or more of a colour line up. Only
swaps that make a match — or that involve a special candy — are legal; an
illegal swap animates out and back and costs nothing. Each legal swap costs
one move. Matched candies pop, columns fall, new candies refill from the top,
and matches the refill creates resolve automatically as a **cascade** with a
rising combo multiplier. Reach the level goal before the moves run out.

### Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Swap candies | Click one candy, then an adjacent one — or drag/swipe across a candy | Tap one, then a neighbour — or swipe (drag past 0.35 of a cell) |
| Keyboard play | Arrow keys move the cursor, `Enter` / `Space` select then swap | — |
| Auto-AI on/off | `A` or the **AI** button | **AI** button |
| Lollipop hammer booster | `H`, then click a candy to smash it | **HAMMER** button, then tap a candy |
| Shuffle booster | `F` or the **SHUFFLE** button | **SHUFFLE** button |
| +5 moves booster | `N` or the **+5 MOVES** button | **+5 MOVES** button |
| Pause | `P` / `Esc` or the **II** button | **II** button |
| Mute | `M` or the **SND** button | **SND** button |
| Help / Settings | **?** / **SET** buttons (`Esc` closes) | **?** / **SET** buttons |

There is no separate hint button — watch attract mode, or toggle Auto-AI on
and let it play your board.

## Mechanics & scoring

### Scoring

| Event | Points |
| --- | --- |
| Candies cleared by a match | `cleared × 60 × combo` — combo is the cascade step (1 for your swap, 2, 3, … per chain) |
| Candies cleared by a special-candy swap | `cleared × 60` (flat, no combo multiplier) |
| Delayed wrapped-candy second blast | `cleared × 60 × max(1, combo)` |
| Hammer booster smash | 120 flat |

Combo 2+ shows SWEET! / TASTY! / DELICIOUS! / DIVINE! and the pop sound
climbs a pentatonic scale with the combo count.

### Special candies

Specials are created at the cell you swapped into (or the middle of the match
if that cell isn't part of it), and at most one special spawns per cell.

| Created by | Special | Effect when it fires |
| --- | --- | --- |
| Straight match of 4 | **Striped** | Clears a whole row or column. A vertical 4-match makes a row-firing stripe, a horizontal 4-match a column-firing one |
| Straight match of 5+ | **Color bomb** | Swap it with a normal candy to clear every candy of that colour |
| L- or T-shaped 5 (a horizontal and a vertical match sharing exactly one cell, 5 distinct cells) | **Wrapped** | Explodes in a 3 × 3 blast — then detonates a **second** 3 × 3 blast a moment later |

Specials caught inside any clear fire too, and chain: a striped candy hit by
a beam fires its own beam, a wrapped candy caught in a blast adds its 3 × 3
plus its delayed second blast. Swapping two specials together combines them:

| Swap | Result |
| --- | --- |
| Bomb + bomb | Clears the entire board |
| Bomb + striped | A 3-row + 3-column cross centred on the target |
| Bomb + wrapped | Clears the wrapped candy's colour board-wide, plus a 3 × 3 blast |
| Wrapped + wrapped | A 5 × 5 blast, then a delayed second 5 × 5 blast |
| Wrapped + striped | A single 5 × 5 blast |
| Striped + striped | One row plus one column (a cross) |

(Bomb + normal and wrapped/striped + normal are covered in the table above.)

Ingredients (cherries and hazelnuts on drop levels) are **indestructible**:
beams, blasts and bombs never clear them. They only leave the board by
falling to the bottom row, and they can only be swapped when the swap forms a
natural match.

### Levels, goals and stars

- **60 levels.** Levels 1–12 are hand-authored score levels (targets from
  2,500 in 25 moves up to 43,000 in 40 moves). Levels 13–60 are generated by a
  seeded PRNG (`mulberry`, seed `20260926`), so the campaign is identical on
  every load: types cycle through a fixed 12-level pattern of score, jelly and
  drop levels while a difficulty parameter `t` (0 to 1) scales targets,
  tightens moves and thickens the jelly.
- **Score levels:** reach `target` points. Stars at `target`, ≈1.55× and
  ≈2.25× (level 1: 2,500 / 4,000 / 6,000).
- **Jelly levels:** every jelly square has 1 or 2 layers; any clear on a
  square removes one layer. Clear them all.
- **Drop levels:** 2–4 ingredients spawn in the top 3 rows; bring them all to
  the bottom row.
- **Win is checked before lose:** reaching the goal with your last move wins.
  Winning unlocks the next level and records stars and best score per level.
- **Dead boards fix themselves:** a settled board with no legal move is
  automatically reshuffled (see Algorithms).

### Boosters

You start with **3 hammers, 2 shuffles, 2 × (+5 moves)**. Winning a level
awards +1 hammer, +1 shuffle for a 3-star win, and +1 (+5 moves) on every 5th
win overall. The hammer smashes one candy (not an ingredient) for 120 points
and cracks one jelly layer under it; shuffle runs the same no-dead-board
reshuffle on demand; neither costs a move.

## Design & architecture

Everything lives in the single file `Candy Crush.html`: a strict-mode IIFE in
a deliberate, widely compatible dialect (`var`, function declarations). The
board model and the AI are pure functions over a plain 8 × 8 grid of cell
objects — the same `planMatchClear` / `executePlan` code resolves the player's
moves and the AI's simulated ones — while the shell owns the tween-driven
resolution animation, Canvas rendering, WebAudio, input and the save file.

```mermaid
graph TD
    subgraph Model["Board model — pure logic over the grid"]
        GEN["Board generation<br/>genBoard · hasLegalMove · reshuffle"]
        MATCH["Match detection<br/>findMatches — runs of 3+"]
        PLAN["Clear planning<br/>planMatchClear · planSpecialSwap · expandBeams"]
        EXEC["Execution<br/>executePlan · settleBoard · applyGravity"]
    end
    subgraph AI["AI — cascade simulation"]
        SIM["Cascade simulator<br/>simMove · simFirst · simBlast · cloneGrid"]
        PICK["Move choice<br/>aiPickMove — 1-ply full-cascade value"]
        END["Endgame search<br/>aiEndgameMove — 2-ply + 3rd ply"]
    end
    subgraph Shell["Browser shell"]
        INPUT["Input<br/>pointer tap/drag · keyboard · buttons"]
        FLOW["Turn flow<br/>trySwap · resolveStep · drainBlasts · afterSettle"]
        RENDER["Canvas renderer<br/>candies · jelly · beams · particles"]
        AUDIO["WebAudio<br/>ADSR voices · noise sweeps · chord pad"]
        SAVE["localStorage save<br/>key candyCrushSaveV1"]
        LOOP["Main loop<br/>requestAnimationFrame · tweens/FX"]
    end
    INPUT --> FLOW
    FLOW --> PLAN
    PLAN --> EXEC
    EXEC --> FLOW
    GEN --> FLOW
    PICK --> SIM
    END --> SIM
    SIM --> PLAN
    SIM --> EXEC
    LOOP --> PICK
    FLOW --> RENDER
    LOOP --> RENDER
    FLOW --> AUDIO
    FLOW --> SAVE
```

### Turn & cascade resolution flow

```mermaid
flowchart TD
    SWAP["trySwap: swap two adjacent cells"] --> LEGAL{"Special swap or<br/>a match formed?"}
    LEGAL -- no --> BOUNCE["Animate out and back — no move spent"]
    LEGAL -- yes --> SPEND["moves − 1 · combo = 1"]
    SPEND --> PLAN{"planMatchClear / planSpecialSwap"}
    PLAN --> EXEC["executePlan: clear cells,<br/>damage jelly, spawn specials"]
    EXEC --> FALL["settleBoard: gravity + refill,<br/>collect bottom-row ingredients"]
    FALL --> BLAST{"Delayed wrapped blasts queued?"}
    BLAST -- yes --> DB["doBlast, 0.22 s apart"] --> BLAST
    BLAST -- no --> MORE{"Matches on the settled board?"}
    MORE -- yes --> INC["combo + 1"] --> PLAN
    MORE -- no --> DEAD{"Any legal move?"}
    DEAD -- no --> SHUF["Auto-reshuffle in place"] --> SETTLE
    DEAD -- yes --> SETTLE["afterSettle"]
    SETTLE --> GOAL{"Goal reached?"}
    GOAL -- yes --> WIN["Win: stars, unlock, booster rewards"]
    GOAL -- no --> OUT{"moves = 0?"}
    OUT -- yes --> LOSE["Lose screen"]
    OUT -- no --> WAIT["Wait for input / next AI tick"]
```

## Algorithms

### Match detection and clear planning

`findMatches` scans every row and column for maximal runs of 3+ cells of one
colour. Color bombs and ingredients are not matchable; striped and wrapped
candies match by their colour. `planMatchClear` turns the match list into a
clear plan — cells to remove, specials to spawn, beam effects, delayed blasts:

1. **L/T detection first:** every horizontal/vertical match pair sharing
   exactly one cell and totalling exactly 5 distinct cells becomes a wrapped
   candy at the intersection (or at the swapped-into cell, if it is one of
   the five); the other four cells clear.
2. **Straight matches:** length 4 spawns a striped candy, length 5+ a color
   bomb; the spawn cell is the swapped-into cell when it lies in the match,
   else the match's middle cell. All other matched cells clear.
3. **`expandBeams`** grows the clear set with a work queue: any striped candy
   inside it adds its full row or column, any wrapped candy adds its 3 × 3
   and queues its delayed second blast — and cells added by a beam are
   processed the same way, so specials chain until the queue drains.
   Ingredients are skipped everywhere: clears never remove them.

Swaps involving specials bypass match planning: `planSpecialSwap` returns the
combo table above directly (and `null` for two normal candies, or any swap
touching an ingredient, which must instead form a natural match).

### Gravity, refill and board generation

`applyGravity` compacts each column downward and refills the gaps from the
top with uniformly random colours. `settleBoard` alternates gravity with
`collectIngredients` (removing ingredients on the bottom row) until neither
moves anything, capped at 12 iterations.

`genBoard` deals a fully random board and re-deals — up to 120 times — until
it has **no pre-existing matches and at least one legal move**.
`hasLegalMove` tries every right/down swap (any swap touching a special candy
counts as legal, since specials always fire). `reshuffle` reuses the same two
conditions but only permutes normal-candy colours in place, up to 300 tries,
so a shuffle never moves your specials or ingredients.

### The AI: 1-ply search over fully simulated cascades

`aiPickMove` enumerates all candidate swaps (right and down neighbours only —
112 at most on an 8 × 8 board) and calls `simMove` on each. `simMove` clones
the grid and plays the move out to the end of its cascade using the game's own
planning/execution functions:

- **`simFirst`** resolves the first clear deterministically — the special-swap
  plan, or the match plan with the spawn preference set to the swap's
  destination cell — including recursive simulation (`simBlast`) of wrapped
  candies' delayed blasts.
- The remaining cascade steps are simulated with `planMatchClear` in a loop
  (guard: 40 steps), refills and all.

Simulating with the real engine has side effects — score, jelly damage, FX —
so `simBegin`/`simEnd` shelve them: the jelly grid is swapped for a copy, the
score/combo/ingredient counters are snapshotted, and the FX arrays are
truncated back to their pre-simulation lengths afterwards.

Each simulated clear is reduced to metrics — cells cleared, specials created,
ingredients collected, ingredient rows descended, jelly layers damaged, jelly
squares finished — and scored:

```text
value(m) = 2 × cleared + 25 × specials + 300 × collected
         + 40 × descended + wd × jellyDamaged + wf × jellyFinished

move value = value(first clear, wd=60, wf=100)
           + 0.4 × value(rest of cascade, wd=40, wf=80)
```

The first clear is deterministic, so its goal effects count at full weight;
the refill-driven tail is luck, so it is discounted to 0.4×. The pick is the
argmax with a small random tie-break (0–3). Raw simulated score is tracked
during simulation but is deliberately **not** what the 1-ply pick maximises —
goal progress is.

### Endgame search (2-ply, 3rd ply on the best branch)

When little goal work remains — jelly layers left ≤ 10, or 1–2 ingredients
still on the board — `aiPickMove` first asks `aiEndgameMove`, because the
winning line is often *create a special now, use it next move*:

1. Every legal swap is scored by `detGoal` on its deterministic first clear
   only: `300 × collected + 40 × descended + 30 × specials + 60 × damaged +
   100 × finished`.
2. The top 8 candidates each get a full second ply (the best `detGoal`
   follow-up anywhere on the resulting board); the top 3 also get a third ply
   on their best second-ply branch.
3. Ranking is `v1 + 0.9 × v2 + 0.8 × v3`, plus proximity bonuses (+25 if a
   swapped cell's column holds an ingredient in the bottom 3 rows, +12 near a
   remaining jelly square) and a 0–2 random tie-break.

If the best line's goal progress is under 40, the endgame search returns
`null` and the normal 1-ply pick is used instead.

### Attract mode and Auto-AI

Both are the same `aiPickMove` on a timer. Attract mode starts a level-6
board with 999 moves and picks a move every **0.85 s** (regenerating the
board if none exists); Auto-AI in a real game picks every **0.7 s** with the
live jelly grid passed in. Any pointer input switches Auto-AI off, so taking
over is instant.

## Tech notes

- **Single file:** one `Candy Crush.html` — markup, CSS, and JavaScript
  inline. `index.html` is only a redirect to it. No build step, no bundler,
  no assets.
- **Zero dependencies, zero external requests:** no CDN, no web fonts (system
  font stacks only), no images, no network calls — verified by the smoke
  test. All sound is WebAudio synthesised in code (ADSR oscillator voices,
  filtered noise sweeps, a crossfading chord pad, a dynamics compressor);
  there are no audio files.
- **Client-side only:** rendering is Canvas 2D (board plus an ambient
  background canvas) driven by `requestAnimationFrame`; the frame delta is
  clamped to 0.1 s, device pixel ratio is capped at 2, and a win eases a
  slow-motion time scale to 0.22× for the celebration. All resolution is
  tween-driven, sequencing swap → pop → fall → blast → cascade.
- **Persistence:** one `localStorage` record under the key `candyCrushSaveV1`
  — per-level stars and best scores, unlocked level, booster counts, total
  wins, and settings (volume, muted).
- **Testable surface:** the game exposes its internals as `window.__cct`
  (`aiPickMove`, `simMove`, `planMatchClear`, `planSpecialSwap`, `genBoard`,
  `hasLegalMove`, state and save objects), so the code the browser runs can
  be driven headlessly.

## Tests

```bash
node tests/smoke.mjs
```

The smoke test (Node 18+, zero dependencies) finds the game HTML in the repo
root and verifies: **zero external requests** (no external `<script src>`,
`<link href>` or `<img src>`, no remote CSS `@import` or `url()`); the
**single-file shape** (exactly one inline `<script>`); that the JavaScript
**parses** (compiled with Node's `vm`); and that the game **initialises and
runs 30 animation frames** against a stubbed DOM/canvas without throwing.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Linh Truong.
