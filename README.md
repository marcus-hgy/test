# Portfolio Starter Site

A minimal, ready-to-deploy portfolio site with placeholder content for your projects. Dark theme, single page, no build tools required.

## Files
- `index.html` — page content and structure
- `style.css` — all styling

## How to deploy on GitHub Pages (free)

1. **Create a new repository** on GitHub.
   - If you want it at `https://<your-username>.github.io` (a root domain-style URL), name the repo exactly `<your-username>.github.io`
   - Otherwise, name it anything (e.g. `portfolio`) — it'll be hosted at `https://<your-username>.github.io/portfolio`

2. **Upload these two files** (`index.html` and `style.css`) to the repo.
   - Easiest way: on the repo page, click **Add file → Upload files**, drag both files in, then commit.

3. **Enable GitHub Pages.**
   - Go to the repo's **Settings** tab → **Pages** (left sidebar)
   - Under "Build and deployment", set **Source** to `Deploy from a branch`
   - Set **Branch** to `main` (or `master`), folder `/ (root)`
   - Click **Save**

4. **Wait ~1-2 minutes**, then refresh the Pages settings page — it'll show your live URL at the top.

## Customizing

- Swap placeholder project blocks in `index.html` (search for `PROJECT VISUAL` and `+ ADD PROJECT`) with real screenshots — just replace the `<div class="placeholder-viz">` with an `<img src="your-image.png">` tag.
- Update the GitHub/LinkedIn links in the hero section.
- Update the email link in the contact section.
- Colors and fonts are all defined as CSS variables at the top of `style.css` under `:root` — change `--accent` for a different accent color, or swap the Google Fonts links in `index.html` for different typefaces.

## Notes
- No JavaScript is used, so there's nothing to break — it's plain HTML/CSS.
- Fully responsive down to mobile.
- Respects `prefers-reduced-motion` (the spinning turbine graphic in the hero pauses for users who have that setting enabled).
