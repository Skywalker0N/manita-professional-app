# MANITA Professional — Android

Android WebView wrapper around the current MANITA local inventory demo.

## Build APK
1. Upload all files and folders in this project to the GitHub repository's `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build MANITA APK** and run the workflow (or wait for the push build).
4. Open the completed workflow run, find **Artifacts**, and download `MANITA-Professional-APK`.
5. Unzip the artifact and install `app-debug.apk` on Android.

## Important
This is a local/offline first version. Data is stored on the device in WebView local storage. It does not synchronize between devices and is not yet a server-based multi-user system. Keep regular JSON backups. QR generation/scanning is not implemented in this demo yet.
