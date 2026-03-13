# FaceSwap Android App 📱

A face swap Android app built with Kotlin + Google ML Kit.

## Features
- Pick any 2 photos from gallery
- ML Kit detects faces automatically
- Eye-landmark alignment for accurate swap
- Oval feathered blending for natural look
- Skin color correction
- Save to gallery or share

## Setup in Android Studio

1. Open Android Studio → "Open an Existing Project" → select this folder
2. Edit `local.properties` → set your SDK path:
   ```
   sdk.dir=C:\\Users\\YourName\\AppData\\Local\\Android\\Sdk  (Windows)
   sdk.dir=/Users/YourName/Library/Android/sdk               (Mac)
   ```
3. Click "Sync Now" when prompted for Gradle sync
4. Connect your Android phone (enable USB Debugging in Developer Options)
5. Click ▶ Run

## Requirements
- Android Studio Hedgehog (2023.1.1) or newer
- Android device / emulator with API 24+ (Android 7.0+)
- Internet connection for first build (downloads ML Kit)

## How It Works
1. **Face Detection** — ML Kit detects faces + landmarks (eyes, nose, mouth)
2. **Alignment** — Uses eye positions to rotate/scale face for alignment
3. **Blending** — Oval radial gradient mask for seamless feathered edges
4. **Color Correction** — Matches skin tone between source and target

## Tips for Best Results
- Use clear, well-lit front-facing photos
- Higher resolution = better output
- Avoid heavy shadows or sunglasses
