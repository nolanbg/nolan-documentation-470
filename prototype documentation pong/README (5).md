# Pong in TouchDesigner: how the loop works

A single-page explainer. No build step.

## Add your media
Put files in `assets/` using these names (or edit the paths in `index.html`):

| File | Used for |
|---|---|
| `network.png` | TouchDesigner network screenshot |
| `gameplay.mp4` + `gameplay-poster.jpg` | Gameplay video and its thumbnail |
| `collision-diagram.png` | Paddle hit diagram |
| `hand-tracking.jpg` | Hand tracking photo |

Any slot with a missing file shows a placeholder naming the file it expects.
Keep videos as H.264 `.mp4`, ideally under 25 MB each (GitHub warns at 50 MB, blocks at 100 MB).

## Publish on GitHub Pages
1. Create a repository and upload `index.html`, `README.md` and the `assets/` folder.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.
