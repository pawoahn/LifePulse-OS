# LifePulse OS

**LifePulse OS** is an **offline-first, zero sign-up Personal Assistant** that keeps all your data privately on your device—no accounts, no cloud tracking. Track your **Goals & Habits**, **Auto-Amortization EMIs**, **Lent Money Ledger**, **Recurring Bills**, **WhatsApp/SMS Payment Reminders**, and **Quick Notes** in one clean app, with Dark/Light themes and multi-currency support (`INR`, `USD`, `EUR`, `GBP`, `AED`).

---

## Download & Install

### Android (`.apk`)
1. **[Download Latest Android APK](https://github.com/pawoahn/LifePulse-OS/releases/latest)** — grab **`app-debug.apk`** from the **Assets** section.
2. Tap the downloaded **`app-debug.apk`** file on your Android phone.
3. If prompted, allow **"Install unknown apps"** for your browser or file manager, then tap **Install**.

### iPhone / iPad (iOS)
- **Recommended (Zero Setup):** Use the **Web App (Add to Home Screen)** option in Safari below—it installs instantly and works full-screen and offline with no certificates required.
- An unsigned `.ipa` can also be built from source using macOS with Xcode or a cloud CI service like Codemagic (see the developer section at the bottom).

### Web App (Android, iPhone & Desktop)
**[Open Live Web App](https://lifepulse-os-liard.vercel.app)**

- **Android Chrome:** Open the link → Menu (`⋮`) → **Add to Home screen**.
- **iPhone / iPad Safari:** Open the link → **Share** → **Add to Home Screen**.
- **Desktop:** Open directly in any modern browser (or install it as an app from the address bar).

---

## How to Use

### First-Time 5-Step Tutorial
A quick 5-step walkthrough launches automatically the first time you open LifePulse OS, covering offline storage, goals, EMIs, WhatsApp reminders, and backups. You can reopen it anytime by tapping **Guide** in the top header.

### Adding Goals & Habits
1. Open the **Goals** tab.
2. Enter a goal title, a numeric target, and a unit (for example, `videos`, `hrs`, or `modules`).
3. Tap **+ Add Goal**, then use **+1** / **-1** to update your progress bar in one tap.

### Auto-Amortization EMI Tracking
1. Open the **EMIs** tab.
2. Enter the **Loan Name**, **Principal**, **Interest % / yr**, **Tenure (months)**, and **EMIs Paid** so far.
3. Tap **+ Add Loan / EMI**—LifePulse OS automatically calculates your monthly EMI and remaining months.
4. Tap **Mark Paid** each month to keep your remaining tenure up to date.

### WhatsApp / SMS Reminders with UPI ID
1. Go to **More → Preferences & Backup**.
2. Select your **Default Currency** (`INR`, `USD`, `EUR`, `GBP`, or `AED`) and enter **Your UPI ID** (for example, `example@okaxis`).
3. Open the **Lent** tab and add a record with the person's name, amount, optional phone number, and reason/due date.
4. Tap **WhatsApp Remind** to open a pre-filled reminder message containing the amount, note, and your UPI ID—or tap **Mark Settled** once repaid.

### Bills & Quick Notes
- **Recurring Bills:** Add monthly bills and subscriptions under **More → Recurring Bills & Subscriptions**.
- **Quick Notes:** Save thoughts, UPI IDs, or quick reminders in **Home → Quick Scratchpad**.

### Optional 4-Digit PIN Lock
To protect your data on launch, go to **More → Preferences & Backup → Local 4-Digit PIN Lock** and enter a 4-digit PIN. Leave the field blank to disable the PIN lock.

### Data Backup & Upgrades
Because everything is stored locally on your device, always back up your data before upgrading to a newer version or switching devices:
- **Export:** Go to **More → Export JSON Backup** to download a `.json` backup file.
- **Restore / Upgrade:** Open the new version and tap **More → Import JSON**, then select your saved backup file.

---

<details>
<summary>Developer Build & Deployment Instructions</summary>

- **Install dependencies:** `npm install`
- **Build Android:** `npx cap add android && npx cap sync android` (open in Android Studio with `npm run android`)
- **Build iOS:** `npx cap add ios && npx cap sync ios && npx cap open ios` (requires macOS + Xcode or Codemagic)
- **Web hosting:** `vercel.json` is pre-configured to serve `www/` as a static site on Vercel.

</details>
