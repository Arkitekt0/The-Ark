# The Ark

Central landing page establishing a clear visual and structural boundary across three independent ventures by Ronald Hernandez Jr.:

1. **Arkitekt Creations & Data Journalism** — Independent explanatory journalism, public-records reporting, and multimedia storytelling adhering to AP Style and the SPJ Code of Ethics ([Arkitekt Creations Blog](https://arkitektcreations.blog) · [Ark News](https://arkitekt0.github.io/ArkNews/)).
2. **Ronald Hernandez Jr. Consultancy (Arkitekt Consulting)** — Strategic communication, technical workflows, C++20/software architecture, and advisory services walled off from editorial operations.
3. **mPaKt Gaming** — Indie game development built from scratch in ISO C++20 and raylib 6.2 (*Dungeon2D*, *Terminal Dungeon Crawler*) alongside gaming media ([mPaKt Gaming](https://arkitekt0.github.io/mPaKtGaming/)).

## Project Structure

```text
the-ark-hub/
├── index.html                   # Semantic HTML5 landing page (CSP-hardened, royalty-free, zero JS)
├── README.md                    # Site structure and GitHub Pages deployment guide
└── assets/
    ├── css/
    │   └── styles.css           # External CSS3 stylesheet (responsive CSS Grid, WCAG contrast)
    └── img/
        ├── bg-ark-tech.png      # Royalty-free hero background image
        ├── logo-ark.svg         # Masthead logo (replace with Illustrator SVG)
        ├── logo-arkitekt.svg    # Pillar 1 logo (replace with Illustrator SVG)
        ├── logo-consultancy.svg # Pillar 2 logo (replace with Illustrator SVG)
        └── logo-mpakt.svg       # Pillar 3 logo (replace with Illustrator SVG)
```

## Opening in Adobe Dreamweaver 2027

1. Extract `the-ark-hub.zip` into a clean local folder outside OneDrive/Downloads (for example, `C:\Projects\the-ark-hub\`).
2. In Dreamweaver 2027, go to **Site → New Site…**, set **Local Site Folder** to `C:\Projects\the-ark-hub\`, and click **Save**.
3. Open `index.html` from the **Files** panel (`F8`) and switch to **Live View**.
4. Overwrite the four placeholder SVGs inside `assets/img/` with your Adobe Illustrator exports and update `consulting@example.com` and the portfolio line inside `#consultancy-inquiry`.

## Deploying to GitHub Pages

1. Commit and push the extracted folder to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: The Ark landing page"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
