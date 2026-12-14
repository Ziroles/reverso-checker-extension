# Reverso Checker (unofficial)

A Manifest V3 extension for Chrome, Edge and Brave. It underlines spelling, grammar and punctuation mistakes in text fields, much like LanguageTool, using Reverso's online checker.

This is a personal project with no link to Reverso. Read [Limitations and privacy](#limitations-and-privacy) before you use it. The interface (popup, options, cards, side panel) is in French, so button names below are given in French with a translation.

## Install

1. Get the extension folder (unzip it if needed).
2. Open `chrome://extensions` (or `edge://extensions`, `brave://extensions`).
3. Turn on Developer mode (top right).
4. Click "Load unpacked" and pick the folder.
5. Reload tabs that were already open. The script only runs in pages loaded after the install.

After you change the code, click the extension's reload button in `chrome://extensions`, then reload the page you are testing.

## Permissions

| Permission | Used for |
|------------|----------|
| `storage` | Saving settings |
| `activeTab` | Acting on the current site from the popup |
| `identity` | Google sign-in for Google Docs |
| `sidePanel` | The Google Docs side panel |
| `orthographe.reverso.net` | The checker API |
| `docs.googleapis.com`, `docs.google.com` | Google Docs support |

The content script runs on every `http` and `https` page, in all frames.

## Usage

Click in a text field and type. The text is checked after a short pause in typing (900 ms by default). Mistakes get a wavy underline:

| Color  | Category    |
|--------|-------------|
| Red    | Spelling    |
| Blue   | Grammar     |
| Yellow | Punctuation |

Click an underlined word, or move the cursor onto it with the arrow keys, to open its card. "Corriger" (correct) applies the main suggestion, and the alternatives below it apply a different one. "Pourquoi ?" (why) shows Reverso's explanation. "Ignorer" (ignore) hides the mistake until the page is reloaded. "Ajouter au dictionnaire" (add to dictionary) ignores it for good, but only works for single words.

A badge in the bottom-right corner of the field shows the status:

| Badge      | Meaning                                   |
|------------|-------------------------------------------|
| Green ✓    | No mistakes                               |
| Red number | Number of mistakes. Click to see the list |
| Grey …     | Check in progress                         |
| Yellow !   | Error (hover for details)                 |

In that list, clicking a line applies its first suggestion, and "Tout corriger" (fix all) applies every first suggestion. When the field has more than one category of mistake, the list also shows "Orthographe (n)", "Grammaire (n)" and "Ponctuation (n)" buttons that fix one category only.

After a fix, the other underlines stay put. Only the edited sentence is checked again, and its underlines update when the response arrives.

## Keyboard shortcuts

These work while the cursor is in a checked field.

| Shortcut          | Action                                     |
|-------------------|--------------------------------------------|
| `Alt+Enter`       | Apply the main suggestion of the open card |
| `Alt+Shift+Enter` | Fix everything in the field                |
| `Alt+Shift+O`     | Fix spelling only (French *orthographe*)   |
| `Alt+Shift+G`     | Fix grammar only                           |
| `Alt+Shift+P`     | Fix punctuation only                       |
| `Esc`             | Close the card or list                     |

Letters are read by physical key position (`KeyboardEvent.code`), so `O`, `G` and `P` sit in the same place on AZERTY and QWERTY keyboards.

## Settings

The popup (toolbar icon) turns checking on or off everywhere and sets the default mode. "Actif" checks every site except those on the blocklist. "Inactif" checks no site except those on the allowlist. The popup can also turn the current site on or off, which adds it to or removes it from the current mode's list, and it sets the language to Auto, FR or EN.

The options page opens from the "Dictionnaire et options" link in the popup. It holds:

| Setting | Details |
|---------|---------|
| Default language | Auto-detection picks French when unsure |
| Delay before checking | 300 to 5000 ms. Longer means fewer requests |
| Personal dictionary | One word per line |
| Default mode and site lists | One domain per line. `example.com` matches that domain only, `*.example.com` also matches its subdomains. Both lists are kept when you switch modes |
| Diagnostics | Reverso's last raw response and cache stats |

Settings are stored in `chrome.storage.sync`, so they follow your browser account.

## Supported fields and editors

For `<textarea>`, `<input type="text">` and `<input type="search">`, a transparent overlay copies the text on top of the field and draws the underlines.

For `contenteditable` areas (Discord, Gmail, Messenger, Notion, ChatGPT and others), underlines use the CSS Custom Highlight API and do not touch the page's DOM. A `MutationObserver` redraws them when the editor re-renders.

Rich editors such as Slate, Lexical, Draft and ProseMirror often block plain edits. To apply a fix there, the extension first sends a `beforeinput` event with the exact range to replace (`targetRanges`). If that fails it tries `document.execCommand('insertText')`, then a simulated paste. As a last resort it selects the mistake and copies the fix to the clipboard, and you press `Ctrl+V`.

The extension skips password, email, phone, address and one-time code fields, read-only fields, and fields marked `spellcheck="false"`.

## Google Docs

Google Docs draws text in a `<canvas>`, so the normal checker can't see it. Docs gets its own path. After you sign in with Google, the extension reads and edits the document through the official Google Docs API (`documents.get`, `documents.batchUpdate`). A side panel lists the mistakes with their context, with suggestions, "Tout corriger", a category filter, "Ignorer" and "Ajouter au dictionnaire". Underlines are also drawn over the canvas, and clicking one opens a correction card.

The underlines depend on a hack. `gdocs-main.js` asks Docs for its "annotated canvas" mode (text mirrored as SVG) by posing as an extension that Google allows. Google could remove this mode at any time. If it does, only the underlines break and the side panel keeps working. To check that the mode is on, run `document.querySelectorAll('rect[aria-label]').length` in the console of the Docs page. It should be greater than 0.

Google Docs support works in Chrome only, because Edge and Brave lack `chrome.identity.getAuthToken`.

### One-time setup (about 10 minutes)

1. Load the extension (see [Install](#install)) and copy its ID from `chrome://extensions`.
2. Create a project at <https://console.cloud.google.com>.
3. In APIs & Services > Library, enable the Google Docs API.
4. Set up the OAuth consent screen (Google Auth Platform). Choose type External, with any app name and email. Under Audience > Test users, add your own Gmail address. Under Data access, add the scope `https://www.googleapis.com/auth/documents`.
5. Go to Credentials > Create credentials > OAuth client ID. Pick the application type Chrome Extension and set Item ID to the ID from step 1.
6. In `manifest.json`, replace `REMPLACER_PAR_VOTRE_CLIENT_ID.apps.googleusercontent.com` in `oauth2.client_id` with your client ID (`….apps.googleusercontent.com`).
7. Reload the extension and the Docs page.

An unpacked extension's ID depends on its folder path. If you move the folder, the ID changes and you have to redo step 5.

### Using it

Open a document, click the extension icon, then "Panneau" (panel). The first time, click "Se connecter et vérifier" (sign in and check) and allow access to your documents. Google will warn that the app is unverified, which is normal for a project in test mode. Click Continue.

From then on, checks run by themselves a few seconds after you stop typing. The extension polls the document revision every 5 s and only checks again when it has changed.

The document is split into 6000-character batches that go to Reverso one after another. A per-sentence cache skips unchanged text, so only the first check of a large document is slow. On HTTP 429 the extension waits and retries.

Before each fix, the extension reads the document again. It finds the mistake at its position or, if the text has moved, by its context. The edit is sent with `requiredRevisionId`, so if someone else edits the document at the same moment, the edit is rejected and retried once.

Only the body of the visible tab (`?tab=`) is checked. Headers, footers, footnotes and tables of contents are skipped. A mistake that spans an image or a paragraph break is reported but not fixed automatically.

The `documents` scope gives the extension read and write access to all your Google Docs. The token stays in Chrome and is only used for calls to `docs.googleapis.com`. The document text is sent to Reverso, as with any other field.

## How it works

```
content.js  (every page)                     background.js  (service worker)
──────────────────────────                   ───────────────────────────────
finds the active field          ──message──▶ splits text into sentences
underlines, cards, shortcuts                 per-sentence cache (800 max)
shifts mistakes while typing    ◀─response── only sends changed sentences
                                             to orthographe.reverso.net
```

Only new or changed sentences go to the API, in requests of up to 3000 characters. The rest come from the cache. Identical requests in flight are merged, and at most 2 run at once. On HTTP 429 or 5xx the extension backs off exponentially (up to 60 s) and retries.

While waiting for a response, mistakes before or after the edited area are shifted and mistakes that overlap it are removed. Auto language detection counts French and English function words and accents. A single check is limited to 10,000 characters.

| File            | Role                                                    |
|-----------------|---------------------------------------------------------|
| `manifest.json` | MV3 manifest, permissions                               |
| `background.js` | API calls, splitting, cache, queue                      |
| `common.js`     | Default settings, site rules, language (shared)         |
| `gdocs-bg.js`   | Google Docs: OAuth, Docs API, checking, fixes           |
| `gdocs-main.js` | Google Docs: turns on the annotated canvas (page world) |
| `gdocs.js`      | Google Docs: in-page underlines and card                |
| `sidepanel.*`   | Google Docs side panel                                  |
| `content.js`    | Field detection, underlines, card, list, shortcuts      |
| `content.css`   | Underline colors for `contenteditable`                  |
| `popup.*`       | Toolbar popup                                           |
| `options.*`     | Options page and diagnostics                            |

Under Node, `background.js` exports `check`, `splitChunks`, `normalizeRange` and `mapCorrections`, so you can test them outside the browser:

```sh
node -e "const b = require('./background.js'); console.log(b.splitChunks('Bonjour. Ça va ?'))"
```

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| Nothing is underlined | Reload the page after installing or updating. Check in the popup that the site is on. In "Inactif" mode the site has to be on the allowlist. |
| Yellow `!` badge | Hover to read the error. "Trop de requêtes" (too many requests) means the extension is pausing and will retry. "Extension rechargée" (extension reloaded) means you need to reload the page. |
| A mistake isn't caught | Look at the Diagnostics section of the options page to see what Reverso returned. |
| A fix doesn't apply | The site blocks the edit. The fix is in your clipboard, so press `Ctrl+V`. |
| Wrong language | Force FR or EN in the popup. |

## Limitations and privacy

The extension calls `https://orthographe.reverso.net/api/v1/Spelling`, the private API behind Reverso's website. Reverso can change, limit or block it at any time, and using it outside their site may break their terms of use. Keep it to personal use.

Text you type in checked fields goes to Reverso's servers. Turn the extension off on sensitive sites (work chat, banking, health) from the popup or the options page.

Only French and English are supported (`fra` / `eng`).
