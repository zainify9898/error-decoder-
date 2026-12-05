# Error Decoder

Paste a cryptic error, get a plain-English fix.

Error Decoder is a single-page web app for developers — especially beginners. Paste a Python traceback or a JavaScript console error and it tells you: the error's name, what it means in simple words, why it usually happens, step-by-step fix, and a before / after code example.

No sign-up. No server. Nothing you paste ever leaves your browser.

## Features

- **Paste & decode** — big textarea, one Decode button (or `Ctrl` + `Enter`)
- **23-error knowledge base** — pattern matching picks the right error card, with a helpful fallback when nothing matches
- **Plain-English explanations** — what it means, why it happens, how to fix (numbered steps)
- **Before / after code** — see the broken code next to the fixed version
- **Copy fix button** — copies the explanation + fix + fixed code to the clipboard
- **6 sample errors** — one click loads a real traceback / console error and decodes it
- **Supported-errors list** — rendered from the same knowledge base, so it never goes out of sync
- **"How to read any error" guide** — read the last line first, name first, file + line, search name + message
- **100% client-side** — vanilla HTML, CSS and JavaScript. No frameworks, no tracking, no API keys

## How to use

1. Open `index.html` in any browser (double-click it — no build step, no server needed).
2. Paste your full error or traceback into the box.
3. Press **Decode error** (or `Ctrl` + `Enter`).
4. Read the fix, copy it, apply it to your code.

Or tap one of the sample chips to see it work instantly.

## Supported errors

### Python (13)

| Error | In short |
|---|---|
| NameError | A name was used that was never defined (often a typo) |
| TypeError | A value was used in a way its type does not allow |
| IndexError | List position does not exist (lists start at 0) |
| KeyError | Dictionary does not contain that key |
| ModuleNotFoundError / ImportError | Library is not installed for the Python you are running |
| IndentationError | Spaces / tabs are inconsistent |
| SyntaxError | Code is written in a way Python cannot parse |
| ZeroDivisionError | Divided by zero |
| AttributeError | Object has no such method / property (often `None`) |
| ValueError | Right type, wrong content (e.g. `int("abc")`) |
| FileNotFoundError | File name or folder path is wrong |
| RecursionError | A function calls itself forever (no working stop condition) |
| UnboundLocalError | Local variable used before it gets a value in the function |

### JavaScript (10)

| Error | In short |
|---|---|
| TypeError: Cannot read properties of undefined / null | Read `.something` from a value that was never set |
| ReferenceError: is not defined | Variable was never declared (or is out of scope) |
| SyntaxError: Unexpected token | A character appears where it should not (often bad JSON) |
| RangeError: Maximum call stack size exceeded | A function calls itself forever |
| TypeError: is not a function | Called something that is not a function |
| TypeError: Cannot set properties of null / undefined | Set a property on an element that does not exist on the page |
| SyntaxError: Unexpected identifier | A word appears where it should not (often a missing comma) |
| TypeError: Failed to fetch | The network request could not reach the server at all |
| ReferenceError: Cannot access before initialization | `let` / `const` used before its declaration (temporal dead zone) |
| TypeError: undefined is not an object (Safari) | Safari's wording for "cannot read properties of undefined" |

If an error is not recognised, the app shows a fallback card that teaches how to read any traceback instead of showing a blank result.

## How detection works

Each error has a list of match patterns (regular expressions). The pasted text is scored against every entry; the entry with the most matches wins. Specific errors are checked before generic ones, so `TypeError: Failed to fetch` matches the fetch card, not the generic Python `TypeError` card. Language is auto-detected from the text (`Traceback` / `.py` → Python; `Uncaught` / `at … (file.js:line:col)` / `.js` → JavaScript).

## Tech

- Vanilla HTML, CSS and JavaScript — one self-contained `index.html`, no build step
- Google Fonts only (Space Grotesk for headings, Inter for body, JetBrains Mono for code) with `display=swap` + preconnect — the only external request; the app works offline without it (falls back to system fonts)
- No images, no frameworks, no libraries

## Design

Void-black theme: `#000000` background, `#111111` panels, electric blue `#0099FF` as the only saturated accent. Mobile-first and fully responsive — single column with thumb-friendly buttons on phones, two-column input / result layout on desktop.

## Live demo

https://zainify9898.github.io/error-decoder/

(Vercel link to be added after deployment.)

## License

MIT — free to use, copy and change.
