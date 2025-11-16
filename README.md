# Prompt Builder — Web (Vite) + PWA/TWA Instructions

## Quick start
1. `npm install`  
2. `npm run dev` — run in development  
3. `npm run build` — build production (output in `dist/`)

This project is a minimal Vite + React app containing the Prompt Builder component.

## PWA / TWA (Play Store)
1. Ensure `manifest.json` and `service-worker.js` are present (they are in `public/`).
2. Build the app: `npm run build`
3. Use **Bubblewrap** to create a Trusted Web Activity (TWA) Android app:
   - Install: `npm install -g @bubblewrap/cli`
   - `bubblewrap init --manifest https://your-deployed-site/manifest.json`
   - `bubblewrap build`
   - This produces an Android project you can open in Android Studio to sign and publish.

Alternatively, wrap the web app in a simple WebView shell (React Native or native) — recommended if you need deeper native integrations.

## Notes
- The UI uses plain CSS for simplicity. You can replace with Tailwind by adding Tailwind dependencies and config.
- Dependencies: react, react-dom, framer-motion, lucide-react, vite.
