**English** · [Español](Themes-es)

# Themes

CyberClock uses a single sober structural palette (deep navy surfaces, neutral text) with color entering only through a configurable **accent tint**: glows, borders, highlights and a subtle ambient kiss on the panels.

---

## Available Accent Tints

11 presets, normalized to a shared quiet luminance/saturation band so no accent can wash out the interface; Silver stays fully neutral:

| Tint | Description |
|---|---|
| **Ice** | Pale ice over deep navy |
| **Cyan** *(default)* | Quiet tropical cyan |
| **Azure** | Muted cornflower blue |
| **Mint** | Soft spearmint green |
| **Sage** | Gentle sage green |
| **Gold** | Soft candlelight gold |
| **Amber** | Warm sandy amber |
| **Coral** | Muted coral |
| **Rose** | Dusty pink |
| **Violet** | Powdery lavender |
| **Silver** | Neutral silver-gray monochrome |

---

## How It Works

- Tints are derived from a single seed color by the accent tint engine (`src/shared/tint.js`), then applied through CSS custom properties: every surface, border, glow and toggle follows the accent automatically. Silver keeps zero saturation and leaves the panel surfaces untinted.
- The CyberGems brand wordmark keeps its fixed color regardless of the selected tint.
- Settings saved with the old 5-skin theme system migrate automatically to their successor tint.
- Pick your tint in **Settings › General › Accent Tint**; the change applies live across every window (clock, mini, menus, About).
