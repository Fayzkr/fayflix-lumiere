# Fayflix Lumière

A Jellyfin theme inspired by the grandeur of a private screening room. Cinema gold, editorial serif typography, warm grain, and deliberate cinematic pacing.

![Theme: Lumière](https://img.shields.io/badge/theme-lumi%C3%A8re-C7922A?style=flat-square)
![Jellyfin](https://img.shields.io/badge/jellyfin-compatible-00A4DC?style=flat-square)

---

## Preview

| What | How it looks |
|------|-------------|
| Background | Deep warm black `#09070` |
| Accent | Cinema gold `#C7922A` |
| Display font | Cormorant Garamond (section titles, item names, search) |
| Body font | DM Sans (UI, card text, inputs) |
| Glass | Amber-tinted dark frost, `blur(20px) saturate(140%)` |
| Grain | Subliminal film grain overlay at 3.8% opacity |
| Radii | 8 px cards · 14 px panels · pill tabs |
| Easing | Deliberate cinematic curve `cubic-bezier(0.23, 1, 0.32, 1)` |

**Distinctive details:**
- Gold accent bar to the left of every home section title
- Warm sepia tone baked into backdrop image processing
- Cormorant Garamond at large sizes for all display text
- Gold-tinted slider thumbs and progress bars
- Slower, unhurried section entrance animations (dissolve, not snap)
- Film grain rendered via inline SVG turbulence filter

---

## Installation

### Method 1 — Paste the CSS (recommended)

1. Open your Jellyfin web interface and log in as an administrator.
2. Go to **Dashboard → General**.
3. Scroll down to the **Custom CSS** field.
4. Copy the contents of [`theme.css`](theme.css) and paste them in.
5. Click **Save** and hard-refresh your browser (`Cmd+Shift+R` / `Ctrl+Shift+R`).

### Method 2 — Import from GitHub (always up to date)

Paste this single line into the **Custom CSS** field instead:

```css
@import url('https://raw.githubusercontent.com/Fayzkr/fayflix-lumiere/master/theme.css');
```

> **Note:** Jellyfin's CSP may block external `@import` on some server configurations. If the theme does not load, use Method 1.

---

## Customisation

All design tokens live at the top of `theme.css` inside `:root { … }`. Override any variable by appending your own rules after the import.

| Variable | Default | Purpose |
|----------|---------|---------|
| `--lm-gold` | `199, 148, 45` | Cinema gold accent (R G B) |
| `--lm-bg` | `9, 7, 5` | Page background |
| `--lm-glass-tint` | `18, 14, 9` | Glass panel tint |
| `--lm-cream` | `245, 237, 216` | Primary text colour |
| `--lm-radius` | `8px` | Card corner radius |
| `--lm-radius-lg` | `14px` | Panel corner radius |

**Example — silver accent instead of gold:**
```css
@import url('https://raw.githubusercontent.com/Fayzkr/fayflix-lumiere/master/theme.css');

:root {
    --lm-gold: 192, 192, 200;
    --lm-gold-bright: 220, 220, 230;
    --lm-gold-dim: 130, 130, 140;
}
```

---

## Compatibility

- Jellyfin **10.9+** (tested on 10.9 and 10.10)
- All modern browsers (Chrome, Firefox, Safari, Edge)
- Desktop and mobile layouts

---

## Related

- [Fayflix Apple](https://github.com/Fayzkr/fayflix-apple) — pure black, Apple Blue, SF Pro
- [Fayflix Hybrid](https://github.com/Fayzkr/fayflix-hybrid) — charcoal dark with Apple polish
