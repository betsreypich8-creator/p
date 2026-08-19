# គេហទំព័ររបាយការណ៍ខ្មែរ (Khmer Report App)

A web app for writing formal reports in Khmer, recording meeting audio, and turning it into a Khmer-style report with AI.

## Features
- **Khmer reports** — two official templates: ពិធីសារកិច្ចប្រជុំ (meeting minutes) and របាយការណ៍ការងារ (work report), with the national header (ព្រះរាជាណាចក្រកម្ពុជា / ជាតិ សាសនា ព្រះមហាក្សត្រ).
- **Audio recording** — record a meeting in the browser (MediaRecorder), store and play it back.
- **Khmer speech-to-text** — transcribe recordings to Khmer. Two options: local Khmer Whisper (free, offline) or OpenAI `gpt-4o-transcribe`.
- **AI drafting** — generate a structured Khmer draft from the transcript, then edit it. Two options: local LLM (Ollama) or `gpt-4o-mini`.
- **Document upload** — upload a `.docx` / `.pdf` / `.txt` / `.md` file and AI formats it into a Khmer report automatically.
- **AI chat assistant** — floating chat inside the editor to fix wording/grammar, restructure, summarize, or ask questions about the report.
- **Language selection** — transcribe in Khmer (`km`), English (`en`), or auto-detect (`auto`).
- **Print / PDF** — clean A4 print output with self-hosted Khmer fonts.
- **Correct Khmer rendering** — self-hosted Noto Sans Khmer / Battambang / Moul fonts, tall line-height (2) so subscript stacks (coeng) never clip, real bold weights (no synthetic bold), no letter-spacing on Khmer, `lang="km"` for proper word breaking.

## Tech stack
- Frontend: React + Vite (`client/`)
- Backend: Node + Express + SQLite (`better-sqlite3`) (`server/`)
- AI (choose one):
  - **Local (free, offline):** Ollama LLM (`yxchia/seallms-v3-7b`, top Khmer 7B model) for drafting/chat + a Python `faster-whisper` sidecar with `Tnaot/whisper-large-v3-khmer-ct2` (multilingual Whisper large-v3, auto-detects Khmer vs English) for transcription.
  - **OpenAI:** `gpt-4o-transcribe` + `gpt-4o-mini` (requires a paid API key).

## Prerequisites
- Node.js 18+
- For the **local** AI option: [Ollama](https://ollama.com) installed, and Python 3.10+.

## Setup

### Option A — Local AI (free, no account, offline)
```bash
npm install

# 1) Ollama for report drafting (SeaLLMs v3 — best local Khmer LLM)
brew install ollama
ollama pull yxchia/seallms-v3-7b:Q4_K_M

# 2) Copy the env file and make sure AI_PROVIDER=local
cp server/.env.example server/.env

# 3) One-time ASR setup (creates a Python venv; the transcription model is
#    downloaded & cached from HuggingFace on the first transcription)
npm run asr:setup

# 4) Optional, only if you want a Khmer-finetuned model: convert
#    metythorn/whisper-large-v3-turbo from PyTorch to CTranslate2
#    (torch + transformers + ctranslate2 needed in server/asr/.venv)
npm run asr:convert
```

### Option B — OpenAI (cloud, paid)
```bash
npm install
cp server/.env.example server/.env
# edit server/.env: set AI_PROVIDER=openai and add your key:
#   OPENAI_API_KEY=sk-...
```

## Run (development)
```bash
# With local AI (starts server + client + ASR sidecar):
npm run dev:ai

# Or, without AI services (or with OpenAI):
npm run dev
```
- Frontend: http://localhost:5173
- API: http://localhost:4000 (frontend proxies `/api`)
- ASR sidecar: http://localhost:4100

If running `npm run dev` separately, start the ASR sidecar with `npm run asr` in another terminal.

## Build & run (production)
```bash
npm run build
npm start
```
Then open http://localhost:4000 (the server serves the built frontend).

## How to use
1. Open the app — the home page explains the capabilities (upload document, record voice, Khmer+English transcription, AI assistant). Use **+ របាយការណ៍ថ្មី** to pick a template, or upload a document in the hero box.
2. Fill in document info in the sidebar (លេខឯកសារ, កាលបរិច្ឆេទ, ទីតាំង...).
3. Record the meeting audio (🎙) in the sidebar.
4. Pick a language (ខ្មែរ / អង់គ្លេស / ស្វ័យប្រវត្តិ) and click **បំប្លែងជាអត្ថបទ** to transcribe.
5. Click **បង្កើតសេចក្តីព្រាងរបាយការណ៍** to auto-fill the document, then edit.
6. Use the **💬 AI ជំនួយ** floating chat to fix wording/grammar, restructure, or summarize.
7. Click **បោះពុម្ព / PDF** to export.

## Notes
- Reports and audio are stored locally on your machine in `server/data/` (SQLite DB + audio files).
- **Local AI:** fully free and works offline. The first transcription downloads & loads the model (~1.4GB, `Tnaot/whisper-large-v3-khmer-ct2`) and is slower; later ones run on your CPU (int8). Pick the language in the sidebar — **ស្វ័យប្រវត្តិ (auto)** detects whether the meeting is Khmer or English; choosing ខ្មែរ biases the model toward Khmer script. Draft quality with `yxchia/seallms-v3-7b` is the best local option for Khmer — you can switch `LOCAL_DRAFT_MODEL` in `server/.env` to try others. No length limits on recordings.
- **OpenAI:** a meeting of ~30 minutes costs roughly $0.18 in transcription. Recordings longer than ~25 minutes may need to be split (OpenAI per-request limit).
# p
