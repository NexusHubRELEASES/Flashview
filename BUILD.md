# Building FlashView with GitHub Actions

You don't need a Windows PC, a Mac, or any toolchain on your computer.
**GitHub will build the binaries for you in the cloud.** Total cost: $0 if
your repo is public.

This guide walks you through it step-by-step. No prior GitHub experience
needed beyond making an account.

---

## What you'll get

After the build finishes (about 30–60 minutes), you'll be able to download:

- **`flashview.exe`** — Windows installer (x86_64)
- **`app.apk`** — Android installer (multi-arch)
- **Linux AppImage / .deb** — Linux installer (x86_64)

We **skip macOS and iOS** — Apple builds require a paid $99/year Apple
Developer account plus signing certificates we don't have.

---

## Step 1 — Create a GitHub account (skip if you already have one)

Go to <https://github.com/signup> and make a free account.

## Step 2 — Push this repo to GitHub

You have two choices.

### Option A — Easiest: GitHub Desktop (a small app, no command line)

1. Download **GitHub Desktop** from <https://desktop.github.com/> and install it.
2. Open it, sign in with your GitHub account.
3. Click **File → Add Local Repository** and pick the `flashview/` folder
   from this Replit project (download the workspace as a zip first if you
   need to — Replit menu → "Download as zip").
4. Click **Publish repository** (top-right). Set:
   - **Name**: `flashview`
   - **Keep this code private**: ❌ uncheck this box
     *(public repos get UNLIMITED free GitHub Actions minutes; private repos
     are limited to 2,000 min/month and one full build uses about 200–400 min)*
5. Click **Publish Repository**. Done.

### Option B — Command line (if you have `git` installed)

```bash
# 1. On github.com, click "+ → New repository", name it "flashview",
#    set it to PUBLIC, do NOT initialize with a README. Click Create.
# 2. Copy the URL it gives you (looks like: https://github.com/YOUR_NAME/flashview.git)
# 3. From the flashview/ folder on your machine:

cd flashview
git init
git add .
git commit -m "FlashView fork - initial rebrand"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/flashview.git
git push -u origin main
```

## Step 3 — Trigger your first build

1. Open your repo on github.com (it's at `https://github.com/YOUR_NAME/flashview`).
2. Click the **Actions** tab at the top.
3. The first time, GitHub asks you to enable workflows. Click the green
   **"I understand my workflows, go ahead and enable them"** button.
4. In the left sidebar, click **"FlashView - Build (Windows / Linux / Android)"**.
5. On the right, click the **"Run workflow"** dropdown → click the green
   **"Run workflow"** button. (Leave the branch as `main`.)
6. The page will refresh and show a new run, marked with a yellow dot
   (queued) or orange dot (running).

## Step 4 — Wait and download

- Click into the running build. You'll see a list of jobs (Windows, Linux,
  Android). Each job takes 15–40 minutes.
- Some jobs may show warnings or fail — that's OK. As long as Windows,
  Linux, and Android jobs succeed, you have what you need.
- When the run is finished, scroll to the very bottom of the run summary
  page. You'll see an **"Artifacts"** section with download buttons:
  - `rustdesk-windows-x86_64` → contains `rustdesk.exe` (the FlashView Windows app — the binary file is still named `rustdesk.exe` on disk for build-system reasons, but the app itself shows "FlashView" everywhere)
  - `rustdesk-android-universal` → contains the APK
  - `rustdesk-linux-x86_64` → contains the Linux bundle
- Click each one to download a `.zip`. Unzip and you have your installer.

## Step 5 — Install and try it

### Windows

Double-click `rustdesk.exe`. Windows SmartScreen will warn you because the
binary isn't code-signed. Click **"More info" → "Run anyway"**. The app
launches showing your FlashView branding. (To make this warning go away
permanently, you'd buy a code-signing certificate — about $200/year. Not
required.)

### Android

Copy the APK to your phone (email it to yourself, drop it in Google Drive,
or use a USB cable). Tap the APK on the phone. Android will ask permission
to install from this source — allow it. The app installs as **FlashView**.

### Linux

Make the AppImage executable and run it:

```bash
chmod +x FlashView*.AppImage
./FlashView*.AppImage
```

Or install the `.deb`:

```bash
sudo dpkg -i flashview*.deb
```

---

## Troubleshooting

### "I clicked Actions and don't see anything"

Make sure you pushed all the files (including the hidden `.github/` folder).
GitHub Desktop and the command-line `git add .` both include hidden folders
by default. Verify by looking at the file tree on github.com — you should
see a `.github/workflows/` folder.

### "A job failed with a red ✗"

Look at the failure message:

- **macOS / iOS jobs failed** → expected, ignore. We don't have signing certs.
- **"resource not accessible by integration"** → repo settings issue. Go to
  Settings → Actions → General → "Workflow permissions" → select
  **"Read and write permissions"** → Save. Re-run the workflow.
- **vcpkg / dependency build failed** → click "Re-run failed jobs". These
  builds occasionally hit transient network or cache issues.
- **Out of memory / timeout** → re-run failed jobs. GitHub runners
  sometimes get flaky.

### "I want to update the FlashView name / icon and rebuild"

1. Make your edits in this Replit workspace.
2. In GitHub Desktop, click **Push origin** (or `git push` from CLI).
3. Go to Actions → Run workflow again.

### "I want to build for macOS / iOS too"

You'll need:
- A Mac (the builds require macOS runners, and Apple won't sign on Linux)
- A paid **Apple Developer Program** account ($99/year) for signing certs
- Re-enable the disabled workflow files (rename `.yml.disabled` → `.yml`)
- Add the required signing secrets to GitHub: Settings → Secrets and
  variables → Actions → New repository secret. Required:
  `MACOS_P12_BASE64`, `MACOS_CODESIGN_PASSWORD`, `APPLE_DEV_ID`, etc.

This is non-trivial — happy to walk through it later if you decide to go iOS.

---

## Self-hosting the FlashView servers (optional)

By default the apps connect through RustDesk's public free signaling/relay
servers (rate-limited, shared with other users). If you want your own:

1. Get a small VPS — DigitalOcean / Hetzner / Vultr — $5/month is plenty.
2. Open ports `21115/tcp`, `21116/tcp`, `21116/udp`, `21117/tcp`.
3. SSH in and run:

   ```bash
   wget https://github.com/rustdesk/rustdesk-server/releases/latest/download/rustdesk-server-linux-amd64.zip
   unzip rustdesk-server-linux-amd64.zip
   cd amd64
   ./hbbs -r YOUR.SERVER.IP:21117 &
   ./hbbr &
   cat id_ed25519.pub   # copy this key
   ```

4. In FlashView app → Settings → Network → ID/Relay server → enter your
   server IP and the key from `id_ed25519.pub`. Both your devices need the
   same setting.

You're now running fully on your own infrastructure.

---

## TL;DR

1. Push `flashview/` folder to a public GitHub repo
2. Actions tab → "FlashView - Build" → Run workflow
3. Wait 30–60 min
4. Download the EXE / APK / Linux bundle from the Artifacts section
5. Install on your devices
