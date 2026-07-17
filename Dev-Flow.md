# Dev Flow

The mental model: the entire app is web code served by Vite. The installed phone app is a thin native shell whose WebView points at a URL. In dev, that URL is your PC's Vite server, which means the phone gets the same hot module reload your browser does. Save a file on the PC, the phone updates. No rebuild, no reinstall, no cable.

There are exactly two loops, and knowing which one you're in is the whole game:

```mermaid
flowchart TD
    change[You changed something] --> what{What kind of change?}
    what -->|Vue / TS / CSS / assets| web[Web loop: just save.<br/>HMR updates browser and phone.]
    what -->|Added, removed, or updated a Capacitor plugin<br/>or edited capacitor.config.ts| native[Native loop:<br/>npm run rebuild:phone]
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

One browser caveat: there is no database in the browser. The app boots, logs a warning, and data features stay off; real data lives in on-device SQLite only. Anything database-shaped gets verified with the vitest suite (which runs the real schema and migrations against a local SQLite file) or on the phone.

---

## Changing the database schema

The schema is code: `src/db/schema.ts` (Drizzle). Migrations are generated from it, bundled into the app, and applied automatically at startup, so there is no migration step to run on the phone.

The loop:

```powershell
# 1. Edit src/db/schema.ts
npm run db:generate   # 2. writes a new migration into src/db/migrations/
npm run test          # 3. the db tests run the REAL migrations against real SQLite
```

Then relaunch the app on the phone (kill it and reopen; startup applies anything pending and logs `[odin-db] ready, migrations applied this start: N`). See [Debugging on Device](Debugging-On-Device) for how to watch that line.

Two rules that keep this safe:

- Never edit anything under `src/db/migrations/` by hand except `migrations.d.ts`. The folder is generated output (and lint-ignored for that reason); the schema file is the source of truth.
- Migrations are append-only once a build with them has ever run on a device. Regenerating from scratch was fine before v1 shipped anywhere, but from now on a schema change means a NEW migration on top, or an installed phone's database has already recorded the old history and will refuse yours.

---

## Going from PC to phone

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

- Environment ready per [First Time Setup](First-Time-Setup#android-on-device-windows-pc): Android Studio + SDK installed, phone in developer mode with USB debugging, `ANDROID_HOME` / `JAVA_HOME` set.
- Phone on the same Wi-Fi network as the PC.
- **Build and install the dev app once:**

  ```powershell
  npm run rebuild:phone
  ```

  This bakes your PC's dev server URL into the app (it auto-detects your LAN IP via the routing table and prints what it picked), syncs the native project, then builds and installs via `cap run`. If the printed IP looks wrong, override it: set `ODIN_DEV_SERVER_URL` to `http://<pc-ip>:5173` and rerun. Prefer installing from Android Studio yourself? Add `--sync-only` and hit Run in Studio.

- First launch: if Windows Firewall asks, allow Node on private networks, otherwise the phone can't reach port 5173.

**The daily loop after that:**

```powershell
npm run dev:phone
```

That's `vite --host`, so the dev server listens on the LAN. Unlock the phone, work. Saves hot-reload straight to the device.

### iOS (Simulator on the Mac)

Even simpler: the Simulator shares the Mac's network namespace, so the baked URL is plain `localhost:5173` and the regular `npm run dev` is enough (no `--host` needed). Simulator builds need no signing and no Apple Developer account. Environment install (Node, Xcode 26 and its macOS 15 catch) is in [First Time Setup](First-Time-Setup#ios-simulator-the-mac-macos-15).

```bash
npm run rebuild:phone        # defaults to ios on macOS, bakes localhost:5173
npm run dev                  # then just work
```

Real-iPhone verification is deferred until hardware exists.

> [!IMPORTANT]
> The dev URL only exists when `rebuild:phone` sets `ODIN_DEV_SERVER_URL`. A plain `npx cap sync` (what a release build runs) writes a config with no `server.url`, and the baked `capacitor.config.json` inside `android/` and `ios/` is git-ignored. A shipped build pointing at someone's PC is a bricked app; this setup makes that a two-mistake failure instead of a one-mistake one.

---

## When do I need a native rebuild?

