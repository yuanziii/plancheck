# PlanCheck results page

Static site for the PlanCheck portfolio project (AI plan review of building drawings).

Live at: https://yuanziii.github.io/plancheck/

## How to update

The whole site is one self-contained file, `index.html` (images are embedded, no build step).

1. Edit `index.html` (on GitHub: open the file, click the pencil icon, commit to `main`).
2. GitHub Pages republishes automatically within about a minute. The URL stays the same.

From a terminal:

```bash
git clone https://github.com/yuanziii/plancheck.git
cd plancheck
# replace or edit index.html
git add index.html
git commit -m "Update results"
git push
```

## Contents rules

- Only the results page lives here, not the PlanCheck code or data.
- CubiCasa5k images (CC BY-NC 4.0) are limited to the examples already on the page.
- No API keys or private drawings.
