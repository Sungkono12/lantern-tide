# 🏮 Lantern Tide

A cozy harbor **puzzle-simulation** for the browser. You are the keeper of a
sleepy harbor: bend the lighthouse beam with mirrors and relay lanterns to
light every boat at once — inside your oil budget, before the night ends,
while the tide periodically floods the sand and washes away anything you
forgot to anchor.

**▶ Play:** https://sungkono12.github.io/lantern-tide/

Built for **OpenGame Game Jam #1** (Simulation & management track).
Single static `index.html` (~51 KB), zero dependencies, zero network
requests, all art drawn in code, all sound synthesized with WebAudio.
Loads instantly and runs offline.

## How to play

- 🎯 **Goal:** light every boat simultaneously and hold the glow. Earn up to
  ★★★ per night for speed and thrift; progress saves locally.
- 🪞 **Mirror** (10 oil) bends the beam 90°. Click a placed mirror,
  right-click it, or press `R` to flip it. Drag pieces to move them.
- 🏮 **Relay lantern** (20 oil) splits one beam into three.
- ⚓ **Anchor** (15 oil) tide-proofs a piece sitting on sand. Unanchored
  pieces on sand wash away when the tide comes in (oil refunded).
- 🪨 Rocks swallow light. Boats let light pass through. Removing a piece
  refunds its oil.
- 💡 Stuck? `H` asks the old keeper for a hint (−150 score).

## Content

- **12 handcrafted nights** introducing mirrors, relays, sand & tide,
  anchors, and rock gardens, ending in Festival Night.
- **📅 Daily harbor** — a seeded generated puzzle, same chart for everyone.
- **♾️ Endless nights** — generated harbors that grow trickier.
- Every level (handcrafted and generated) is solver-verified solvable.

## Controls (desktop, mouse + keyboard)

| Input | Action |
|---|---|
| Click water | Place selected tool |
| Click / right-click mirror | Flip it |
| Drag piece | Move it |
| Shift+click | Remove piece |
| `←↑↓→` / `WASD` | Move cursor |
| `Enter` | Place at cursor |
| `1–4` | Select tool |
| `R` / `X` / `H` | Rotate / remove / hint |
| `P` / `Space` | Pause |
| `M` | Mute |
| `Esc` | Menu |

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a desktop browser.

## Tech notes

Vanilla JS + Canvas 2D. Beam tracing with loop detection, relay splitting,
tide simulation, particle effects, synthesized audio, `localStorage`
progress. No build step, no assets, no accounts, no tracking.
