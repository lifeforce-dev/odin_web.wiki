# Debugging on Device

The phone has no console you can read. When the app runs on the phone, its `console.*` output and errors are viewed from the PC over adb, not on the phone itself.

You need the phone connected (USB, or wireless adb) with USB debugging on (same as [First Time Setup](First-Time-Setup#android-on-device-windows-pc)) and a dev build installed via `npm run rebuild:phone`.

---

## adb logcat

Capacitor bridges the app's `console.*` output into logcat under the tag `Capacitor/Console`, so the app's own logs are:

```
adb logcat -s Capacitor/Console:I
```

One trap that wastes time: do not filter on the package name. `adb logcat | Select-String "odin"` matches `com.lifeforce.odin` in thousands of unrelated system lines (window manager, package manager, activity lifecycle) and buries the handful you want. The app prefixes its own console logs with a bracket tag (`[odin-db]`, `[odin]`), so grep the bracket instead:

```
adb logcat | Select-String "\[odin"
```

That catches the app's console lines and nothing else. `adb devices` should list the phone; if it does not, or a phantom `emulator-55xx offline` shows up alongside it, that is the adb-port gotcha covered in [Dev Flow](Dev-Flow#rebuildphone-says-invalid-target-id-or-only-offers-an-emulator).

### Capturing to a file

logcat on the phone is an in-memory ring buffer, not a file you can open. You materialize it on the PC. For a clean snapshot around one launch:

```
adb logcat -c                              # clear the buffer
# relaunch the app on the phone
adb logcat -d | Select-String "\[odin" > "$env:USERPROFILE\Desktop\odin.log"
```

`-c` clears the buffer and `-d` dumps what is currently in it and exits (no live stream to Ctrl+C), so you get exactly one launch. For a live file that an editor auto-reloads as it grows, tee instead of redirect:

```
adb logcat | Select-String "\[odin" | Tee-Object "$env:USERPROFILE\Desktop\odin.log"
```

VSCode reloads a file you have open when it changes on disk (as long as you have not edited the buffer), so that tee is your "watch it in a text editor."

### Reading logs without the cable

adb runs over Wi-Fi too, which frees both logcat and chrome://inspect from the USB tether. On the phone, Developer options > Wireless debugging > on. Pairing and connecting are two separate steps on two different ports:

```
adb pair 10.0.0.x:PAIR_PORT      # the port shown in the pairing-code dialog
adb connect 10.0.0.x:CONN_PORT   # the port on the Wireless debugging main screen
```

`adb pair` alone leaves you paired but not attached, and logcat stays silent until `adb connect` lands. After connecting, `adb devices` lists `10.0.0.x:CONN_PORT  device`.

### Reconnecting after a drop

Wireless connections drop when the phone sleeps or changes networks, and the reconnect has a trap that bites reliably. Two things happen on every drop:

- The phone picks a new connect port. The `ip:port` you connected to last time is dead; the Wireless debugging screen shows the current one.
- adb keeps the dead endpoint in its device list as `offline`. After you `adb connect` to the new port, the list holds two entries for the same phone, and every bare adb command fails with `error: more than one device/emulator`. logcat just prints `- waiting for device -` first, which makes it look like a phone problem. It is not; it is the stale list entry.

So a full reconnect looks like:

```
adb devices                       # spot the stale twin: 10.0.0.x:OLD_PORT  offline
adb disconnect 10.0.0.x:OLD_PORT  # drop it; bare `adb disconnect` drops every wireless endpoint
adb connect 10.0.0.x:NEW_PORT     # port from the Wireless debugging screen, new after every drop
```

Once `adb devices` is back to a single `device` line, bare `adb logcat` works again. If you would rather not tend the list, pin commands to one endpoint instead: `adb -s 10.0.0.x:NEW_PORT logcat`.

---

## Example: did the database actually migrate?

The database is created and migrated on the device at startup, and there is no UI for it yet, so the only signal is a log line. Launch the app with logcat running and watch for:

```
[odin-db] ready, migrations applied this start: 1
```

That line comes from `src/native/database.ts` and means on-device SQLite opened and the pending migration ran. The number is how many migrations applied this launch: 1 on a fresh install, 0 on every launch after that with no new schema, and 2 or more right after you add migrations. A 0 is not a failure, it means the database was already up to date.

If instead the phone shows a red "ODIN failed to start" screen, a migration threw. The error name and message are on that screen and in the console; copy them out. That fatal screen is deliberate (a silent black screen once cost hours here), so treat it as the app doing its job.

---

## iOS Simulator

Same idea, different inspector. Safari is the DevTools for a Simulator WebView: Safari > Develop > Simulator > the Odin page. Turn the Develop menu on once in Safari > Settings > Advanced. adb and logcat are Android only; there is no equivalent stream on iOS.
