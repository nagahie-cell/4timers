# Clock — iPhone Web App

A minimal full-screen clock app, designed for **iPhone 17 Pro in landscape mode**.  
Works as a **PWA (Progressive Web App)** — add to your Home Screen from Safari for a native feel.

**[▶ Open App](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/)**

---

## Features

- **Analog clock** — large face with second hand, Japanese era date
- **Stopwatch** — start / stop / lap / reset
- **Pomodoro timer** — configurable focus & break durations, progress bar, notifications
- **Background settings** (⚙ gear, top-left)
  - **Presets** — 8 dark gradient themes (Charcoal, Slate, Forest, Burgundy, Indigo, Dusk, Ocean, Warm)
  - **Fixed** — upload a single photo as background
  - **Slideshow** — upload multiple photos, auto-rotate at a custom interval (minutes)
  - Overlay darkness slider

---

## Deploy to GitHub Pages

### Step 1 — Create a repository

[github.com/new](https://github.com/new) → Public repository → Create

### Step 2 — Upload `index.html`

**Via browser (easiest):**
1. Open the repository → **Add file → Upload files**
2. Drop `index.html` → **Commit changes**

**Via Git:**
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cp index.html YOUR-REPO-NAME/
cd YOUR-REPO-NAME
git add index.html
git commit -m "init"
git push
```

### Step 3 — Enable GitHub Pages

**Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save**

After ~1 minute your app is live at:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

---

## Add to iPhone Home Screen (PWA)

1. Open the URL in **Safari** (Chrome won't work for PWA on iOS)
2. Rotate to **landscape**
3. Tap the **Share** button (box with arrow) → **Add to Home Screen**
4. Tap **Add**

Launching from the Home Screen icon runs the app fullscreen — no Safari toolbar, no status bar — exactly like a native app.

> **Tip:** The app is optimized for iPhone 17 Pro landscape (874 × 402 pt).  
> Safe areas around the Dynamic Island are handled automatically with `env(safe-area-inset-*)`.

---

## Files

| File | Description |
|------|-------------|
| `index.html` | Entire app — single file, no build step, no dependencies |

