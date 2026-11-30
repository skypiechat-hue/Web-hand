# Pocket Tracker

Private daily expense tracker (PKR by default). Fully offline: no accounts, no servers, no analytics.
All data stays in the app on your phone, and the page is blocked from making network requests.

## Get the APK (no Android Studio needed)
1. Create a new GitHub repository and upload everything in this folder (including the hidden `.github` folder).
2. Open the **Actions** tab → **Build Android APK** → **Run workflow**.
3. When it finishes, open the run and download the **pocket-tracker-apk** artifact (a zip containing `app-debug.apk`).
4. Copy the APK to your phone and install it (allow "install unknown apps" when asked).

Keep the repository **private** if you don't want others to see the code.

## Build locally instead
Requires Node 20+, JDK 17 and Android Studio.
```
npm install
npx cap add android
npx cap sync android
npx cap open android   # Build > Build APK(s)
```

## Edit the app
All UI and logic lives in `www/index.html`. Push a change and the workflow rebuilds the APK.

## Your data
Use Settings > Backup before uninstalling the app or switching phones; Settings > Restore brings it back.
