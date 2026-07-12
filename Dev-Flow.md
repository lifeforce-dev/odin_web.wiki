# Dev Flow

The mental model: the entire app is web code served by Vite. The installed phone app is a thin native shell whose WebView points at a URL. In dev, that URL is your PC's Vite server, which means the phone gets the same hot module reload your browser does. Save a file on the PC, the phone updates. No rebuild, no reinstall, no cable.

There are exactly two loops, and knowing which one you're in is the whole game:

```mermaid
flowchart TD
    change[You changed something] --> what{What kind of change?}
    what -->|Vue / TS / CSS / assets| web[Web loop: just save.<br/>HMR updates browser and phone.]
    what -->|Added, removed, or updated a Capacitor plugin<br/>or edited capacitor.config.ts| native[Native loop: npx cap sync,<br/>rebuild, reinstall on device.]
    what -->|AndroidManifest / gradle / Info.plist| native
```

The web loop is 95 percent of your day. The native loop only fires when something crosses the JS-to-native bridge.

---

## Working on the PC

**Start the dev server and stay in the browser:**

```powershell
npm run dev
```

http://localhost:5173 with full HMR. Native-only features run their web fallbacks here (that's by design, the app must never crash in a plain browser).

**Before you commit, the gates you care about:**

```powershell
npm run test        # vitest
npm run lint        # eslint + depcruise boundary rules
npm run typecheck   # vue-tsc
```

The pre-commit hook runs lint-staged plus typecheck anyway, but running them yourself first beats finding out mid-commit.

---

## Going from PC to phone

> [!NOTE]
> This loop is the plan of record from epic 01 Task 2 (ODI-6) and is not wired up yet: there is no `android/` or `ios/` project in the repo and the `dev:phone` / `rebuild:phone` scripts don't exist. The mechanics below are decided; the commands land with that task. Remove this note when they do.

The trick that makes it seamless: the dev Capacitor config points the installed app at your PC instead of at bundled assets.

```mermaid
sequenceDiagram
    participant Phone as Phone (native shell)
    participant PC as PC (Vite dev server)
    Phone->>PC: load http://<pc-ip>:5173
    PC-->>Phone: app (same code as your browser)
    Note over Phone,PC: you save a file on the PC
    PC-->>Phone: HMR push over WebSocket
    Note over Phone: screen updates, no reinstall
```

### Android (real device)

**One-time setup:**

- Same Wi-Fi network as the PC, and find your PC's LAN IP with `ipconfig` (the IPv4 address on your active adapter).
- Vite must listen on the network (`server.host: true` in the Vite config) and the dev Capacitor config sets `server.url` to `http://<pc-ip>:5173` with `cleartext: true` (plain HTTP is fine for dev, Android blocks it otherwise).
- Build and install the debug app once (Android Studio or adb).
- First launch: if Windows Firewall asks, allow Node on private networks, otherwise the phone can't reach port 5173.

**The daily loop after that:** `npm run dev` on the PC, unlock the phone, work. Saves hot-reload straight to the device.

### iOS (Simulator on the Mac)

Even simpler: the Simulator shares the Mac's network namespace, so `server.url` can point at plain `localhost:5173`. Simulator builds need no signing and no Apple Developer account. Real-iPhone verification is deferred until hardware exists.

> [!IMPORTANT]
> The LAN `server.url` lives in the dev config only. A shipped build pointing at someone's PC is a bricked app, so the production Capacitor config must never contain `server.url`.

---

## When do I need a native rebuild?

| You changed | What to do |
|---|---|
| `.vue`, `.ts`, CSS, assets | Nothing. HMR handles it in browser and on phone. |
| Installed, removed, or bumped a Capacitor plugin | `npx cap sync`, rebuild, reinstall on device. |
| `capacitor.config.ts` | `npx cap sync`, rebuild, reinstall. |
| `AndroidManifest.xml`, gradle files, `Info.plist` | Native rebuild and reinstall. |

If the phone behaves like your change never happened and it's on the right-hand rows, you skipped the native loop.

---

## Help!

### HMR isn't reaching my phone

In order of likelihood: phone and PC on different networks (guest Wi-Fi counts as different), Windows Firewall blocking inbound 5173, Vite not listening on the network (`server.host` unset), or the dev server simply isn't running.

### The app white-screens right after I added a plugin

You ran the web loop when the change needed the native loop. `npx cap sync`, rebuild, reinstall.

### Does editing a component need anything on the phone side?

No. If it's web code, the phone is just a browser. Save and look at it.
