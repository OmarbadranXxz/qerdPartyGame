# قرد 🐒

React + Vite + Capacitor.

## Web
    npm install
    npm run dev            # development
    npm run build          # dist/ (host anywhere: Netlify, Vercel, GitHub Pages)
    SINGLE=1 npx vite build --outDir dist-single   # one self-contained index.html

## Android
Option A, no Android Studio: push this folder to a GitHub repo. The "Build Android APK"
workflow builds it; download `qerd-apk` from the Actions tab and install app-debug.apk.

Option B, Android Studio:
    npm install
    npm run android        # builds web + syncs into android/
    npx cap open android   # then Build > Build APK(s)
