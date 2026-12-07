# Grok Model Validator

A small, working single-page app that uses the Grok API to review a model validation report or validation summary and return SR 11-7-style validation findings.

## What it does

Paste a validation report or summary, optionally add the model or use case, and enter a Grok API key. The app calls the Grok API (`POST https://api.x.ai/v1/chat/completions`, model `grok-4`) and returns:

- Findings grouped by severity: Critical, High, Medium and Low, with the evidence in the report and why each finding matters
- Gaps in the validation: what was not tested, documented or evidenced
- Recommended actions, in priority order

## How to run it

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server
```

Then open http://localhost:8000 in your browser.

## Grok API

This app uses the Grok API. You need a Grok API key from xAI. Enter it in the app when prompted. The key is sent only to `api.x.ai` from your browser; it is not stored or sent anywhere else.
