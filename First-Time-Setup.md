# First Time Setup

Everything you need to go from a fresh clone to a working dev environment. Three sections, take what applies to you:

- **PC (web toolchain)**: everyone does this one. Green toolchain, app in the browser.
- **Android on-device (Windows PC)**: only if you're deploying to a physical Android phone.
- **iOS Simulator (the Mac)**: only if you're working on the Mac.

Once your environment is set up, the daily workflow lives in [Dev Flow](Dev-Flow).

---

## PC: web toolchain

### Prerequisites

**Install Node 24 LTS.** The toolchain has a hard floor of Node 22.12 (Vite 8, ESLint 10, and the Capacitor CLI all require it), so the current LTS is the safe pick:

```powershell
winget install OpenJS.NodeJS.LTS
```

Check with `node -v` in a fresh terminal. If it still shows an old version, you have a stale Node earlier on your PATH.

> [!IMPORTANT]
> Do not skip the Node upgrade and hope for the best. npm silently skips optional dependencies whose engine check fails, which breaks the install in a way that only shows up later (see the FAQ at the bottom).

**Have git.** That's it for the web toolchain. Android Studio and Xcode are only needed for on-device work and have their own sections below.

### Get it running

**Clone and install:**

```powershell
git clone <repo-url> odin_web
cd odin_web
npm install
```

`npm install` also wires up the git pre-commit hook automatically (husky runs as a prepare script). No extra step.

**Sanity-check the toolchain.** All three should pass on a fresh clone:

```powershell
npm run test        # vitest, domain tests run in plain Node
npm run lint        # eslint + dependency-cruiser boundary rules
npm run typecheck   # vue-tsc, checks templates too
```

**Start the app:**

```powershell
npm run dev
```

Open http://localhost:5173 and you should see the ODIN home screen.

---

## Android on-device (Windows PC)

What you need: a phone running Android 7 or newer (the app's minSdk is API 24), the phone and PC on the same Wi-Fi, and about 20 minutes (mostly SDK downloads).

**Install Android Studio:**

```powershell
winget install Google.AndroidStudio
```

Capacitor 8's floor is Android Studio 2025.2.1; whatever winget gives you today is newer than that. On first launch pick the **Standard** setup and let the wizard run. It installs the Android SDK (API 36, which is what the project compiles against), the platform tools, and a bundled JDK. You don't install Java separately.

**Open the repo's `android/` folder in Android Studio once.** File > Open, pick `odin_web/android` (the `android` folder itself, not the repo root). Let the Gradle sync finish; the first one downloads the Gradle distribution and takes a few minutes. This also writes `android/local.properties` with your SDK path, which terminal builds need too.

**Put the phone in developer mode.** Settings > About phone > tap **Build number** seven times. Then in the new Developer options menu, enable **USB debugging**. Plug the phone into the PC and tap **Allow** on the trust prompt.

**Wire up terminal builds.** Set two environment variables so `npm run rebuild:phone` can build and deploy without opening Studio (System Properties > Environment Variables, or):

```powershell
setx ANDROID_HOME "$env:LOCALAPPDATA\Android\Sdk"
setx JAVA_HOME "C:\Program Files\Android\Android Studio\jbr"
```

`JAVA_HOME` points at Android Studio's bundled JDK, so there's still nothing extra to install. Optionally add `%ANDROID_HOME%\platform-tools` to PATH so `adb devices` works for debugging. Open a fresh terminal afterwards; `setx` doesn't touch the one you're in.

**Install the dev app:**

```powershell
npm run rebuild:phone
```

It prints the dev server URL it baked in, syncs the native project, builds, and installs to your connected phone. If the terminal build gives you trouble, the fallback needs no environment variables at all: `npm run rebuild:phone -- --sync-only`, then hit Run in Android Studio with your phone selected as the target.

From here the daily loop is two commands away, see [Dev Flow](Dev-Flow).

---

## iOS Simulator (the Mac, macOS 15)

**Install Node 24 LTS** (nvm or Homebrew, your call), then clone and install exactly like the PC section: `npm install`, then the three sanity gates. Same engine floor, Node 22.13+.

**Install Xcode 26, but read this first.** Capacitor 8 requires Xcode 26 as a minimum, and Xcode 26 has a macOS catch:

- Xcode 26.0 and 26.1 run on **macOS Sequoia 15.6 or later**.
- Xcode 26.2+ requires **macOS Tahoe 26**.

So on a macOS 15 Mac: update to at least 15.6 (About This Mac > Software Update), and if the App Store's Xcode refuses to install because it wants macOS 26, grab Xcode 26.0 or 26.1 from https://developer.apple.com/download/all/ instead (free Apple ID is enough; no paid developer account needed for Simulator work).

**Launch Xcode once.** Accept the license and let it install the iOS platform / Simulator runtime when it offers. That's the whole native toolchain; the project uses Swift Package Manager, so CocoaPods is not needed.

**Build into the Simulator:**

```bash
npm run rebuild:phone
```

On macOS it defaults to iOS and bakes `localhost:5173` as the dev URL (the Simulator shares the Mac's network, so localhost just works). It syncs, builds, and asks which Simulator to run on. No signing, no provisioning.

Daily loop from here: plain `npm run dev` and work, see [Dev Flow](Dev-Flow).

---

## Things to know before your first commit

**The pre-commit hook is deliberately heavy.** It runs lint-staged (ESLint, Prettier, stylelint on staged files) plus a whole-project typecheck. A clean commit takes 10 to 20 seconds. That's the tooling wall doing its job, don't bypass it.

**Every dependency is pinned exact.** No `^` or `~` ranges, ever. If you think a package needs a bump, verify the new version and its peer ranges with `npm view <pkg> version peerDependencies` first. One known landmine: TypeScript must stay below 6.1 (currently pinned 6.0.3) because typescript-eslint's peer range caps there. `typescript@latest` is the 7.x native-compiler line and will break the lint chain.

---

## Help!

### `npm run dev` or `npm run test` crashes with MODULE_NOT_FOUND on `@rolldown/binding-win32-x64-msvc`

You installed with an old Node. npm skips optional dependencies whose engine check fails without telling you, and rolldown's native binding is one of them. The symptom looks like a corrupt install; the cause is your Node version. Fix:

```powershell
winget install OpenJS.NodeJS.LTS
npm install
```

### Typecheck and lint pass but Vite things fail

Same cause as above. vue-tsc and ESLint tolerate slightly-old Node; the rolldown binding does not get installed at all.

### My commit is being rejected

Read the hook output, it names the exact rule. The two you'll hit most: importing `@capacitor/*` outside `src/native/` (bridge isolation), and reading `window.innerWidth` or calling `matchMedia` anywhere except `src/composables/useViewport.ts` (the single device-awareness door).
