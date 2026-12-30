# antigravity-glitter

Declarative, CSS-animated SVG chat wallpaper theme plugins for Google Antigravity.

## Plugins

### `plugins/desk-buddy` — Pixel Art
Paired Dark and Light themes featuring a crisp `44×36` pixel-art desk buddy (`rendering: "pixelated"`, scaled `4×` in the bottom-right corner above the composer).
- `30s` stop-frame (`steps(1, end)`) state machine: typing bursts (`0.36s` alternating frames), idle pauses, and a reach → sip → set-down mug cycle.
- Coprime secondary loops: eye blink (`5.7s`), monitor code bars (`11.1s`), cursor (`1.1s`), and rising steam (`3.7s` / `4.3s`).
- Rare `HI!` screen takeover (`115s` cycle, `-96s` phase offset) with transition flash.
- Respects `prefers-reduced-motion: reduce`.

### `plugins/desk-buddy-line` — Line Art
Paired Dark and Light themes featuring a monoline vector desk buddy (`rendering: "auto"`, `200×160` anchored bottom-right above the composer).
- `32s` hybrid cycle: `steps(1, end)` gates between typing arms and a smooth 3-joint kinematic arm chain (shoulder → elbow → counter-rotating wrist) that lifts the mug to his mouth with a subtle head tilt and closed happy eyes.
- Coprime secondary loops: eye blink (`5.7s`), screen glow & code lines (`11.1s`), cursor (`1.1s`), and wavy Bezier steam curls (`3.9s` / `4.7s`).
- Rare `HI!` screen takeover (`115s` cycle, `-96s` phase offset) with scale pop-in.
- Respects `prefers-reduced-motion: reduce`.

## Installation

Copy either plugin folder into your global Antigravity plugins directory:

- **Windows:** `%USERPROFILE%\.gemini\config\plugins\`
- **macOS / Linux:** `~/.gemini/config/plugins/`

Then select **Desk Buddy** or **Desk Buddy (Line Art)** from the plugin's **Themes** card or under **Settings > Appearance > Preset**.
