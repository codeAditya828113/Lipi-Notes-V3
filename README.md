# Lipi Notes

A tablet-optimized Android note-taking and digital ink application built with **Kotlin** and **Jetpack Compose**, featuring fluid stylus handwriting, PDF annotation, Gemini AI-powered search and organization, audio transcription, and cloud backup.

---

## Key Features

- **Fluid Stylus Handwriting & Canvas**: Low-latency digital ink engine with customizable pens, pencils, highlighters, laser pointer, fading strokes, lasso selection, shape recognition, and image/tape tools.
- **PDF Annotation**: Import, view, and annotate PDF documents directly within notebooks.
- **Custom Templates & Covers**: Support for custom page templates and notebook covers.
- **Gemini AI Integration**: AI-assisted search, handwriting organization, and smart workflows powered by Firebase AI / Gemini API.
- **Audio Transcription**: Record and transcribe audio alongside handwritten notes.
- **Cloud Sync & Backup**: Firebase Authentication (Google Sign-In via Credential Manager), Cloud Firestore sync, and Google Drive backup support.
- **Security**: Biometric lock support and Firebase App Check (reCAPTCHA).

---

## Tech Stack

- **Language & UI**: Kotlin `2.0.21`, Jetpack Compose (Material 3), Navigation Compose, Coil
- **Local Persistence & Background Work**: Room (`2.7.0` with KSP), DataStore Preferences, WorkManager, Kotlin Coroutines
- **AI & Cloud**: Firebase (`firebase-auth`, `firebase-firestore`, `firebase-ai`, `firebase-appcheck-recaptcha`), Credential Manager / Google Identity, Secrets Gradle Plugin
- **Media & Networking**: CameraX, Retrofit, Moshi, OkHttp
- **Testing & CI**: JUnit 4, Espresso, Robolectric, Roborazzi (screenshot testing), GitHub Actions (`build-apk.yml`)
- **Android SDK**: `minSdk 24` · `targetSdk 36` · `compileSdk 36` · Java 11

---

## Prerequisites

- **Android Studio** (Ladybug or newer) with JDK 11+
- **Android SDK 36**
- A **Firebase** project (`google-services.json`) and a **Gemini API** key

---

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/codeAditya828113/Lipi-Notes-V3.git
cd Lipi-Notes-V3
```

### 2. Configure environment variables
Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```

```env
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_OAUTH_CLIENT_ID=your_oauth_client_id.apps.googleusercontent.com
```

### 3. Add Firebase configuration
Place your `google-services.json` inside the `app/` directory (downloaded from the Firebase Console).

### 4. Build & run
- Open the project in Android Studio and run on a tablet/emulator, or build via Gradle:
```bash
./gradlew assembleDebug
```

---

## Testing

Run unit and Roborazzi screenshot tests:
```bash
./gradlew testDebugUnitTest
```
