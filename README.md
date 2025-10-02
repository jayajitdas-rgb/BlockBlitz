# Block Blitz (Android-ready)

This package contains a Vite + React + Tailwind web app with Capacitor configuration, ready for Android.

## Quick local build (Android)
1. Install Node.js (16+), npm, Java JDK, and Android Studio.
2. Unzip this project and open a terminal in the folder.
3. Run:
   ```bash
   npm install
   npm run build
   npx cap add android   # creates the android/ native project (only once)
   npx cap copy android
   npx cap open android  # opens Android Studio
   ```
4. In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
5. To sign and publish, use Android Studio's Generate Signed Bundle/APK wizard.

## GitHub Actions (CI)
- Already includes `.github/workflows/android-build.yml`
- Pushing this repo to GitHub will trigger automatic APK builds.
