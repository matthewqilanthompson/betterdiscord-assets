# betterdiscord-assets

My personal BetterDiscord workspace: themes, plugins and the visual assets they use. It is public so
theme CSS can load images and animated backgrounds from stable raw GitHub URLs (`@import url(...)`,
`background-image`). It is a hobby project, not maintained for other users.

## Contents

- **`archive/`** — earlier theme and plugin versions, including the Solo Leveling theme assets
  (animated backgrounds such as `SLEndingBest-loop.mp4` / `.webp` / `.gif`, banners, masks, SVGs).
  ⚠️ Files here are loaded by URL from live CSS, so their paths are kept stable.
- **`undertale/`** — the [Undertale theme](undertale/themes/Undertale.theme.css), its plugins and assets.
- **`src/`, `plugins/`** — BetterDiscord plugin source.
- **`scripts/`, `tests/`** — build, sync and test tooling (`sync-to-betterdiscord.sh` copies builds into BetterDiscord).
- **`assets/`** — standalone images (for example `igris/Igris.svg`).
- **`docs/`** — design notes, audits and plans written while building the plugins. The March 2026 reports cover [plugin performance](docs/audits/PERFORMANCE_AUDIT.md) and [typing lag](docs/audits/TYPING_LAG_AUDIT.md).

## Using an asset

Link to the raw GitHub URL of the file:

```
https://raw.githubusercontent.com/matthewqilanthompson/betterdiscord-assets/main/<path-to-file>
```
