# Amulya Gupta — Navigable 3D Portfolio Website

An interactive, camera-navigable 3D orbital portfolio built as a zero-build static site (HTML, CSS 3D transforms, inline SVG, and HTML5 Canvas).

## Files

- `index.html` — Main navigable 3D portfolio (`00 Hub → 01 About → 02 RescueAI → 03 LuxeLodging → 04 Vision`) with Dark/Light mode, orbital minimap, and 7 glassmorphic overlays (including the **real embedded PDF viewer** for your resume).
- `404.html` — Standalone custom 404 page matching the orbital dark-gallery theme.
- `AmulyaGupta_Resume.pdf` — Embedded directly inside the Resume PDF viewer panel.
- `.nojekyll` — Tells GitHub Pages to serve all files directly without Jekyll processing.

## Quick Setup (1 Minute)

1. **Keep your Resume PDF named exactly `AmulyaGupta_Resume.pdf`** (case-sensitive on GitHub Pages).
   The **Resume** button opens it inside the wide live PDF viewer panel (`<object>` + `<iframe>` fallback) with **Open Full PDF ↗** and **Download PDF ↓** buttons.

2. **Live URLs wired in:**
   - GitHub Pages URL: `https://devamulya.github.io/devAmulya/`
   - Live Demos: RescueAI, LuxeLodging, Moving Object Detection
   - Coding Profiles: LeetCode (`Amulya27`), GitHub (`devAmulya`), CodeChef (`devamulya`), Codeforces (`Amulya27`)

3. **Run locally** (important so browsers allow embedded PDF preview properly):
   ```powershell
   python -m http.server 3000
   ```
   Then open `http://localhost:3000`.

## Controls

- **Click any station** in 3D space to fly the camera straight to it
- **Drag anywhere** to freely orbit (`yaw` / `pitch`)
- **Scroll wheel** to zoom in/out
- **Bottom dock** or **Top-right orbital minimap** to jump directly between stations
- **Keyboard:** `←` / `→` cycle stations · `1`–`5` jump straight to stations · `R` reset camera · `0` / `Esc` overview (or close open overlay)
- **Theme:** Toggle Dark / Light mode in the top HUD (saved automatically in `localStorage`)
- **Accessibility:** Respects `prefers-reduced-motion`, includes a `Pause` / `Play` toggle, `inert` off-focus stations, and switches cleanly to a scrollable vertical stack below `1024px`.

## Deploy

Zero build step required — deploy this folder directly to:
- **Vercel:** Drag & drop / connect the repo with Framework Preset set to *Other*.
- **GitHub Pages:** Push these files to a repository and enable Pages from the root branch.
- **Netlify:** Drag & drop the folder directly in the Netlify dashboard.
