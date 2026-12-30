# Healora — Vercel + Gemini

## Deploy
1. Extract this ZIP.
2. Upload the extracted project to a GitHub repository. The repository root must contain `index.html`, `api/`, and `vercel.json`.
3. In Vercel, choose Add New → Project and import that GitHub repository. No build command is needed.
4. In Vercel Project → Settings → Environment Variables, add `GEMINI_API_KEY` with your Google AI Studio Gemini API key. Select Production (and Preview if needed).
5. Save, then redeploy the latest deployment so the API can read the key.
6. Open the Production URL and test AI Wound Analysis.

## Notes
- AI requests use `POST /api/analyze` (Vercel Serverless Function).
- The Gemini key stays on the server; do not put it in `index.html`.
- AI output is decision support only, not a diagnosis; a qualified clinician must review it.
- Patient records/photos are stored in this browser/device local storage and are not automatically synced.
- Camera access requires HTTPS and browser permission.
