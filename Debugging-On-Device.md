# Debugging on Device

The phone has no console you can read. When the app runs on the phone, its `console.*` output, network activity, and errors are all viewed from the PC, not the phone. There are two ways in, and you will use both:

- **chrome://inspect** gives you full Chrome DevTools attached to the phone's WebView: console, network, elements, the works. This is the one you want most of the time.
- **adb logcat** is the raw Android log stream in a terminal. Reach for it when you need output from the very first millisecond of startup, or when the WebView refuses to show up in the inspector.

Both need the phone connected by USB with USB debugging on (same as [First Time Setup](First-Time-Setup#android-on-device-windows-pc)) and a dev build installed via `npm run rebuild:phone`. Release builds are not debuggable on purpose, so only the dev build appears.

---

## chrome://inspect (Chrome DevTools)

**Plug the phone in and launch the app.** The WebView has to be alive to show up.

**Open `chrome://inspect/#devices` in Chrome on the PC.** Keep "Discover USB devices" checked. The phone appears by name; accept the USB debugging prompt on the phone the first time.

**Find the Odin WebView in the list and click `inspect`.** A normal DevTools window opens, attached to the running app. The Console tab works exactly like it does in the browser, and you can run expressions against the live app.

> [!TIP]
> Turn on "Preserve log" in the Console before you relaunch the app, otherwise the startup messages (including the database line below) get wiped the instant the WebView reloads and you will miss them.

A DevTools window survives an HMR reload but not a full relaunch (kill and reopen drops the connection). Just click `inspect` again.

---

## adb logcat (terminal firehose)

```
adb logcat -s chromium:I
```

WebView console output lands under the `chromium` tag, so `-s chromium:I` silences everything else and keeps console messages at Info and above. To hunt for one line from PowerShell:

```
adb logcat -s chromium:I | Select-String "odin-db"
```

If nothing shows under `chromium` on your Android version, drop the tag filter and grep the whole stream: `adb logcat | Select-String "odin"`.

`adb devices` should list the phone. If it does not, or a phantom `emulator-55xx offline` shows up alongside it, that is the adb-port gotcha covered in [Dev Flow](Dev-Flow#rebuildphone-says-invalid-target-id-or-only-offers-an-emulator).

---

## Example: did the database actually migrate?

The database is created and migrated on the device at startup, and there is no UI for it yet, so the only signal is a log line. Launch the app with either tool above attached and watch for:

```
[odin-db] ready, migrations applied this start: 1
```

That line comes from `src/native/database.ts` and means on-device SQLite opened and the pending migration ran. The number is how many migrations applied this launch: 1 on a fresh install, 0 on every launch after that with no new schema, and 2 or more right after you add migrations. A 0 is not a failure, it means the database was already up to date.

If instead the phone shows a red "ODIN failed to start" screen, a migration threw. The error name and message are on that screen and in the console; copy them out. That fatal screen is deliberate (a silent black screen once cost hours here), so treat it as the app doing its job.

---

## iOS Simulator

Same idea, different inspector. Safari is the DevTools for a Simulator WebView: Safari > Develop > Simulator > the Odin page. Turn the Develop menu on once in Safari > Settings > Advanced. adb and logcat are Android only; there is no equivalent stream on iOS.
