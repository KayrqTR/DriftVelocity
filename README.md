# Drift & Velocity

Android + Node.js starter project for the Drift & Velocity vehicle-replacement workflow.

## What this build does

- Android UI: Marka, Model, Araç Rengi, Plaka
- Sends a generation request to the backend
- Backend keeps the master reference video
- Backend researches the requested vehicle with Gemini + Google Search
- Backend uploads the master video to Gemini Files API
- Backend calls Gemini Omni Flash video editing with an explicit "edit only the vehicle" instruction
- Backend returns the generated MP4 URL to the Android app
- GitHub Actions builds a debug APK

## Important

The real video editing operation requires a Gemini API key and a region/account where uploaded-video editing with Gemini Omni Flash is available.

Set the backend environment variable:

`GEMINI_API_KEY=...`

For local development:

```bash
cd backend
npm install
npm start
```

Then set the Android backend URL in:

`android/app/build.gradle.kts`

For a phone on the same Wi-Fi as your computer, use the computer's LAN IP, e.g. `http://192.168.1.20:8080/`.

For a deployed HTTPS backend, use that HTTPS URL.

## GitHub

Push this repository to GitHub. The workflow at `.github/workflows/build-apk.yml` builds the debug APK and uploads it as an artifact.

Standard GitHub-hosted runners are free for public repositories. Private repositories have included minutes depending on the plan.

## Current generation model

Backend uses:

`gemini-omni-flash-preview`

for uploaded-video editing.

Vehicle research uses a Gemini model with the built-in `google_search` tool.

The model identifiers are isolated in `backend/src/config.js` so they can be changed without touching the Android app.
