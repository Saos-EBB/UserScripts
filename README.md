🇬🇧 English · [🇩🇪 Deutsch](README.de.md)

# UserScripts

Dependency-free [ScriptCat](https://scriptcat.org/) userscripts that fix the annoying parts of streaming-site UIs: fullscreen that survives episode changes, a text-tree view of the whole site, a local watch list and a sleep timer.

| Script | Site | In short |
|--------|------|----------|
| `JoynScriptV1.0.0.js` | joyn.de | persistent fullscreen, "My series" list, tree view, sleep timer |
| `RTLPlusScriptV1.0.0.js` | plus.rtl.de | same core as JoynScript |
| `YouTubeScriptV1.0.0.js` | youtube.com | YouTube as a text tree, own list, sleep timer |

## The short version

- **Why:** Streaming sites rebuild their player on every episode change, which silently kills fullscreen, and they have no usable watch list of my own. I also wanted a sleep timer for falling asleep while watching, which remembers where I started.
- **What I built:** Three plain-JavaScript userscripts with no `@require`. Joyn and RTL+ share one core, only the `SITE` block differs. The scripts keep a local watch history, render the site as a git-log-style tree and run a sleep timer that remembers the starting point.
- **The hard part:** Fullscreen. The player calls `requestFullscreen()` on a container that React replaces on every episode change, so the browser drops fullscreen. Selectors are useless because class names change with each deploy. The fix hooks `requestFullscreen`/`exitFullscreen` in the page context, moves fullscreen to `<html>`, and finds the player via the largest `<video>` element.
- **Next:** Joyn and RTL+ are about 99 % the same code; a shared build step would remove the duplication.

Built with Claude Code as a helper. I decide, review and test.

## Features

- **Persistent fullscreen** (Joyn, RTL+): the player's fullscreen button works as usual, but the fullscreen state moves to `<html>` and a CSS theater mode is reapplied after episode changes. `T` toggles theater mode.
- **"My series"** (star button or `/`): anything you watch longer than 20 s (videos over 5 min) is stored locally with last episode and progress bar, pinnable, with instant filtering.
- **Tree view** (`Ctrl+K`): the whole site as a text tree, series expand down to season and episode, with seen / in-progress marks. Fully keyboard-driven, hide filters (sport, news, kids, ...), background themes, sidebar mode.
- **Sleep timer** (`Z`): 15 / 30 / 45 / 60 / 90 min or "end of this episode", then pause and redirect to `about:blank`. The start point (episode + time) is stored so you can resume exactly there.
- **YouTubeScript:** same tree and timer for YouTube; theater mode, fullscreen and `/` stay native.

## Tech stack

Vanilla JavaScript (ES2020+), ScriptCat / GM API (`GM_getValue`, `GM_setValue`, `unsafeWindow`), MutationObserver. No external libraries. Source comments are in German.

## Quick start

1. Install [ScriptCat](https://scriptcat.org/) in your browser.
2. Open a script file in this repo (raw view) and install it via ScriptCat.
3. Open the matching site. Tested on Brave.

## Key bindings (Joyn / RTL+)

| Key | Action |
|-----|--------|
| `Ctrl+K` | tree view on/off |
| `/` or star button | "My series" |
| `Z` / `Shift+Z` | cycle sleep timer / off |
| `T` | theater mode |
| `Alt+S` / `Alt+P` | tree settings / paid titles on/off |

## Credits

These scripts grew out of my first userscript, which was based on a GPL-3.0-or-later userscript by **AniPlayer** ([Greasy Fork profile](https://greasyfork.org/users/1400386)). I have since rewritten everything, but the license of that starting point stays.

## Responsible use

Comfort features for your own viewing only; the scripts change the page UI locally and do not bypass DRM, paywalls or bot protection. Not affiliated with Joyn, RTL+ or YouTube; respect their terms of service.

## License

GPL-3.0, see [LICENSE](LICENSE). Copyright (c) 2026 Saos-EBB.
