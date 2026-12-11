# خطوة (Khutwa) - Android APK build

No Android Studio needed. GitHub builds the APK for free.

1. Create a free account at github.com and make a new repository (name: khutwa).
2. Click "uploading an existing file" and drag in EVERYTHING from this folder
   (www folder, package.json, capacitor.config.json, and the hidden .github folder).
   If the hidden .github folder won't upload from your phone, use a computer.
3. Open the "Actions" tab. The "Build APK" run starts by itself (about 5 minutes).
4. Open the finished run, scroll to "Artifacts", download "khutwa-apk" (a zip), unzip it.
5. Send app-debug.apk to your phone and install it (allow "install unknown apps").

Next AI: read HANDOFF.md from the earlier chat. The app is in www/index.html.
