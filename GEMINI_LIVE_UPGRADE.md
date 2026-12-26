# SORA — Gemini Live 1 upgrade

This branch changes the voice model only; `main` and the existing desktop tool behavior are unchanged. Google lists the previous preview model's earliest retirement as March 31, 2027. Gemini Live 1 supports the same bidirectional WebSocket transport and a Free tier (subject to quotas).

## Test on Windows

Use a separate checkout/virtual environment so your working copy stays intact. Run these commands from PowerShell inside your existing SORA repository:

```powershell
git fetch origin
git worktree add --detach ..\SORA-gemini-live-1 origin/upgrade/gemini-live-1
cd ..\SORA-gemini-live-1
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install --upgrade google-genai
.\.venv\Scripts\python.exe -m py_compile main.py
```

Configure your API key locally using SORA's existing setup (do not commit it or send it in chat). If your config is ignored by Git, the new worktree won't contain it automatically. Run:

```powershell
.\.venv\Scripts\python.exe main.py
```

The default model is `gemini-live-1`. The existing connection, audio format, tools and transcription config are intentionally retained.

## Smoke-test checklist

- Confirm startup reaches “SORA online.”
- Say “Hello, tell me a short fact about Japan” and listen for an audible reply.
- Check both input and output transcripts and test interrupting a reply.
- Try a harmless informational request, such as a weather lookup; do not invoke commands that change files, send messages or alter system settings for this test.
- End/restart the session and make another brief voice request.
- If a model, quota, or voice-config error occurs, capture only the sanitized error and SDK version (never keys or private transcripts).

## Rollback

While the legacy model is still available, run in the same PowerShell session:

```powershell
$env:SORA_LIVE_MODEL = "models/gemini-2.5-flash-native-audio-preview-12-2025"
.\.venv\Scripts\python.exe main.py
```

Return to the new default with `Remove-Item Env:SORA_LIVE_MODEL -ErrorAction SilentlyContinue`.

## Verification status

Python syntax compilation and model selection (default, empty/whitespace and explicit override) passed in an isolated environment. The Windows microphone/speaker, live API authentication, transcripts, voice selection, and tool execution still require a runtime test. No API key was used during preparation; do not merge into main until the checklist succeeds.

References: [Google deprecation schedule](https://aistudio.google.com/docs/deprecations#live-api), [Gemini Live 1 model](https://aistudio.google.com/docs/models/gemini-live-1), [Python SDK](https://googleapis.github.io/python-genai/genai.html).
