---
name: plasmo-extension
description: "Use when building browser extensions with Plasmo framework. Covers scaffolding, file conventions, messaging API (Message/Relay/Port), extension pages, content scripts, storage, manifest override, and build commands."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [plasmo, browser-extension, chrome-extension, messaging, popup, content-script, sidepanel]
    related_skills: [github-pr-workflow]
---

# Plasmo Extension Framework

## Overview

Plasmo is "Next.js for browser extensions" — a modern SDK that eliminates boilerplate config for Chrome/Firefox/Safari extension development. Declarative file conventions, React-first, hot reload, built-in messaging API, storage API, and TypeScript support.

## Prerequisites

```bash
# Install CLI
npm install -g plasmo
# or pnpm
pnpm add -g plasmo
```

## Project Scaffolding

```bash
# Option 1: CLI init
plasmo init my-extension

# Option 2: Manual (full control, recommended)
mkdir my-extension && cd my-extension
npm init -y
npm install plasmo @plasmohq/messaging @plasmohq/storage react react-dom typescript @types/react @types/chrome

# Note: plasmo init template sometimes includes "shadow-dom-slot-polyfill" — it does NOT exist on npm. Remove it.
```

Minimal `package.json`:

```json
{
  "name": "my-extension",
  "type": "module",
  "scripts": { "dev": "plasmo dev", "build": "plasmo build" },
  "manifest": {
    "permissions": ["storage", "scripting"],
    "host_permissions": ["https://*/*"]
  }
}
```

## File Convention Map

| File/Dir | What it creates |
|---|---|
| `popup.tsx` | Extension popup (toolbar icon click) |
| `options.tsx` | Settings page (`chrome://extensions`) |
| `newtab.tsx` | New Tab override |
| `sidepanel.tsx` | Side Panel (Chrome 114+) |
| `devtools.tsx` | DevTools extension page |
| `tabs/*.tsx` | Tab Pages (regular web pages in bundle) |
| `sandbox.ts` | Sandbox page (CSP-restricted, eval allowed) |
| `background/index.ts` | Background Service Worker |
| `content.ts` or `contents/*.ts` | Content Scripts |
| `contents/*.tsx` | Content Scripts UI (React bundled) |
| `assets/icon.png` | Extension icon (auto-resized to 16/32/48/64/128) |

### Content Script Naming

- `content.ts` — no React/frontend runtime bundled
- `content.tsx` / `.vue` / `.svelte` — React/etc. bundled

## Messaging API (`@plasmohq/messaging`)

### Pattern 1: Message Flow (One-shot Request/Response)

**Register handler** — create `background/messages/<name>.ts`:

```ts
import type { PlasmoMessaging } from "@plasmohq/messaging";

export type RequestBody = { message: string };
export type ResponseBody = { reply: string };

const handler: PlasmoMessaging.MessageHandler<RequestBody, ResponseBody> =
  async (req, res) => {
    res.send({ reply: `Pong! ${req.body.message}` });
  };

export default handler;
```

**Send from popup/content script**:

```ts
import { sendToBackground } from "@plasmohq/messaging";

const resp = await sendToBackground({
  name: "ping",  // matches background/messages/ping.ts
  body: { message: "hello" },
});
console.log(resp.reply); // "Pong! hello"
```

> ⚠️ Initial type error on `name` field is normal — run `plasmo dev` then restart TS server in editor.

### Pattern 2: Relay Flow (External Website → BGSW)

**Register relay** in a content script:

```ts
import { relayMessage } from "@plasmohq/messaging";
import type { PlasmoCSConfig } from "plasmo";

export const config: PlasmoCSConfig = { matches: ["<all_urls>"], world: "MAIN" };
relayMessage({ name: "ping" });
```

**Send from external website**:

```ts
import { sendToBackgroundViaRelay } from "@plasmohq/messaging";
const resp = await sendToBackgroundViaRelay({ name: "ping" });
```

### Pattern 3: Ports (Long-lived Connections)

**Register handler** — create `background/ports/<name>.ts`:

```ts
import type { PlasmoMessaging } from "@plasmohq/messaging";

const handler: PlasmoMessaging.PortHandler = async (req, res) => {
  const port = req.port;
  port.onMessage.addListener((msg) => {
    console.log("Received:", msg);
    port.postMessage({ echo: msg });
  });
  res.send({ message: "Port connected" });
};

export default handler;
```

**Connect from popup/tabs**:

```ts
import { getPort } from "@plasmohq/messaging/port";
const port = getPort("chat");
port.postMessage({ hello: "world" });
port.onMessage.addListener((msg) => console.log(msg));

// Or with React hook:
import { usePort } from "@plasmohq/messaging/hook";
const port = usePort("chat");
```

## Storage API (`@plasmohq/storage`)

```bash
npm install @plasmohq/storage
```

### Basic Usage

```ts
import { Storage } from "@plasmohq/storage";
const storage = new Storage({ area: "local" }); // default: "sync"

await storage.set("key", { color: "red" });  // auto JSON
const val = await storage.get("key");         // auto parsed
await storage.remove("key");
await storage.clear();
```

