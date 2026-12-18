# fbckjv.github.io — the fbckjv.app front door

This is the FBCKJV organization's root GitHub Pages site. Its `CNAME` is **fbckjv.app**, so every other FBCKJV repo with Pages turned on is served under it: `fbckjv.app/KJVBible/`, `fbckjv.app/Hymns/`, `fbckjv.app/JagsHouseofWews/`, `fbckjv.app/SoulWinning/`, and so on. (Prayer has its own subdomain, prayer.fbckjv.app.)

## What's here
| File | What it does |
|---|---|
| `CNAME` | `fbckjv.app`. **Don't change it**; it moves every app at once |
| `index.html` | Sends `fbckjv.app/` to `/KJVBible/`, keeping `?query` and `#hash` (shared verse links like `fbckjv.app/#John+3:16` depend on this) |
| `404.html` | GitHub Pages paths are case-sensitive: sends `/kjvbible/…` in any case to `/KJVBible/…`; otherwise a plain "not found" with a link to the Bible |
| `kjvbible/index.html` | Lower-case path redirect to `/KJVBible/` |
| `OneSignalSDKWorker.js`, `OneSignalSDKUpdaterWorker.js` | OneSignal's push workers at the domain root. **Leave them in place**; push for the Bible app depends on them |

## Rules
- Small and boring on purpose. No app code here.
- Any change can break every link into every app. Before changing a redirect, list which public links it affects (shared verse links, `?song=` / `?psalm=` links, QR codes, links in printed material) and confirm they still land.
- Renaming or moving any FBCKJV repo changes its fbckjv.app path. Add a redirect here (in `404.html`) if one ever moves.
