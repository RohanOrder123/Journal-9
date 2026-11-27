Upload EVERYTHING in this zip to the ROOT of your GitHub repo and keep the folder names:
  .github/workflows/build.yml     (the workflow)
  tests/piper-mock.js             (the workflow runs it if present)
  all other files in the root

NOT in this zip (they were never given to Claude). Keep the copies already in your repo:
  manifest.json
  icon-192.png  icon-512.png  icon-maskable-512.png
  assets/icon.png   (optional launcher icon)
  package-lock.json (after a run, download the "package-lock" artifact and upload it once)
  tests/nlu-quick.js  tests/va-tests.js   (optional; skipped if missing)

rc-debug.keystore must stay the same file. The APK is signed with it, so a new APK can install over the old one only if the old one was signed with the same key.
Do NOT upload piper-entry.js (no longer used).
Changed in v4: SherpaTtsPlugin.java and va-piper.js (new Speed tune button). After installing the new APK open the speaker icon > Speed tune once.
Changed in v5: new branding files (splash-rc.jpg, brand-rc.png, icon-*.png, native/res/ folder, branding/ originals), index.html and sw.js. Upload the native folder with its sub-folders.
Windows note: .github is a hidden-looking folder; upload by drag-and-drop of the whole unzipped folder on github.com (Add file > Upload files).
