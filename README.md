# HomeOS TV Launcher (Abans 65" Android TV + Magcubic HY300)

This is a **complete, zero-dependency native Android TV Launcher project** that wraps HomeOS into a tiny (~1–2 MB), fast, installable `.apk` file with **real native Android app discovery, real app icons, remote D-pad navigation, default Home Launcher support, and projector tools**.

---

## Option 1: Build the `.apk` in the Cloud (Easiest — No Android Studio Needed!)

Works directly from your browser on **any PC or phone** (no Windows 11/Android Studio needed):

1. Extract this `.zip` file. (Make sure `.github`, `app`, `build.gradle`, `settings.gradle` are at the top level.)
2. Go to [https://github.com/new](https://github.com/new) and create a new repository (e.g., `homeos-tv-launcher` — Public or Private).
3. Click **uploading an existing file** and drag ALL extracted files & folders from this zip directly into the repository root.
   - *Tip:* If GitHub's browser uploader ignores the hidden `.github` folder, click **Add file → Create new file**, name it `.github/workflows/build-apk.yml`, and paste the contents of `.github/workflows/build-apk.yml` from this zip!
4. Click **Commit changes**.
5. Open the **Actions** tab → click **Build HomeOS TV Launcher APK** → wait ~2–3 minutes for the green checkmark ✅.
6. Under **Artifacts**, click **HomeOS-TV-Launcher-APK** to download `HomeOS-TV-Launcher.apk`!

---

## Option 2: Build Locally in Android Studio (If Installed)

1. Extract this zip and open the folder in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Grab the output file from `app/build/outputs/apk/debug/app-debug.apk`.

---

## Customizing the UI (Optional)

The project includes a native-bridged `app/src/main/assets/index.html` out of the box that reads **real installed apps and icons** via `window.AndroidTV`.
- If you want to use your earlier web canvas `index.html` instead, simply overwrite `app/src/main/assets/index.html` before pushing to GitHub / building!

---

## Installing & Setting as Home Launcher

1. Copy `HomeOS-TV-Launcher.apk` to a USB drive (or send it wirelessly via **Send Files to TV** / **LocalSend**).
2. On your **Abans 65" Android TV** or **Magcubic HY300**, enable **Install unknown apps** for your File Manager and open the APK to install.
3. Open **HomeOS** → go to **Settings → Set HomeOS as Default Home** (or press the **Home** button on your remote and select **HomeOS → Always**).
4. **Remote Shortcuts:**
   - **D-Pad Arrows**: Navigate across rows & tabs
   - **OK / Enter**: Launch app
   - **Menu button (or `E`)**: Pin / Unpin favorite app or open Android App Info
   - **Back**: Close modal / return to For You tab
   - **`S` (keyboard)**: Quick search installed apps
