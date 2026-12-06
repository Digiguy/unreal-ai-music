# HOW UNREAL IS THE REAL IMPACT OF AI ON MUSIC REALLY

Cyber-noir anime 3D parallax landing page (*Afro Samurai × Æon Flux × Ghost in the Shell*) for the **82-Source Investigative Dossier** on the state of AI in the music industry.

## Repository Contents
```text
unreal-ai-music/
├── index.html          # Complete self-contained 6-portal 3D parallax landing page
├── assets/
│   ├── og-card.png     # 1200x630 Bluesky / Open Graph link preview card
│   ├── og-card.jpg     # Lightweight 1200x630 JPEG fallback (<250 KB)
│   ├── favicon.svg     # Cyber-noir anime emblem favicon
│   └── .gitkeep        # Placeholder for optional local .mp3 / .pdf / .mp4 media
├── .nojekyll           # Disables Jekyll processing on GitHub Pages
├── .gitignore          # Standard macOS / iOS / editor ignores
├── llms.txt            # Machine-readable dossier summary for AI agents
└── README.md           # Deployment & asset swap guide
```

## Quick Deploy via Working Copy (iOS) → GitHub Pages
1. **Unzip** `unreal-ai-music-repo.zip` inside the Apple **Files** app to reveal the `unreal-ai-music/` folder (contains no `.git` folder so Working Copy treats it as a new repository).
2. **Import into Working Copy:** Move or copy the `unreal-ai-music` folder into **Files → Working Copy**. Working Copy automatically initializes it as a new Git repository with all files staged.
3. **Commit & Push to GitHub:** Open **Working Copy → `unreal-ai-music`**, commit all files, then tap **Remotes → Create Remote on GitHub** (name it `unreal-ai-music` under `digiguy`, set Public for free GitHub Pages) and push `main`.
4. **Enable GitHub Pages:** On GitHub, go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
5. **Live URL:** `https://digiguy.github.io/unreal-ai-music/`

## Optional Local Asset Swaps
All six portals currently point directly to your NotebookLM hub (`https://notebooklm.link.google/FzYxd2Clc3Yt`) and Bluesky share intent. To host exported media directly inside this repo, drop the exported files into `assets/` and update the `href` attributes on:
- `#portal-01-teaser` → `./assets/teaser-audio.mp3`
- `#portal-02-slides` → `./assets/slide-deck-dossier.pdf`
- `#portal-03-podcast` → `./assets/long-form-podcast.mp3`
- `#portal-04-video` → `./assets/video-explainer.mp4`

## Bluesky / Open Graph Verification
`index.html` pre-configures `og:image` and `twitter:image` to `https://digiguy.github.io/unreal-ai-music/assets/og-card.png` (`1200×630`, `image/png`, under Bluesky's 977 KB link-card ceiling). If you deploy under a different repo slug, update the two `digiguy.github.io/unreal-ai-music` URLs in `<head>` and Portal 06.
