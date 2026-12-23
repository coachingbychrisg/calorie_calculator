# Fat loss calorie calculator

A single-file calculator (Mifflin-St Jeor) with a daily fat loss calorie range (from 200 below the target up to the target), an upper limit for when life gets too much (maintenance minus 300) and a daily protein range.

## Put it live with GitHub Pages

1. Create a new public repository on GitHub (for example `calorie-calculator`).
2. Upload `index.html` (and this README if you like) to the repository root.
3. Go to Settings > Pages.
4. Under "Build and deployment", set Source to "Deploy from a branch", choose `main` and `/ (root)`, then Save.
5. After a minute or two your page is live at `https://YOUR-USERNAME.github.io/calorie-calculator/`.

## Notes

- No build step, no dependencies. The only external request is the Poppins font from Google Fonts. If it fails to load, the page falls back to the system font.
- To use your own domain, add it under Settings > Pages > Custom domain.
- Colours are CSS variables at the top of the `<style>` block (`--accent` is the green).
