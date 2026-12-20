# Super Mario 3D World — Android APK Build Package

Zero Android Studio needed! Build an offline, full-screen, auto-landscape Android `.apk` in ~3 minutes using GitHub Actions.

## Features Included
- **12 Handcrafted 3D Adventure & Mystery Worlds** (Mushroom Meadows to Starlight Galaxy)
- **True 3D Interactive World Map** with animated 3D Mario & saved Star Coins (`36` total)
- **Rideable 3D Yoshi** (Flutter Jump + Pink Tongue Attack), **Wing Cap Glide**, **Red Coin Ring Challenge**, **Ground Pound**, **Ledge Grab**, **King Boo**, **Ice Titan**, & **Bowser Boss Storms**
- **Android-Fixed Screen**: `sensorLandscape` auto-rotation, immersive sticky fullscreen (hides status/nav bars), edge-to-edge `100dvh`, dynamic 20:9 camera FOV, and multi-touch thumbstick + 4 action buttons (`RUN`, `POUND`, `FIRE`, `JUMP`)
- **100% Offline APK**: GitHub Actions automatically bundles `three.min.js` inside the APK!

## How to Build Your APK (3 Easy Steps)
1. Create a new GitHub repository (e.g., `super-mario-3d-apk`) and upload all files from this ZIP (keeping `.github/workflows/build-apk.yml` and `www/index.html` intact).
2. Open the **Actions** tab in your GitHub repo — the **Build Android APK** workflow starts automatically!
3. Once the green checkmark appears (~3 minutes), click the run → scroll to **Artifacts** → download **Super-Mario-3D-World-APK**, unzip, and install `app-debug.apk` on your Android phone!
