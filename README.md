# Messy Virgo City — play in your browser

**Play now:** https://oxizbinance-aox.github.io/messy-virgo-city/

A 2.5D (HD-2D) web game by Messy Virgo — hunt hidden tokens in Altstadt,
Zürich, judge their PRESENTATION like Spot the Rug (SAFE / WATCH / RUG),
earn points and money. Check before you buy!

## How to play

- **Phone / touch:** open the link, tap the screen to start. Use the
  virtual joystick (bottom-left) to walk, and the on-screen buttons:
  **INTERACT** (inspect a token / talk / shop), **RUN** (hold to sprint),
  **JUMP**. Help / Skills / Messy Hint buttons are at the bottom-left.
- **PC / keyboard:** WASD or arrows to walk, Shift to run, Space to jump,
  E to interact, H for Help, K for Skills, Q for a Messy Hint.

## Flow

1. Menu → visit messyvirgo.com and app.messyvirgo.com to learn your mission.
2. Register with your Telegram username (score is saved per username).
3. Pick a character: AOX (Speed +10%), Franco (Hint cooldown −25%),
   Michael (Detection +20%). Messy is your guide.
4. Hunt hidden tokens — UNLIMITED. Judge each token's presentation.
   Correct: +100 points + $50. Wrong: +10 points + 1 RUG strike.
   5 RUG strikes = ejected for 3 hours (warning at 4/5).
5. Spend your money at the café, market, and general store; upgrade
   skills (Detector / Speed / Messy Hint).

All in-game text is in English. All tokens in the game are fictional.

## Tech

Built with Godot 4.7.2 (GL Compatibility), exported for Web **without
thread support** (no SharedArrayBuffer / COOP-COEP headers needed), so it
runs on any static host. Source project lives in the Messy Virgo City
game workspace. Music is a procedural placeholder loop; the real theme
song comes later.