### React Hook

```ts
import { useStorage } from "@plasmohq/storage/hook";

const [value, setValue] = useStorage("setting-key", "default");
// Changes sync across popup, options, content scripts, BGSW
```

### Storage Watch

```ts
storage.watch({
  "serial-number": (change) => console.log(change.newValue),
  "make": (change) => console.log(change.newValue),
});
```

### Secure Storage (Encryption)

```ts
import { SecureStorage } from "@plasmohq/storage/secure";
const storage = new SecureStorage();
await storage.setPassword("master-password");
await storage.set("secret-key", "encrypted-value");
```

## Side Panel Configuration

Plasmo auto-registers `sidepanel.tsx` in manifest. To open side panel on icon click:

```ts
// background/index.ts
chrome.action.onClicked.addListener((tab) => {
  chrome.sidePanel.open({ windowId: tab.windowId });
});
```

No `sidePanel` permission needed in manifest — BGSW has implicit access.

## Extension Pages Quick Reference

### Popup

```tsx
// popup.tsx
export default function Popup() {
  return <div>Hello Popup</div>;
}
```

### Options

```tsx
// options.tsx
export default function Options() {
  return <div>Settings Page</div>;
}
```

### Tab Pages

```tsx
// tabs/delta-flyer.tsx
function DeltaFlyerPage() { return <div>Custom tab page</div>; }
export default DeltaFlyerPage;
// URL: chrome-extension://<id>/tabs/delta-flyer.html
```

### Sandbox

```ts
// sandbox.ts
export const life = 42;
window.addEventListener("message", async function (event) {
  event.source.postMessage(eval(event.data), event.origin);
});
// URL: chrome-extension://<id>/sandbox.html
```

## Content Scripts

```ts
// content.ts
export {}; // required if no exports
console.log("Content script loaded");

// With config
import type { PlasmoCSConfig } from "plasmo";
export const config: PlasmoCSConfig = {
  matches: ["https://example.com/*"],
  all_frames: true,
  world: "MAIN", // inject into page's JS context
};
```

### Injecting into Main World

```ts
export const config: PlasmoCSConfig = { matches: ["<all_urls>"], world: "MAIN" };
```

### Importing Assets

```ts
import imgUrl from "url:./icon.png";       // resolved to extension URL
import dataUrl from "data-text:./file.txt"; // embedded as data URI
```

## Environment Variables

```bash
# .env
PLASMO_PUBLIC_API_KEY=abc123
PRIVATE_KEY=xxx  # NOT injected into frontend
```

```ts
// Accessible in all files
const apiKey = process.env.PLASMO_PUBLIC_API_KEY;
// PRIVATE_KEY is undefined in extension context
```

Priority files: `.env` → `.env.development` / `.env.production` → `.env.chrome` → `.env.local`

## Manifest Override

```json
// package.json
{
  "manifest": {
    "permissions": ["storage", "scripting"],
    "host_permissions": ["https://*/*"],
    "key": "$CRX_PUBLIC_KEY"
  }
}
```

## Build Commands

```bash
plasmo dev                  # Chrome MV3 dev server (hot reload)
plasmo dev --target=firefox-mv2
plasmo build                # Production build → dist/
plasmo build --target=safari-mv3
plasmo package              # Create .zip for distribution
```

## Common Pitfalls

1. **Empty file warning** — TS treats files without imports/exports as modules. Add `export {}` to content/background scripts with no exports.
2. **Type errors on `name` field** — run `plasmo dev` first, then restart TS server in editor.
3. **Firefox storage API** — needs an Add-on ID in manifest: `"browser_specific_settings": { "gecko": { "id": "your-id@example.com" } }`
4. **Service worker idle** — BGSW sleeps after 5 min. Persist state via `@plasmohq/storage`, not variables.
5. **Manual refresh** — after adding a new extension page (popup/options/etc.), manually refresh the extension in `chrome://extensions`.
6. **Content Script in MAIN world** — loses access to Chrome extension APIs (including `@plasmohq/storage`). Use Message/Relay flow to talk to BGSW instead.
7. **`shadow-dom-slot-polyfill`** — listed in some plasmo init templates but does NOT exist on npm. Remove it from package.json.
8. **Missing `assets/icon.png`** — Plasmo requires this file for building. Create a 512x512 PNG and place it in `assets/`.

## Verification Checklist

- [ ] `package.json` has `plasmo`, `@plasmohq/messaging`, `@plasmohq/storage` dependencies
- [ ] `tsconfig.json` set to `ESNext` module resolution with `react-jsx` JSX
- [ ] `plasmo.d.ts` includes `/// <reference types="plasmo/manual" />`
- [ ] Background SW at `background/index.ts` (not `background.ts`) when using messaging
- [ ] Message handlers in `background/messages/<name>.ts` with default export
- [ ] Port handlers in `background/ports/<name>.ts` with default export
- [ ] Content scripts in `contents/` or root `content.ts`/`content.tsx`
- [ ] `export {}` on any TS file with no imports/exports
- [ ] `assets/icon.png` exists (required for build)
- [ ] `plasmo dev` starts without type errors on message `name` field
