# Cabinet (the case)

`cabinet.html` is the front door: a paper page with three shelves built from `window.PAINTINGS` — `#hand` (handscroll rows `a.row`), `#hanging` (`a.hang`) and `#album` (`a.leaf`). Every entry with a `dir` is listed; each links to `./?p=<slug>` (plus any existing query string). From the viewer, `#back` (`href="cabinet.html"`) returns to the case.

## Sub-features

- Header: `h1` reads 画匣 / 诗渊 / 赴宴 (画匣 is `aria-current`); the other two leave this origin. `#theme` is a 44 px square that toggles `data-theme` on `<html>` and stores `theme` in localStorage; with nothing stored it follows the system.
- No language toggle. Titles are `.zh` + `.en`, artist and dynasty are written in both languages, museum in English. Nothing writes `ccp_lang` any more.
- Handscroll bars (`.bar` inside `.track`) are sized from `cm` or `inches` in the register, 千里江山图 at 100 %, sorted longest first, the length in cm inside (or to the left on bars under 30 %). Hanging scroll is a vertical bar with the roller on top; album leaves are small squares; both carry `w × h cm` in `.meta`.
- Shut cells, the Poetry cell, `#lang`, `#classic` and `#feed` no longer exist. `classic.html` and `feed.html` still exist as pages.

## How to get to it (user POV)

Open `/cabinet.html` (or click `#back` from the viewer). Click a title. Use the ‹ control in the viewer corner to return.

## Driving it with control

- **Open the case**
  - Command: `.cursor/skills/verify-painting/bin/control open /cabinet.html`
  - Observable: JSON `url` ends with `/cabinet.html`; `document.title` is `画匣 · The Case`; `#hand a.row` count is 7, `#hanging a.hang` 1, `#album a.leaf` 2. Capture `cabinet-case`.

- **Open 千里江山图**
  - Command: `.cursor/skills/verify-painting/bin/control click-text 'a.row' '千里江山图'`
  - Observable: `href` contains `p=qianli`; `painting.slug` `"qianli"`. Capture `cabinet-open-qianli`.

- **Back to the case**
  - Command: `.cursor/skills/verify-painting/bin/control click '#back'`
  - Observable: path is `/cabinet.html`; `#hand` visible again. Capture `cabinet-back`.

## Gotchas

- Rows are JS-generated from the register; there is no static `<a href="index.html">`.
- Query flags on the cabinet URL are carried onto `./?p=<slug>`. `?bg=` no longer changes the cabinet's own ground; `?font=` still swaps the type stack.
- 诗渊 and 赴宴 in the header navigate **off origin**. Do not click them during a drive.
