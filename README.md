# LMS Page Assistant

A Chrome extension (Manifest V3) that lets you summarize and chat with any web page using a local [LM Studio](https://lmstudio.ai) instance — no cloud, no intermediary server.

---

## Features

- **Summarize any page** — extracts clean article text via [Mozilla Readability](https://github.com/mozilla/readability), then streams a summary from LM Studio
- **Pick a page section** — click an element on the page to scope all actions to just that section
- **Saved selections** — your element pick is remembered per URL and surfaced on future visits
- **Q&A** — ask free-form questions about the page (or selected section) with Ctrl+Enter
- **Per-page model overrides** — set a different model for a specific site without touching your global default
- **Zero external dependencies at runtime** — Readability is bundled; LM Studio runs locally

---

## Setup

### 1. Prerequisites

- [Node.js](https://nodejs.org) ≥ 18
- [LM Studio](https://lmstudio.ai) running locally with the local server enabled (default: `http://localhost:1234`)
- At least one model loaded in LM Studio — **Llama 3.2 3B Instruct** is recommended (fast, good
  quality, no repetition issues). Llama 3.1 8B Instruct is a good step up if you want better
  quality on complex pages and have the VRAM.

### 2. Install dependencies & generate assets

```bash
cd lms-page-assistant
npm install       # installs @mozilla/readability
node scripts/setup.js  # copies Readability.js → lib/ and generates icons/
```

> `npm audit` will show **0 vulnerabilities** after install.

### 3. Load in Chrome

1. Navigate to `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked**
4. Select the `lms-page-assistant/` folder

The ◈ icon will appear in your toolbar.

---

## Usage

| Action                  | How                                                        |
| ----------------------- | ---------------------------------------------------------- |
| Open panel              | Click the ◈ icon in the Chrome toolbar                     |
| Summarize full page     | Click **✦ Summarize**                                      |
| Scope to a section      | Click **Pick element**, then click any element on the page |
| Clear a saved selection | Click **Clear** next to the element chip                   |
| Ask a question          | Type in the Q&A area and press **Ask** or Ctrl+Enter       |
| Stop generation         | Click **■ Stop**                                           |
| Change model            | Use the model dropdown in the panel header                 |
| Open Settings           | Click ⚙ in the panel header                                |

---

## Settings

Accessible via ⚙ in the side panel or `chrome://extensions` → Details → Extension options.

| Setting                      | Description                                                                                                      |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Server endpoint**          | LM Studio API base URL (default: `http://localhost:1234`)                                                        |
| **API key**                  | Bearer token — leave blank for local LM Studio; required when authentication is enabled or using a reverse proxy |
| **Default model**            | Used for all pages unless a per-page override is set                                                             |
| **Per-page model overrides** | View and delete models saved for individual pages                                                                |
| **Saved element selections** | View and delete remembered element picks                                                                         |

---

## Security

### Local LM Studio instance

LM Studio's local server binds to `127.0.0.1` by default, so it is not reachable from other machines.

**Web pages cannot reach LM Studio by default.** Without the `--cors` flag, LM Studio does not send
permissive CORS headers. Browsers enforce CORS on cross-origin requests — a drive-by web page
attempting `fetch('http://localhost:1234/...')` will be blocked at the preflight stage. Running
`lms server start --cors` removes this protection and should be avoided unless you are actively
developing a web application against the local server.

**Chrome extensions with localhost permissions can always reach LM Studio**, regardless of CORS,
because Chrome grants extensions with `host_permissions` the ability to bypass CORS restrictions.
This extension requires those permissions to function. Any other installed extension that declares
similar permissions could also call your local server.

**Running on a non-default port** (`lms server start --port <port>`) provides a small additional
barrier — a malicious extension would need to guess or scan for your port rather than trying the
well-known default `1234`. This is security through obscurity and not a real security control, but
it costs nothing and reduces casual exposure. Update the **Server endpoint** in Settings to match.

For stronger protection, place a reverse proxy such as Caddy in front of LM Studio with bearer
token auth — only clients that know the token can get through. See [CADDY.md](CADDY.md) for a
Windows setup guide.

> **Note:** `chrome.storage.local` is sandboxed to this extension and is not accessible to web pages.

> **Note:** `chrome.storage.local` is sandboxed to this extension and is not accessible to web pages.

---

## Updating Readability

To update to a newer Readability version:

```bash
npm update @mozilla/readability
node scripts/setup.js
npm audit             # should still show 0 vulnerabilities
```

Commit both `package-lock.json` and `lib/Readability.js`.

---

## Architecture

```
manifest.json          MV3 manifest — permissions, content scripts, side panel
background.js          Service worker — opens side panel on icon click; relays
                       content-script → side-panel messages
content.js             Injected into every page — element picker, text extraction
lib/Readability.js     Bundled Mozilla Readability (copied from node_modules)
sidepanel.{html,js,css}  Main UI — summary, Q&A, model selector
settings.{html,js,css}   Settings page — endpoint, models, overrides
scripts/setup.js       Post-install: copies Readability, generates PNG icons
```

### Message flow

```
Side panel  ──chrome.tabs.sendMessage(tabId)──►  Content script
Content script  ──chrome.runtime.sendMessage──►  Background (relayed)
Background  ──chrome.runtime.sendMessage──►  Side panel (filtered by tabId)
Side panel  ──fetch──►  LM Studio (localhost:1234)
```

### Storage schema (`chrome.storage.local`)

```jsonc
{
  "endpoint": "http://localhost:1234",
  "apiKey": "", // empty = no auth
  "defaultModel": "meta-llama/Llama-3.2-3B-Instruct",
  "models": ["meta-llama/Llama-3.2-3B-Instruct", "..."], // cached from /v1/models
  "pageSelections": {
    "https://example.com/article": {
      "selector": "article.story-body",
      "label": "article.story-body",
      "savedAt": 1716300000000,
    },
  },
  "pageModels": {
    "https://docs.example.com": "mistral",
  },
}
```
