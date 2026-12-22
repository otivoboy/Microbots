# OTIVO Agent (Native Android — Kotlin + Jetpack Compose)

Production-ready autonomous Android assistant built with Material 3, `AccessibilityService`, `SYSTEM_ALERT_WINDOW` foreground overlay, `SpeechRecognizer` / `TextToSpeech`, DataStore, `EncryptedSharedPreferences`, and a Gemini Observe → Plan → Act loop.

## Open & Build in Android Studio

1. Extract this archive and open the root folder in **Android Studio Ladybug (2024.2+)** or newer.
2. Copy `.env.example` to `.env` and set either `GEMINI_API_KEY` or `OPENROUTER_API_KEY` (with `AI_PROVIDER=auto|gemini|openrouter`).
3. Let Gradle sync (`compileSdk 35`, `minSdk 26`, Kotlin `2.0.21`).
4. Run on a physical Android device or emulator (API 26+).
5. Open **Setup** tab inside the app and enable:
   - **Accessibility Service** (`OTIVO Agent Screen Control`)
   - **Display Over Other Apps**
   - **Microphone**
   - **Gemini / OpenRouter API Key** (falls back to `.env`, or stored locally via AES-256 `EncryptedSharedPreferences`)
6. Return to **Command**, enable **Overlay**, and tap the AI Core Orb or type a task.
