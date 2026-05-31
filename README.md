# Jumpy Square 🟦

A simple, kid-friendly endless runner inspired by Geometry Dash. Built as a single
self-contained HTML file — no libraries, no build step, no network calls.

## Play

- **Tap the screen** or **press the spacebar** to jump.
- Hop the happy square over the orange spikes.
- The game speeds up very gently as your score climbs.
- Touch a spike and you'll get a friendly **Try Again!** screen.

## Run locally

Just open `index.html` in any modern browser. That's it.

## Tweak it

All the tunable constants are grouped near the top of the script in `index.html`:

- `GRAVITY`, `JUMP_VELOCITY` — jump feel
- `START_SPEED`, `MAX_SPEED`, `SPEED_RAMP` — pacing
- `spikeGap()` — spacing between spikes
- CSS variables (`--player`, `--spike`, …) — colors
