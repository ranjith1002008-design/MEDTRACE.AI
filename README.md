# MedTrace AI (front-end demo)

## Run
    docker compose up --build
Open http://localhost:8080 in Chrome. Internet is needed to load three.js.

## Push to GitHub
    git init && git add . && git commit -m "MedTrace AI demo"
    git branch -M main
    git remote add origin https://github.com/<you>/medtrace-ai.git
    git push -u origin main

## Included
3D heart loader, patient form with photo, record-room history, first-aid cards,
rule-based voice assistant (English, Tamil, Malayalam, Telugu, Kannada, Hindi).

## Not included yet
Backend, database, login, OCR, prescription and image analysis, LLM, doctor dashboard.

## Notes
- Demo only, not a medical device. Use made-up data. Records are lost on refresh.
- Translations and first-aid text need review by native speakers and a clinician.
- Voices depend on the device. Chrome speech recognition may send audio to Google.

## Demo login
demo@medtrace.test / Demo@1234 (front-end only, not real security)

## AI
Open Voice assistant > AI settings, pick Gemini or Claude and paste your own API key. It stays in page memory and is never saved; never commit a key. It calls the provider API directly from the browser (no MCP server). For production, move the key to a backend.
