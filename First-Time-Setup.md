# First Time Setup

Everything you need to go from a fresh clone to a green toolchain and the app running in your browser. Phone setup is separate, see [Dev Flow](Dev-Flow) once you're done here.

---

## Prerequisites

**Install Node 24 LTS.** The toolchain has a hard floor of Node 22.12 (Vite 8, ESLint 10, and the Capacitor CLI all require it), so the current LTS is the safe pick:

```powershell
winget install OpenJS.NodeJS.LTS
```

Check with `node -v` in a fresh terminal. If it still shows an old version, you have a stale Node earlier on your PATH.

> [!IMPORTANT]
> Do not skip the Node upgrade and hope for the best. npm silently skips optional dependencies whose engine check fails, which breaks the install in a way that only shows up later (see the FAQ at the bottom).

**Have git.** That's it. Android Studio and Xcode are only needed for on-device work and are covered in [Dev Flow](Dev-Flow).

---

## Get it running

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
