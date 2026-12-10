# Emergency Session webview (AstroLokal Experts)

Static page, no build step. One `index.html` + one text file per language in `lang/`.

## Banner URLs (replace the base URL with your GitHub Pages URL)

| Language | URL |
|---|---|
| Hinglish | `https://<org>.github.io/<repo>/?lang=hi` |
| Tanglish | `https://<org>.github.io/<repo>/?lang=ta` |
| Tenglish | `https://<org>.github.io/<repo>/?lang=te` |
| Malayalam + English | `https://<org>.github.io/<repo>/?lang=ml` |
| Marathi + English | `https://<org>.github.io/<repo>/?lang=mr` |
| Bengali + English | `https://<org>.github.io/<repo>/?lang=bn` |
| English | `https://<org>.github.io/<repo>/?lang=en` |

A missing or unknown `lang` falls back to Hinglish (`hi`).
Add `&preview=1` to any URL to show a language switcher at the bottom (for review only, not for the banner).

## Publish with GitHub Pages
1. Create a repo and push these files to the root of the `main` branch.
2. Repo Settings, then Pages, then Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`.
3. Wait a few minutes for the URL to appear. Later pushes take a few minutes to go live.
4. Note: on GitHub's free plan the Pages site is public.

## Edit text
Change only the files in `lang/`. Keys are the same in every file. `<em>...</em>` marks the highlighted words.

## Add a language
Add `lang/xx.json`, then add `xx` to `LANGS` (and `FONTS` if it needs a non-Latin font) in the script at the bottom of `index.html`.

## App hook
The back arrow calls `window.AndroidBridge.close()` if present, else `history.back()`. Replace with your app's real close call.
