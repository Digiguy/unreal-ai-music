# HOW UNREAL IS THE REAL IMPACT OF AI ON MUSIC REALLY

Cyber-noir anime 3D parallax landing page (*Afro Samurai × Æon Flux × Ghost in the Shell*) for the **Investigative Dossier** on the state of AI in the music industry.

## Live Portals
- **01 Teaser Audio Podcast:** `https://notebooklm.link.google/FzYxd2Clc3Yt`
- **02 Visual Slide Deck Dossier:** `https://notebooklm.link.google/rBKyx0qwzGuC`
- **03 Long Form Podcast (82-Source Edition):** `https://notebooklm.link.google/AXiH9vNyDc3G`
- **04 The Video Explainer:** `https://notebooklm.link.google/Q2JWPL1vazq6`
- **05 Full Notebook Archive:** `https://notebooklm.google.com/notebook/063b8750-d4e4-4cc7-9836-8432a6e29092`
- **06 Bluesky Dispatch:** 1-click Bluesky share intent pre-loaded with the live GitHub Pages URL & custom `og-card.png`

## Flat-Root Repository Layout
```text
/
├── index.html          # Self-contained 6-portal 3D parallax landing page
├── assets/
│   ├── og-card.png     # 1200x630 Bluesky / Open Graph preview card (894.5 KB)
│   ├── og-card.jpg     # Lightweight 1200x630 JPEG fallback (156.4 KB)
│   ├── favicon.svg     # Cyber-noir anime emblem favicon
│   └── .gitkeep        # Anchor for optional local .mp3 / .pdf / .mp4 media
├── .nojekyll           # Disables Jekyll processing on GitHub Pages
├── .gitignore          # Standard macOS / iOS / editor ignores
├── llms.txt            # Machine-readable dossier summary for AI agents
└── README.md           # Deployment & portal map
```

## Updating Existing Repo via Working Copy (iOS)
Because `unreal-ai-music-flat-root.zip` has no outer wrapper folder:
1. Share `unreal-ai-music-flat-root.zip` → **Working Copy** → **Unzip to Repository** → select `unreal-ai-music` (choose **Replace** if prompted).
2. Confirm `index.html`, `.nojekyll`, and `assets/` sit directly at root `/` of `main` (remove any leftover `docs/` or nested `unreal-ai-music/` folder if you are switching back to `/ (root)`).
3. Commit all changes and push to `origin/main`.
4. Ensure **GitHub Settings → Pages** matches your publish folder (`main` / `/ (root)`).
