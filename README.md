s# fit-roast-2.0.
# Fit Roast 2.0 🔥

A responsive React PWA prototype with separate pages:
- Dashboard
- AI food photo scanner (backend + OpenAI vision API)
- Smart steps (foreground phone motion sensor where supported; manual entry)
- Weight goal planner and check-in history
- AI Roast Buddy (backend + OpenAI chat API; friendly offline fallback)
- Custom avatar
- Progress overview

## Requirements
- Node.js 18+ (20 LTS recommended)
- npm
- Chrome/Edge for development
- HTTPS in production for PWA install, camera and Bluetooth APIs

## Run locally
Open this folder in VS Code. In terminal:
```bash
npm install
cp .env.example .env
```
Edit `.env` and add your OpenAI API key if you want live AI features. Keep this file private and never put the API key in React/frontend code.

Run the API in terminal 1:
```bash
npm run server
```
Run the website in terminal 2:
```bash
npm run dev
```
Open the Vite URL printed (usually http://localhost:5173).

If you do not configure an API key, the app still runs; the buddy uses a safe fallback and photo scanning displays a manual-entry prompt.

## Build for hosting
```bash
npm run build
```
Deploy `dist/` to a static host (Vercel/Netlify) and deploy `server/` as a Node service. Configure the frontend host to proxy `/api` to the backend, or change fetch URLs to your deployed API origin and enable restricted CORS. Set the environment variables on the backend host, not in the frontend.

## PWA install
Serve over HTTPS, open the site in Chrome/Edge, then use the browser's Install App option. On iOS Safari use Share > Add to Home Screen. The service worker caches the app shell; API features require internet.

## Device tracking reality check
### Phone steps
The prototype uses `DeviceMotionEvent` in the foreground only and a basic acceleration threshold. It is experimental and may over/under-count, and browsers may require a user gesture and motion permission. It will not reliably count in the background or when the page is closed. Do not use it as a medical or safety device.

For production-quality Android background tracking, create a native Android companion or app and read step data through Health Connect (with user permission) or the watch manufacturer's supported SDK/API. On iOS, use a native iOS app with HealthKit/Core Motion permissions. A PWA cannot directly access HealthKit or Health Connect as a universal cross-platform interface.

### Bluetooth
The Web Bluetooth button requests nearby device selection where supported (typically Chromium browsers on HTTPS). This sample discovers/connects to a device but does not extract proprietary step totals. Generic Bluetooth GATT services do not provide a universal smartwatch step-count characteristic. Heart Rate Service (0x180D) is standardized; step/activity history is usually vendor-specific or exposed through Health Connect / HealthKit / vendor cloud APIs. Do not promise compatibility with every band.

For reliable multi-device sync, choose one:
1. Android Health Connect for Android health sources; obtain runtime permissions and read steps/weight.
2. Apple HealthKit via a native iOS companion; request HealthKit permissions.
3. Vendor integrations (e.g. Fitbit, Garmin, Samsung) using their official developer APIs/SDKs and OAuth, subject to access approval and scopes.
Deduplicate by source/device and timestamp to avoid counting the same steps twice.

## AI integration
- `POST /api/buddy`: calls OpenAI chat completions.
- `POST /api/food-scan`: sends an uploaded food image to a vision-capable model and requests estimated calories/macros.
- API key stays on the Node server. Add authentication, rate limiting, request logging controls, privacy notice, deletion/export controls and abuse protection before public launch.
- Food image estimates depend on portion size, ingredients and camera angle. Always let users edit the result.

## Weight and nutrition safety
The planner stores current weight, goal weight, a target date and dated check-ins. It does not predict guaranteed weight change or prescribe a weight-loss rate. Calorie estimates are approximate and should not be treated as medical advice.

## Current prototype limitations
- Browser localStorage only: data is per browser/device and is not synced between devices. Add user accounts + database for cloud sync.
- Steps are foreground approximate sensor counts or manual entries; not background pedometer quality.
- Bluetooth device discovery is a connection demo, not a general step-data importer.
- Avatar accessories are cosmetic.