| You changed | What to do |
|---|---|
| `.vue`, `.ts`, CSS, assets | Nothing. HMR handles it in browser and on phone. |
| `src/db/schema.ts` | `npm run db:generate`, then relaunch the app on the phone. Still the web loop; migrations apply at startup. |
| Installed, removed, or bumped a Capacitor plugin | `npm run rebuild:phone` (or `npm run rebuild:phone ios` on the Mac). |
| `capacitor.config.ts` | Same, `npm run rebuild:phone`. |
| `AndroidManifest.xml`, gradle files, `Info.plist` | Same, `npm run rebuild:phone`. |

If the phone behaves like your change never happened and it's on the right-hand rows, you skipped the native loop.

---

## Help!

### HMR isn't reaching my phone

In order of likelihood: phone and PC on different networks (guest Wi-Fi counts as different), Windows Firewall blocking inbound 5173, you ran `npm run dev` instead of `npm run dev:phone` (plain dev doesn't listen on the LAN), or the dev server simply isn't running.

### Do I need the USB cable every time?

No. The cable is only for installing the app (the native loop). The daily web loop is pure Wi-Fi: the installed app loads the dev server over the LAN, so once it's on the phone you can unplug. The cable comes back out only when `rebuild:phone` needs to reinstall.

### rebuild:phone says "Invalid target ID" or only offers an emulator

First check `adb devices`. If your phone is missing: cable, USB debugging, or the trust prompt. If your phone is listed but there's also a phantom entry like `emulator-5562  offline` that isn't a real emulator, that phantom is the problem: adb scans localhost ports 5554-5585 looking for emulators, and any unrelated program listening in that range (on the first dev PC it was a preinstalled daemon on port 5563) becomes a phantom device that poisons the device listing Capacitor relies on, so `cap run` can't see your real phone.

The fix is capping adb's scan below the squatter:

```powershell
setx ADB_LOCAL_TRANSPORT_MAX_PORT 5560
adb kill-server
```

Then restart Android Studio if it's open. Studio silently resurrects the adb server with the environment Studio was launched with, so until you restart it, it keeps bringing the phantom back. The rebuild script also sets this cap for any adb server it starts itself, but it can't fix a poisoned server that's already running.

### rebuild:phone baked a weird IP

The script asks the OS routing table for your outbound address, which skips VirtualBox/WSL/Hyper-V virtual adapters, but VPNs can still win the route. It prints the URL it picked; if the phone can't reach it, set `ODIN_DEV_SERVER_URL` to `http://<pc-ip>:5173` (get the IP from `ipconfig`) and rerun.

### The app white-screens right after I added a plugin

You ran the web loop when the change needed the native loop. `npx cap sync`, rebuild, reinstall.

### The app white-screens the first time I open it after install

Different cause than the plugin one above: the installed shell has no retry logic. It tries to load the baked dev server URL exactly once, and if `npm run dev` (or `npm run dev:phone` on Android) is not up yet, it just sits blank forever. `rebuild:phone` itself does not need the dev server running to build and install, so this happens if you open the app before starting the server. Fix: start the dev server, then kill the app from the app switcher and relaunch it.

### How do I wipe the app's data and start fresh?

All state lives in the app's on-device SQLite database, so clearing app data IS the reset. Migrations rerun on the next launch and you are back to a first-run app.

**Android (real device):**

```powershell
adb shell pm clear com.lifeforce.odin
```

This wipes data in place without uninstalling, which matters in dev: the installed shell keeps its baked dev server URL, so there is no `rebuild:phone` afterward. Just relaunch the app.

**iOS (Simulator):**

```bash
xcrun simctl uninstall booted com.lifeforce.odin
npm run rebuild:phone
```

The Simulator has no data-only clear, so it is uninstall and reinstall (the rebuild re-bakes `localhost:5173`). Long-pressing the app icon in the Simulator and deleting it does the same thing if you prefer the mouse.

### Does editing a component need anything on the phone side?

No. If it's web code, the phone is just a browser. Save and look at it.

### How do I see console logs or errors on the phone?

You read them on the PC, not the phone: Chrome DevTools over `chrome://inspect`, or `adb logcat` in a terminal. Full walkthrough, plus how to confirm the database migrated at startup, in [Debugging on Device](Debugging-On-Device).
