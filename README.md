# JARVIS 21 — mobile build project

This is a starter Android app for a Samsung phone. It has a dark blue dashboard, Android text-to-speech, tap-to-speak speech recognition (when the phone's recognition service is available), typed commands, basic device information, app launching, and web search.

## Build from a phone with GitHub Actions
1. Upload the contents of this folder into the root of your GitHub repository named `JARVIS21` (including the hidden `.github` folder).
2. Open the repository's **Actions** tab.
3. If GitHub asks, enable Actions.
4. Choose **Build JARVIS 21 APK**, then tap **Run workflow**. A push to `main` also starts a build.
5. When the run finishes, open it and download the `JARVIS21-debug-apk` artifact.
6. Extract the ZIP artifact and install `app-debug.apk`. Android may ask you to allow installs from your browser/files app.

## Important limitations
- The spoken voice uses the voice installed in Android Text-to-Speech settings. You can change it under Settings > General management > Text-to-speech.
- Speech recognition depends on an installed Android recognition service and may need internet. It is tap-to-speak, not an always-listening wake word.
- Offline commands include time, date, battery, help, and launching supported installed apps. Web search needs internet.
- This starter does not contain a full offline AI model or an online AI chatbot connection. No paid AI service or API key is used.
