# 🎂 Happy Birthday — Premium 3D Website

## Flow
1. **Loading screen** → monogram breathe animation + shimmer line
2. **Page 1** → 3D layered birthday cake with 5 coloured candles, deep star field, floating 3D hearts, particle ribbon
   → Click **"Make a Wish"** button → candles blow out one by one, confetti burst, cinematic dark veil page transition
3. **Page 2** → 5 sequential emotional pop-up messages (Roman numeral counter, typewriter effect, gold corner ornaments)
   → After all 5 → **"I Love You So Much Chlo"** finale with layered gold-rose gradient title

## Design Philosophy
- **Monochromatic jewel palette** — deep purple/navy base, gold accents, rose-wine highlights (no garish neons)
- **Typographic restraint** — Playfair Display for headlines, Great Vibes for the name, Cinzel for UI labels, Cormorant Garamond for body
- **Minimal UI chrome** — border lines instead of filled buttons, gold hairlines, corner ornament details
- **Cinematic darkness** — dark veil transition instead of white flash

## Tech Stack
| Library | Role |
|---|---|
| **Three.js r160** | 3D engine — layered cake with MeshPhysical materials, star galaxy, 3D orbiting hearts, particle ribbon |
| **GSAP 3.12** | Cinematic page transitions, confetti physics, camera animations |
| **CSS3** | Glassmorphic popup cards, candle flames, finale reveal, all animations |
| **Google Fonts** | Playfair Display, Cormorant Garamond, Great Vibes, Cinzel |

## How to Run (local server required for ES modules)

### ✅ Live Server (VS Code)
1. Install **Live Server** by Ritwick Dey
2. Open the `birthday-3d` folder in VS Code
3. Right-click `index.html` → **Open with Live Server**
4. Opens at `http://127.0.0.1:5500`

### Alternative — Python
```bash
python -m http.server 8080
# visit http://localhost:8080
```

### Alternative — npx
```bash
npx serve .
# visit http://localhost:3000
```

> ⚠️ Do NOT open index.html by double-clicking — Three.js ES modules need http://, not file://

## Project Structure
```
birthday-3d/
├── index.html   ← Everything self-contained in one file
└── README.md
```
