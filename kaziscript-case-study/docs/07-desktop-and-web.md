# Desktop app and hosted site

[← Back to README](../README.md)

- [The desktop app](#the-desktop-app)
- [First run](#first-run)
- [Signing and updates](#signing-and-updates)
- [The hosted site](#the-hosted-site)
- [Linking the site to your computer](#linking-the-site-to-your-computer)

---

## The desktop app

The desktop app is the same production build as the browser version, loaded by Electron from its own small server on `127.0.0.1`. It is not a wrapper around a website: it serves its own files, proxies its own local models and runs routines.

- **One instance.** A second launch focuses the first. If its port is already taken, the app quits rather than load whatever is listening there.
- **A fresh launch secret** (32 random bytes) is attached to every request from the app's own windows and checked by its server. Requests without it are refused, whether they come from a website, another program or another user.
- **Locked-down renderer:** context isolation, sandboxing, no Node, no webviews, a strict CSP header, exact-origin IPC checks and a navigation guard. Details are in [Security](04-security.md).
- **Live reload onto new builds.** `npm run desktop:sync` rebuilds in place, and a running app reloads onto it. Each merge reached the desktop app within minutes.

## First run

KaziScript ships without models. First run walks through three steps:

1. **Install Ollama.** The app waits and notices when it starts.
2. **Choose the models folder.** The default, or a folder the person already uses. Models are large, so this matters.
3. **Download the first models**, suggested for this computer's memory, from a fixed list only.

**Find my models** looks for existing models and folders after one Allow, so someone who already runs local models is in within seconds. Until a local model answers, the workspace stays closed, because an AI workspace with no model is just a broken page.

## Signing and updates

- **Mac:** a Developer ID certificate, the hardened runtime and only the JIT entitlements Electron needs, then notarized and stapled. The signing and notarization secrets live in the login Keychain, never in env files or the repo. The release script is tested.
- **Updates:** over HTTPS from a public releases repo only, SHA-512 checked, and on the Mac only for a build signed by the same Developer ID. The app never restarts on its own.
- **Windows:** builds work, but signing is still to do, so auto update stays off there until it is done.

## The hosted site

kaziscript.com serves the same build from Cloudflare. A Worker runs first on every request:

- **Signed out**, a visitor gets index.html for any address, plus only the welcome screen's code and the public demo. The production build writes that allow list. Styles, fonts and the favicon are served too, and everything else answers 401: the rest of the app's code, the guidebook and every other file.
- **Paths are normalized before they are checked.** Each one is decoded up to three times, then `.` and `..`, `//`, backslashes and letter case are resolved. The allowed file is fetched by the checked path, not the requested one.
- **Sign-in** is checked by the Worker against accounts held as a secret. Passwords must be at least 12 characters. Sessions are signed HttpOnly, Secure, SameSite=Strict cookies.
- **Brute force:** a Durable Object counts every attempt before any password check, locks an address after repeated misses (each further lock doubles) and locks an account that is being guessed from many addresses.

The hosted site has no model of its own. It looks for the visitor's own Ollama (with a short guide to allowing the site's origin), or it uses the link below.

## Linking the site to your computer

People wanted the website to save to the same local folder as the desktop app, with no cloud database. Settings › Data › **Link the website** opens kaziscript.com with a one-time link:

- The secret travels in the **URL fragment**, which is never sent to a server, and the page removes it from the address bar.
- The desktop server keeps only a **SHA-256 hash** of each link (eight at most).
- `/site/*` answers only the exact `https://kaziscript.com` origin, with that bearer, from the same computer. Every other origin gets a bare 404 with no CORS headers.
- Through the link, the site can sync, run the read-only web tools (so the Scout runs on the site, from the person's own computer) and ask for cloud replies if the person enabled them. It can never set keys, read data sources or change settings.

A stolen link only works from kaziscript.com pages in a browser on that same computer.
