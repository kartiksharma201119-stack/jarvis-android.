# JARVIS Android 1.0

A starter Android app for a Samsung phone. Includes a dark futuristic dashboard, Android speech recognition, British English text-to-speech, and a small set of safe phone commands.

## Important limitations
- Voice recognition starts when you tap the microphone while the app is open. This is not an always-listening wake-word service.
- Android's speech recognizer may use the device's configured speech service and network.
- Text-to-speech uses the installed English (United Kingdom) voice if available. Install/download an English UK voice in Android text-to-speech settings if needed.
- This starter does not yet contain a general-purpose online AI model. Unknown requests receive a transparent fallback response.
- App actions are limited to the commands implemented in `MainActivity.kt`.

## Build an APK using only your phone
1. In Chrome, open https://github.com and sign in or create an account.
2. Create a new **public or private repository** named `jarvis-android`.
3. Extract this ZIP on your phone using My Files (or another archive app).
4. In the GitHub repository, choose **Add file → Upload files**.
5. Upload the contents of the extracted `JARVIS-Android` folder, preserving folder structure. Upload `.github/workflows/android.yml` too. If the GitHub mobile page hides dot-folders, use the browser's **Desktop site** option.
6. Commit the files to the `main` branch.
7. Open the repository's **Actions** tab. Select **Build JARVIS APK** and, if needed, tap **Run workflow**.
8. When the run finishes successfully, open it and download the **JARVIS-debug-apk** artifact. GitHub may require downloading the artifact ZIP and extracting it.
9. Open `app-debug.apk` on your phone. If Android asks, allow Chrome or My Files to **Install unknown apps**, then install it.

## Test commands
Try:
- "Hello Jarvis"
- "What time is it?"
- "What's the date?"
- "Open settings"
- "Open Wi-Fi settings"
- "Open Bluetooth settings"
- "Open YouTube"
- "Open browser"

## British voice
The app requests `Locale.UK` for speech output. Actual voice quality depends on the English (United Kingdom) voice installed on your phone:
Settings → General management → Text-to-speech → Preferred engine / Language / Install voice data (wording varies by One UI version).

## Next development stages
1. Connect a secure AI backend for natural conversations (do not put a private API key directly in a distributable APK).
2. Add a user-configurable wake-word flow that complies with Android background microphone rules.
3. Add more Android intents and explicit confirmation for sensitive actions.
