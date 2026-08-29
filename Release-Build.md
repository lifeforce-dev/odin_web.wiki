# Release Build

The dev app from `npm run rebuild:phone` is a shell that loads your dev server. A release build is the opposite: the web assets are bundled into the APK, the APK is signed with the release keystore, and it runs with no PC anywhere. This page is Android only; iOS release builds wait on an Apple Developer account.

---

## The keystore

Android identifies an app by its signing certificate. Two builds signed with the same key update each other in place and keep their data; a build signed with a different key is a different app, and the phone refuses to install it over the old one. That makes the release keystore the app's permanent identity.

**Where it is:**

| File | What it is |
|---|---|
| `android/keystore/odin-release.jks` | the key itself (PKCS12, alias `odin`) |
| `android/keystore.properties` | the password plus the path and alias, read by `android/app/build.gradle` |
| `android/keystore.properties.example` | committed template for a fresh machine |

The first two are git-ignored (the signing-key block in the root `.gitignore`) and must stay that way.

**Back both files up together, now.** A password manager entry or an encrypted drive is fine. The `.jks` is useless without the password in the properties file, and the properties file is useless without the `.jks`. Losing them means a new identity: nobody who installed the old build can update in place, and reinstalling wipes their data. Ignored files inside the tree are exactly what `git clean -xfd` and a delete-and-re-add of `android/` remove, so the backup is the copy that survives.

**Setting up a second machine** means creating `android/keystore/` and copying those two files into the same paths, not generating new ones.

**Regenerating is only safe before anyone else has a build.** Once a friend installs one, the key is fixed for the life of the app. If you do need a fresh one before that point, delete both files and run:

```bash
mkdir -p android/keystore
keytool -genkeypair -keystore android/keystore/odin-release.jks -storetype PKCS12 \
  -alias odin -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Odin, O=lifeforce-dev"
```

Then copy `keystore.properties.example` to `keystore.properties` and fill in the password you chose (PKCS12 uses one password for the store and the key, so both fields get the same value).

---

## Building the APK

**Build the web assets, sync them into the native project, then assemble:**

```bash
npm run build
npx cap sync android
cd android && ./gradlew assembleRelease      # PowerShell: cd android; .\gradlew assembleRelease
```

The output is `android/app/build/outputs/apk/release/app-release.apk`.

