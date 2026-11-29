# RM Creator Tools

Seven tools for making RM World videos, in one website:

| Step | Tool | Folder |
|---|---|---|
| 1 | Content Planner | `content-planner/` |
| 2 | Script Desk | `script-desk/` |
| 3 | Voice Takes (voice recorder) | `voice-recorder/` |
| 4 | BGM Studio | `bgm-studio/` |
| 5 | Scene Editor | `scene-editor/` |
| 6 | Subtitle Maker | `subtitle-maker/` |
| 7 | Thumbnail Maker | `thumbnail-maker/` |

Everything runs in the browser. Each phone keeps its own data.

## Deploy on Render (free static site)

1. Create a GitHub repository named `rm-creator-tools`.
2. Upload everything in this folder, keeping the folders (GitHub: Add file → Upload files, then drag the whole folder contents).
3. Render: New → Static Site → pick the repository. Build command: empty. Publish directory: `.`
   Or open `https://render.com/deploy?repo=https://github.com/YOUR-USERNAME/rm-creator-tools` to use `render.yaml`.

## Install on a phone

Open the onrender.com link → **Install app** on the home page (iPhone: Share → Add to Home Screen).
Voice Takes can also be installed as its own app from inside the Voice Recorder.

## Updating

Upload changed files to GitHub; Render redeploys. When you change files, bump `CACHE` in `sw.js` (and in `voice-recorder/sw.js` for Voice Takes).
