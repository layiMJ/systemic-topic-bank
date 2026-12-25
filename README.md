# systemic-topic-bank
 Systemic Pharmacology Quiz
Ready-to-upload Progressive Web App (PWA) package for GitHub Pages.
## Files included
- `index.html` — Your quiz (`CNS-pharmacology-quiz-p9nhtf.html`) renamed so GitHub Pages serves it automatically, with the manifest, icon links, theme color, and service worker registration added.
- `manifest.json` — Web app manifest using relative paths (`./`) so it works on both root domains and GitHub Pages project URLs (`https://<username>.github.io/<repo>/`).
- `sw.js` — Service worker for offline use and app installation.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `icon.svg` — App icons matching the quiz's `#8a1538` color theme.
## How to upload to GitHub & deploy
1. Create a new repository on GitHub (public is required for free GitHub Pages).
2. Click **Add file → Upload files**.
3. Upload **all files directly into the root** of the repository (no subfolders required).
4. Click **Commit changes**.
5. Go to **Settings → Pages**.
6. Under **Build and deployment → Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
7. After about a minute, open `https://<your-username>.github.io/<your-repo-name>/` — you can then install it to your phone or desktop home screen and use it offline.
## Updating the quiz later
If you replace `index.html` with a newer version, bump `CACHE_NAME` in `sw.js` (for example, `'pharm-quiz-v2'`) so installed apps refresh their cached copy.
