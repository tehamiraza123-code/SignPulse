# SignPulse

**SignPulse** is a real-time, on-device hand gesture recognition Android application built with **Kotlin**, **CameraX**, and **Google MediaPipe Tasks**. Originally presented at a high school researchathon, this project was customized and refined for smoother live inference, cleaner UI/UX, and reliable mobile deployment.

## Overview
This application processes live camera frames (front/back camera via CameraX) as well as gallery images/videos on-device using a MediaPipe `.task` gesture recognition model (`gesture_recognizer.task`) to classify hand gestures with confidence scores.

## Key Features & Customizations
- **On-Device Gesture Inference:** Runs `GestureRecognizer` in `LIVE_STREAM` mode locally on the device using a `.task` model file placed in `app/src/main/assets/`.
- **Confidence & Stability Filtering:** Added a minimum confidence threshold (`MIN_GESTURE_SCORE`) and consecutive-frame consistency check (`STABLE_FRAME_COUNT`) in `CameraFragment.kt` to reduce single-frame flicker and false positives.
- **Custom Branding & Launch Flow:** Rebranded as **SignPulse** with a custom adaptive launcher icon, updated splash screen (`activity_splash.xml`), and streamlined single-launcher `AndroidManifest.xml` configuration.
- **Build & Hardware Testing:** Updated Gradle build configuration for modern Android Studio compatibility and verified on physical Android hardware (Infinix Hot 10).

## Tech Stack
- **Language:** Kotlin
- **Camera:** AndroidX CameraX (`Preview`, `ImageAnalysis`)
- **ML Runtime:** Google MediaPipe Vision Tasks
- **UI & Navigation:** XML Layouts, ViewBinding, AndroidX Navigation Component

## Project Structure
- `app/src/main/java/.../fragment/CameraFragment.kt` — CameraX lifecycle binding, live stream analysis, and gesture score/stability filtering.
- `app/src/main/java/.../GestureRecognizerHelper.kt` — MediaPipe `GestureRecognizer` setup and inference handling.
- `app/src/main/java/.../SplashActivity.kt` — Splash screen flow into `MainActivity`.
- `app/src/main/res/layout/` — Camera, splash, and result UI layouts.

## Acknowledgments
Built on top of the open-source [Google MediaPipe Gesture Recognizer sample](https://developers.google.com/mediapipe/solutions/vision/gesture_recognizer/android) and adapted for real-time gesture recognition exploration.