The middle step matters more than it looks. `rebuild:phone` bakes your dev server URL into `android/app/src/main/assets/capacitor.config.json`, and that file is what gets packaged. A plain `npx cap sync android` rewrites it with no `server.url`, so the APK loads its bundled assets. Skip it after a dev-loop session and `assembleRelease` refuses to build (`build.gradle` checks the packaged config for a `server` block) rather than shipping an app that only works while your PC is up. [Dev Flow](Dev-Flow#going-from-pc-to-phone) has the full story.

**Confirm the APK is signed with your key:**

```bash
~/Library/Android/sdk/build-tools/36.0.0/apksigner verify --print-certs android/app/build/outputs/apk/release/app-release.apk
```

Expect `Signer #1 certificate DN: CN=Odin, O=lifeforce-dev`. On Windows the tool is `%LOCALAPPDATA%\Android\Sdk\build-tools\<version>\apksigner.bat`.

---

## Installing it on your own phone

**Uninstall the dev app first.** The dev build is signed with the Android debug key, so the release APK cannot replace it (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). Uninstalling wipes the app's data; that is expected.

```bash
adb uninstall com.lifeforce.odin
adb install android/app/build/outputs/apk/release/app-release.apk
```

The same applies in reverse: going back to the dev loop means uninstalling the release build before `npm run rebuild:phone`.

**Then prove it is standalone.** Stop the dev server (or put the phone in airplane mode), open the app, build a circuit and run a full workout. A blank screen at launch means a dev URL got baked in; rerun the three build steps.

---

## Bumping the version

Every build that leaves your phone needs a higher `versionCode`. Android will not install a lower `versionCode` over a higher one, and update notifications key off it.

CI does this for you: the workflow passes `-PodinVersionCode=<run number>` to gradle, and `android/app/build.gradle` turns that into `versionCode <run number>` and `versionName 1.0.<run number>`, so every workflow build installs over the previous one. The `1.0` base is the `baseVersionName` literal in `build.gradle`; bump it when a change is worth a name.

Local builds use the literals in `build.gradle` (`versionCode` 1 unless you pass `-PodinVersionCode=N` to `gradlew` yourself). A hand-built APK cannot install over a CI build on a tester's phone because its number is lower, so local APKs are for your own phone and testers get CI builds.

---

## Sending it to testers

Firebase App Distribution is the delivery channel: you upload the APK, Firebase emails the testers, and they install it through Google's App Tester app. Nothing from Firebase enters the app itself: no SDK, no `google-services.json`. Keep it that way. If a `google-services.json` ever appears in `android/app/`, `build.gradle` activates the Google Services plugin and the build starts depending on Firebase.

### One-time setup

**Create the Firebase project and register the app.** In the [Firebase console](https://console.firebase.google.com), add a project (any name; Analytics can stay off), then add an Android app with package name `com.lifeforce.odin`. Skip the wizard's "download google-services.json" and "add the SDK" steps; App Distribution does not need them.

**Turn on App Distribution and make the tester group.** Release & Monitor > App Distribution > Get started. Under Testers & Groups, create a group with the alias `testers` and add your friends' emails. The alias is what the upload script notifies.

**Put the App ID in `.env`.** Project settings > Your apps > the Android app > App ID, which looks like `1:123456789012:android:0123456789abcdef`. Copy `.env.example` to `.env` (git-ignored) and paste it into `FIREBASE_ANDROID_APP_ID`.

**Log the Firebase CLI in once per machine.** It is a pinned devDependency, so no global install:

```bash
npx firebase login
```

That opens a browser for the Google account that owns the project and stores a refresh token outside the repo.

### Each release

**Bump `versionCode`, build, upload:**

```bash
npm run build
npx cap sync android
cd android && ./gradlew assembleRelease && cd ..
npm run distribute:android
```

The script (`scripts/distribute-android.mjs`) uploads `app-release.apk`, notifies the `testers` group, and uses the last commit's hash and title as the release notes. Pass your own with `npm run distribute:android -- --notes "what changed"`. A different group list goes in `FIREBASE_TESTER_GROUPS` in `.env`.

### What the tester sees

An email invite from Firebase. Accepting it walks them through installing the App Tester app, and Odin appears in it with an Install button. Android asks them once to allow installs from App Tester (the same "unknown apps" permission any non-Play install needs). Every later upload shows up as a new version in App Tester and installs in place over the old one, data intact, because the release keystore signed both.

---

## Releasing from CI

`.github/workflows/android-release.yml` runs the whole chain on an ubuntu runner: a check that every secret and variable below is set, then `npm ci`, lint, tests, `npm run build`, `npx cap sync android`, `gradlew assembleRelease` with the keystore restored from secrets, then `npm run distribute:android`. The signed APK is also attached to the run as an artifact, so you can download it even when the Firebase step fails.

**Trigger it** either way:

```bash
git tag v0.1.0 && git push origin v0.1.0     # any tag starting with v
```

or Actions > Android release > Run workflow, which also takes optional release notes. Without notes, testers see the commit hash and title.

**One-time: give the workflow its secrets.** Repo Settings > Secrets and variables > Actions. From a machine that has the keystore pair and the `gh` CLI logged in:

```bash
base64 -i android/keystore/odin-release.jks | gh secret set ANDROID_KEYSTORE_BASE64
sed -n 's/^storePassword=//p' android/keystore.properties | gh secret set ANDROID_KEYSTORE_PASSWORD
gh secret set FIREBASE_SERVICE_ACCOUNT < ~/Downloads/odin-app-distribution.json
gh variable set FIREBASE_ANDROID_APP_ID --body "1:123456789012:android:0123456789abcdef"
```

| Name | Kind | Where the value comes from |
|---|---|---|
| `ANDROID_KEYSTORE_BASE64` | secret | the `.jks` file, base64 encoded (on Linux `base64 -w0 file`; on Windows PowerShell `[Convert]::ToBase64String([IO.File]::ReadAllBytes('android\keystore\odin-release.jks'))`) |
| `ANDROID_KEYSTORE_PASSWORD` | secret | `storePassword` in `android/keystore.properties` |
| `FIREBASE_SERVICE_ACCOUNT` | secret | the whole JSON key file of a service account: Google Cloud console > IAM & Admin > Service Accounts > Create, role Firebase App Distribution Admin, then Keys > Add key > JSON |
| `FIREBASE_ANDROID_APP_ID` | variable | the same App ID that `.env` holds locally |
| `FIREBASE_TESTER_GROUPS` | variable, optional | group aliases to notify; unset means `testers`, the same default the script uses locally |

The service account replaces `npx firebase login` on the runner: the workflow writes the JSON to a temp file and points `GOOGLE_APPLICATION_CREDENTIALS` at it, which the Firebase CLI reads.

**Keep the file name `android-release.yml`.** The run number is counted per workflow file. A renamed file starts again at 1, every tester's phone refuses the "downgrade", and they all have to uninstall.

---

## Help!

### distribute:android says "Failed to authenticate, have you run firebase login?"

The Firebase CLI has no credentials on this machine. `npx firebase login` and retry.

### distribute:android says FIREBASE_ANDROID_APP_ID is not set

No `.env` at the repo root, or the value is blank. Copy `.env.example` and fill in the App ID from the Firebase console.

### The workflow fails at "Check the release secrets and variables"

The step names the secret or variable that is unset. Set it under repo Settings > Secrets and variables > Actions (secrets and variables are separate tabs) and re-run.

### gradle says the keystore was tampered with, or the password was incorrect

`ANDROID_KEYSTORE_BASE64` and `ANDROID_KEYSTORE_PASSWORD` do not come from the same keystore pair. Re-set both from the same machine.

### A Capacitor upgrade or a platform re-add dropped the signing

`npx cap migrate` and deleting-then-re-adding `android/` regenerate `android/app/build.gradle` (the signing block is gone) and remove `android/keystore/`. Restore `build.gradle` from git and the keystore pair from your backup.

### The workflow built the APK but "Distribute to testers" failed

The artifact on the run page still has the APK. Usually `FIREBASE_SERVICE_ACCOUNT` is not the full JSON, the service account lacks the App Distribution Admin role, or `FIREBASE_ANDROID_APP_ID` is unset.

### A tester never got the email

Check the address in the `testers` group in the console (invites go to the exact address, and Gmail sometimes files them under Promotions). You can also resend from the release's tester list in App Distribution.

### gradle printed "this build writes app-release-unsigned.apk"

`android/keystore.properties` is missing. The build still finishes, but the output is `app-release-unsigned.apk`, which no phone will install. Restore the file from your backup (or copy the example and fill it in for a keystore you just generated).

### gradle fails with "android/keystore.properties is missing ..."

The file exists but a named value is blank or its key is misspelled (keys are case-sensitive: `storeFile`, `storePassword`, `keyAlias`, `keyPassword`). Compare it against `keystore.properties.example`.

### assembleRelease fails with "points at a dev server"

The packaged config still carries the dev URL from `rebuild:phone`. Run `npx cap sync android` (without `ODIN_DEV_SERVER_URL` set) and `assembleRelease` again.

### adb install fails with INSTALL_FAILED_UPDATE_INCOMPATIBLE

An app with the same package but a different signing key is already installed. Usually that is the dev build; `adb uninstall com.lifeforce.odin` and install again.

### adb install fails with INSTALL_FAILED_VERSION_DOWNGRADE

The installed build has a higher `versionCode` than the APK. Bump it, or uninstall first.

### The app opens to a blank screen with the dev server off

A build from before the packaged-config check, or a build whose check was removed, still points at your dev server. Run `npx cap sync android` (without `ODIN_DEV_SERVER_URL` set) and `assembleRelease` again.
