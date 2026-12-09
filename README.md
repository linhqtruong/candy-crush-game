# Candy Crush Game

A match-3 puzzle: swap candies, chain cascades and chase target scores against the move limit.

**▶ Play the live demo: [linhtruong.com/game/candycrush](https://linhtruong.com/game/candycrush)** — no install, runs in your browser.
You can also open `Candy Crush.html` from this repo locally, or use this repo's GitHub Pages site once enabled.

![Gameplay](gameplay.gif)

**Controls:** Click/tap or swipe to swap adjacent candies.

## The AI in this game

The hint/demo agent searches legal swaps and prefers moves that set up cascades and special candies. Every game in this series ships with an **AI attract mode** (idle on the menu and the game demos itself) and a **toggleable Auto-AI** that can take over play at any time.

## Architecture

```mermaid
flowchart LR
    IN[Input<br/>click · swipe] --> SWAP[Swap validator]
    SWAP --> MATCH[Match detection<br/>3+ lines · special candies]
    MATCH --> CASC[Cascade resolver<br/>gravity · refill · chain multiplier]
    CASC --> SCORE[Score & moves]
    SCORE --> REN[Render<br/>animated board]
    BOARD[Board state] --> AGENT[Move-search agent<br/>scores every legal swap]
    AGENT -->|hint / demo move| SWAP
    SCORE --> SAVE[(localStorage<br/>best score)]
```

The whole game — engine, AI, graphics, sound — lives in the single file `Candy Crush.html`: a strict-mode IIFE with banner-sectioned modules (input, loop, entities, AI, render, audio), so the file that ships is the file you read.

## Engineering rules

- **One self-contained HTML file** — no build step, no dependencies, no frameworks. View source; that's the whole project.
- **Zero external requests** — graphics are procedural canvas, sound is synthesized WebAudio, and any fonts are embedded in the file. Disconnect the network and it still runs perfectly.
- **Deliberate dialect** — the JavaScript sticks to a widely compatible style (strict-mode IIFE, `var`, function declarations) so the exact file that ships runs on any modern or modest browser, straight off disk, with no transpile step.
- **Desktop + mobile** — keyboard/mouse and touch controls, responsive fullscreen layout.
- **Persistent records** — best scores and settings in `localStorage`.

## Testing

Headless smoke tests ship in `tests/` (Node 18+, zero dependencies):

```sh
node tests/smoke.mjs
```

They verify zero external requests, the single-file shape, a clean parse, and 30 animation frames of runtime without throwing.

## Run locally

```sh
git clone https://github.com/linhqtruong/candy-crush-game.git
cd candy-crush-game
# open index.html (redirects to the game) — or open Candy Crush.html directly
```

## Author

Built by [Linh Q Truong](https://github.com/linhqtruong) — Senior AI Engineer. One of eight single-file AI arcade games, all playable at [linhtruong.com/games](https://linhtruong.com/games/).

**Website: [LinhTruong.com](https://linhtruong.com)**

## License

MIT — see [LICENSE](LICENSE).
