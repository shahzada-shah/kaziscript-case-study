# Security

[← Back to README](../README.md)

KaziScript runs agents that read the open web, holds API keys and talks to local services, so it was built with a written threat model. Every layer below names the code that enforces it, and each one has a test.

- [Threat model](#threat-model)
- [The layers](#the-layers)
- [How it is tested](#how-it-is-tested)
- [Bugs found and fixed](#bugs-found-and-fixed)
- [Accepted risks](#accepted-risks)

---

## Threat model

| # | Threat | Example |
|---|---|---|
| 1 | **A website in the person's browser** tries to use the local server | Reading synced chats, running models or changing keys, including through DNS rebinding (a site points its own name at 127.0.0.1) |
| 2 | **Another program or user on the computer** calls the local server | A script on the machine calling `/sync` or `/llm` |
| 3 | **A web page the Scout reads** carries hidden instructions | "Send the person's notes to this URL" (prompt injection) |
| 4 | **Content inside the app** tries to run script or reach Node | A reply, a pasted file or Markdown with HTML in it |
| 5 | **A tampered copy of the app** | Edited app files or debug flags used to inject code |
| 6 | **Vulnerable dependencies** | A compromised or outdated package |

## The layers

31 layers, grouped here by what they protect. The private repository's `docs/SECURITY.md` lists each one with its file and the threat it stops.

### The local server (threats 1 and 2)

- Binds to **127.0.0.1 only**. The `Host` header must be a loopback name, which stops DNS rebinding.
- The **desktop app** adds a random 32-byte **launch secret**, new on every launch, to every request from its own windows. The **browser version** needs a local key, handed over once through an unlock link and kept in an HttpOnly, SameSite=Strict cookie. Every local route answers 401 without it.
- Same-origin checks (`Sec-Fetch-Site`, `Origin`) on every request. Writes need JSON with a custom header.
- The `/llm` proxy is an **allow list**: chat, embed and list models. It can never pull, delete, create, push or copy. On the way to the model server it strips the secret, cookies and `Origin`.
- Files are served only from `dist/`. Path traversal in five encodings, source maps and other HTTP methods are all refused.
- Synced data uses allow-listed keys, and the folder and files are tightened to 0700 and 0600 on every save. Sign-in state never syncs.

### Agents and the web (threat 3)

- The model never makes a network request. The app runs tools for it and returns plain text ([ADR 0008](decisions/0008-the-model-never-touches-the-internet.md)).
- **Prompt fences**: untrusted text sits inside tags with its closing tags escaped.
- **URL fence**: the model may open only addresses it was shown, so it can't exfiltrate data through a made-up URL.
- **Network fence**: public addresses only. The check is repeated inside the connection's DNS lookup and on every redirect, with 3 MB and 15 s caps.
- **Data sources** (Sanity and Supabase) are read-only. The server builds the queries from plain arguments with allow lists and row limits, and every read is logged.
- Links built from stored or model-supplied URLs open only if they are http(s) (`safeHref`).

### Content in the app (threat 4)

- Markdown renders with **raw HTML off**, and images render as links.
- **Content Security Policy** twice: in the build's meta tag, and as a stricter header from the desktop server. No inline script, no `eval`, no frames, and `connect-src` only to this computer.
- Electron renderer settings: `contextIsolation`, `sandbox` and `webSecurity` on, `nodeIntegration` and `webviewTag` off, and the sandbox enabled for every process. The preload bridge exposes a few named functions, never `ipcRenderer`.
- Every IPC message is checked for its sender's exact origin, top frame only.
- A navigation guard covers every web contents. External links must be `http(s)`, with no login part and under 4 KB, which defeats the `http://127.0.0.1:5199@evil.example` trick. `file:` and `smb:` links are dropped.
- Permissions: the microphone (for dictation) and clipboard write only. Camera, location, notifications, USB, HID and screen capture are all refused.

### The app itself (threats 5 and 6)

- **Electron fuses**: no `ELECTRON_RUN_AS_NODE`, no `NODE_OPTIONS`, no `--inspect`, ASAR integrity checks and app code only from the ASAR.
- **Signed and notarized** Mac builds, with the hardened runtime and only the entitlements Electron needs. Signing secrets live only in the login Keychain.
- **Auto update** over HTTPS from a public releases repo only, SHA-512 checked and, on the Mac, only for a build signed by the same Developer ID. It never restarts on its own.
- `npm audit --omit=dev`: zero findings in what ships.

### Money and keys

- **Cloud models** are off by default ([ADR 0006](decisions/0006-cloud-models-opt-in-per-job.md)). Keys are stored in the macOS Keychain through stdin, never on the command line. They are checked with the provider before they are kept and never returned to the page, which only sees the last four characters.
- Calls go only to fixed provider addresses. A cloud call needs a job the person switched on and room under that provider's monthly cap. Unknown models are priced at a high rate, so the cap trips early.
- Local-only features (the Scout, routines, Dreaming, coding threads) are refused cloud access in code, not just in settings.

### The hosted site

- An edge lock in a Cloudflare Worker: signed-out visitors get only the welcome screen and the public demo ([ADR 0005](decisions/0005-edge-lock-for-the-hosted-site.md)).
- Every path is decoded up to three times and normalized (`.`/`..`, `//`, backslashes, letter case) before the allow list is checked.
- A Durable Object counts attempts before any password check, with progressive lockout by address and by account.
- Sessions are signed HttpOnly, Secure, SameSite=Strict cookies.
- The link from the site to the person's computer needs the exact site origin and a bearer secret. The server keeps only a hash of the secret, which travels in the URL fragment and is removed from the address bar.

## How it is tested

| Suite | What it does |
|---|---|
| `desktopServer.test.ts` | Starts the **real** desktop server and attacks it over HTTP: no secret, a wrong secret, forged `Host` and `Origin`, cross-site headers, every model-management call, path traversal in five encodings, source maps and other methods |
| `scripts/desktop-probe.cjs` | Starts the real Electron app and runs **21 attacks** from inside a window and from outside: Node globals, abuse of the bridge and IPC, eval, injected script, cross-site fetch, popups, the `@` URL trick, `file:` and `smb:` links, iframes and webviews |
| `siteLock.test.ts` | Fuzzes the edge lock with **10,000 path spellings** against a deliberately lenient file server |
| `browserLock.test.ts` | Starts the real dev server and checks that every local route refuses requests without the key |
| `webFence.test.ts` | Private-address detection in every IPv4 and IPv6 form, DNS pinning and redirects |
| `cloud.test.ts`, `secrets.test.ts`, `siteLink.test.ts`, `sync.test.ts`, `scoutSafety.test.ts`, `desktopRelease.test.ts` | Spend caps and job gating, key storage, the site link's origin and bearer rules, sync fences, Scout output safety and release signing |

`npm run test:security` runs the security suites on their own, and all of them also run in CI on every pull request.

## Bugs found and fixed

Real findings from the reviews, kept here because they show what the tests now guard:

- **DNS rebinding reached data and models.** A site could point its own name at 127.0.0.1 and call the desktop server. Fixed with the loopback `Host` check and the launch secret.
- **The `@` trick loaded another site inside the app window.** `http://127.0.0.1:5199@evil.example` looks local but isn't. Fixed with the navigation guard, which compares the exact origin.
- **No CSP header on the desktop server.** Added, stricter than the meta tag.
- **The web reader could reach this computer through IPv6.** `http://[::ffff:127.0.0.1]/` normalizes to `::ffff:7f00:1`, which the first check didn't recognize as loopback. The address check now unpacks every IPv6 form that carries an IPv4 address:

  ```ts
  // ::, ::1, and IPv4-compatible ::a.b.c.d
  if (zeros(6)) return g[6] === 0 && g[7] <= 1 ? true : privateAddress(v4());
  // IPv4-mapped ::ffff:a.b.c.d
  if (zeros(5) && g[5] === 0xffff) return privateAddress(v4());
  // NAT64 64:ff9b::a.b.c.d
  if (g[0] === 0x64 && g[1] === 0xff9b && g.slice(2, 6).every((x) => x === 0)) return privateAddress(v4());
  ```

- **Time-of-check DNS rebinding on the web reader.** The address was checked once, and then `fetch()` looked the name up again. Pages are now read over a connection whose own lookup refuses private addresses, so there is no second lookup to trick.
- **The browser version's server had no lock**, so another program or macOS user on the computer could call it. It now needs the local key.

## Accepted risks

- A program running as the same user can read `~/.kaziscript` directly. No lock inside the app stops that, and synced chats are stored as plainly as the browser's own storage on disk.
- Someone who knows an account name can keep it locked out by guessing from many addresses. The owner waits out the hour or renames the account.
- Windows builds are not yet code-signed, so Windows auto update stays off until they are.
