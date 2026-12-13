# Nova v1.1 — Android-friendly personal AI prototype

Nova is a minimal, installable web-app prototype designed to run on Android phones, including the Samsung Galaxy A07 4G.

## Included now
- Minimal ChatGPT-style chat interface
- Light/dark theme toggle
- Automatic online/offline status indicator
- Offline starter responses (not a full local language model)
- Device-local memory using browser storage
- Voice input where the browser supports Web Speech
- Conversation export as a text file
- PWA service worker to cache the app shell for offline opening

## Important: what is not connected yet
- Online AI is not connected until you provide a secure backend endpoint.
- Offline mode currently uses a small set of built-in responses. It is **not** a full offline AI model.
- Male spoken replies, image generation, and PDF/document generation are not implemented yet.
- Memory is stored only in this browser on this device. Clearing browser site data can erase it.

## Try it on Android
1. Extract the ZIP.
2. Upload the `Nova_v1` folder to a static HTTPS host you control (for example, a trusted static web host).
3. Open the HTTPS address in Chrome on your phone.
4. Use Chrome's menu and choose **Install app** or **Add to Home screen** if offered.
5. Open Nova from the new home-screen icon. After the first successful load, the app shell can reopen offline.

A service worker generally requires HTTPS or localhost. Opening `index.html` directly from a file manager will not enable full PWA/offline installation.

## Connect an online AI safely
The browser app expects a backend URL stored under the localStorage key `nova_backend_url`. The backend must accept:
```json
{"message":"Hello","history":[],"memory":"..."}
```
and return:
```json
{"reply":"Hello! I'm Nova."}
```

Do not put a private API key in `app.js`, HTML, or any file shipped to the phone. A backend server must keep API credentials secret, apply usage limits, and validate requests. Ask a trusted adult to help set up hosting, billing, and API access. Do not share passwords or API keys in chat.

## Turning it into a native Android app
This prototype is a PWA and can be installed from a supported browser. A native APK/AAB can be built later by wrapping the web app with an Android project (for example, Capacitor), testing it on the target phone, and signing it. Google Play publishing requires an eligible developer account and compliance with current Play policies.

## Next development steps
1. Add a secure online AI backend.
2. Add a small downloadable local language model after checking phone storage/RAM and performance.
3. Add male text-to-speech and robust speech input.
4. Add image generation and document export through secure services.
5. Package and test a native Android build.


## v1.1 update
- Nova's public identity no longer announces or displays the creator's name. It introduces itself simply as Nova, your personal AI assistant.
