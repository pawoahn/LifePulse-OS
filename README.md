# LifePulse OS — Vercel Web App + Auto APK + iOS Package

## 1. Host Web App on Vercel (Instant)
1. Upload this folder to a new GitHub repository.
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import the repo.
3. Click **Deploy** (Vercel automatically reads `vercel.json` and serves `www/`).
4. Open the live Vercel URL on your phone:
   - **Android Chrome:** Menu → **Add to Home screen**
   - **iPhone Safari:** Share → **Add to Home Screen**

## 2. Get Installable Android `.apk` (Zero Local Setup)
1. Once pushed to GitHub (`main` branch), go to your repository's **Actions** tab.
2. Wait ~2–3 minutes for **Build Android APK** to finish.
3. Open the completed run and download **`LifePulse-OS-Debug-APK`**.
4. Transfer the `.apk` to your Android phone and tap to install.

## 3. Build Apple iOS `.ipa`
1. Requires macOS with Xcode (or a cloud CI service like Codemagic / Ionic Appflow).
2. Run:
   ```bash
   npm install
   npx cap add ios
   npx cap sync ios
   npx cap open ios
   ```
3. In Xcode, select your Apple Developer Team under **Signing & Capabilities** → **Product → Archive**.
