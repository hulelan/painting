# Language (no toggle)

The viewer has no language control. The panel is always pictograms (`body.icons`, `ui === 'ico'`); `#lang` no longer exists. `lang` (`en` unless `localStorage.ccp_lang === 'zh'`, which the cabinet writes) only decides the words pictures cannot replace: tooltips, toasts, the colophon editor. The header title always carries both languages: `#title .zh` is the Chinese name, `#title .sub` is `English title · 王希孟 Wang Ximeng · 北宋 Northern Song`. `document.title` is `千里江山图 · A Thousand Li of Rivers and Mountains`.

## Checks

- `document.querySelector('#lang') === null`; `body.classList.contains('icons')` true.
- `#title .sub` contains both `Wang Ximeng` and `王希孟` whatever `ccp_lang` holds.
- With `localStorage.ccp_lang = 'zh'` and a reload, `#back` aria-label is `画匣`; otherwise `The Case`.
