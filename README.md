# Sudoku – No Ads! — support & privacy

Public host for the two pages App Store Connect requires:

- <https://benjamin-mogensen.github.io/sudoku-site/support.html>
- <https://benjamin-mogensen.github.io/sudoku-site/privacy.html>

Static site, no build step and no frameworks, served by GitHub Pages from `main` at `/`.
Every page is self-contained: inline CSS and system fonts only, with no scripts, analytics, cookies,
external fonts, CDNs or third-party requests of any kind.

Source of truth for the wording lives in the private
[`SudokuNoAds`](https://github.com/benjamin-mogensen/SudokuNoAds) repo:
`Publish/Privacy/PrivacyPolicy.md` (policy), `Publish/Metadata/AppStoreConnect.md` (listing copy) and
`Publish/Metadata/AppPrivacyAnswers.md` (privacy answers). `Publish/Web/` there holds readable copies
of `index.html` and `support.html` — this repository is authoritative, so refresh those copies after
changing a page here. Update this site whenever the app's behaviour or policy changes, and keep the
App Store privacy answers in step with it.

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page: app icon, description, screenshots, links to Support and Privacy |
| `support.html` | App Store "Support URL" — contact route and FAQ |
| `privacy.html` | App Store "Privacy Policy URL" — the policy from `docs/privacy-policy.md` |
| `images/icon.png` | 512×512 app icon, downscaled from `Publish/CreativeAssets/final/sudoku_icon_1024.png` |
| `images/01-game.png` | Screenshot: puzzle in progress with the Notes, Hint, Erase, Undo and Redo toolbar (900 px wide, from `Publish/Screenshots/iphone-6.3/`) |
| `images/02-home.png` | Screenshot: home with the five tiers, Start and today's daily puzzle card |
| `images/04-records.png` | Screenshot: records with the daily streak block above the per-tier rows |

The numbers match the game repo's screenshot set, which has six shots; the site shows three, so `03`
and `05`–`06` are absent here on purpose. The pages describe 1.2 — teaching hints, smart notes and the
daily puzzle — and the policy lists the five local save files that version writes.

## Known gaps

- **Support address.** `ben.ryder.mogensen@icloud.com` is published as a `mailto:` link on
  `support.html` and in the Contact section of `privacy.html`. If the address changes, update those
  two pages and the copy in the app repo (`Publish/Privacy/PrivacyPolicy.md` / `.html`).
- **App Store link — done.** The app is live at
  <https://apps.apple.com/app/id6842625247> (App Store ID `6842625247`), and `index.html` links the
  listing with a plain text button. Apple's badge artwork can replace it whenever it is downloaded
  from Apple's marketing resources; do not redraw the badge.

## Deploying

```bash
git add -A && git commit -m "doc: update support page"
git push
```

GitHub Pages rebuilds automatically from `main`.

## Refreshing the artwork

Screenshots and the icon come from the game repo. After regenerating them there, downscale for the
web (max 900 px wide for screenshots) and keep PNG:

```bash
python3 - <<'PY'
from PIL import Image
import os
src = "../SudokuNoAds"
out = "images"
icon = Image.open(f"{src}/Publish/CreativeAssets/final/sudoku_icon_1024.png").convert("RGB")
icon.resize((512, 512), Image.LANCZOS).save(f"{out}/icon.png", "PNG", optimize=True)
for name in ("01-game", "02-home", "04-records"):
    im = Image.open(f"{src}/Publish/Screenshots/iphone-6.3/iphone-6.3_{name}.png").convert("RGB")
    w, h = im.size
    im.resize((900, round(h * 900 / w)), Image.LANCZOS).save(f"{out}/{name}.png", "PNG", optimize=True)
PY
```
