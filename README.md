# Resume Roaster

Upload a resume (PDF, DOCX or TXT) and a language model answers in French with a sarcastic critique and three concrete tips.

![Resume Roaster in demo mode: upload button, the notice that the API is unavailable, and the built-in sample critique in French](docs/screenshot.png)

[Version française](README.fr.md) · [API and deployment](docs/deploy.md)

🇫🇷 Déposez un CV, un modèle de langage le critique sans ménagement et donne trois conseils.

## Try it

```bash
git clone https://github.com/Zlarien/resume-roaster.git
cd resume-roaster && npm install
npm start
# Resume Roaster running on http://localhost:7860
```

Open `http://localhost:7860`. Without a key, an upload shows a fixed sample critique marked `[Mode démo]`; the file is not analysed.

For a real analysis, set a Groq key before `npm start`:

Linux, macOS:

```bash
export LLM_PROVIDER=groq GROQ_API_KEY=your_key
```

Windows PowerShell:

```powershell
$env:LLM_PROVIDER="groq"; $env:GROQ_API_KEY="your_key"
```

## How it works

```mermaid
flowchart LR
  A[index.html] -->|file| B[POST /api/roast]
  B --> C[pdf-parse, mammoth or plain text]
  C --> D[Cut to 12,000 characters]
  D --> E{LLM_PROVIDER}
  E --> F[Groq]
  E --> G[OpenAI]
  E --> H[Hugging Face]
  B -.error.-> I[Sample critique in the browser]
```

Read first:

- [server.js](server.js): upload, text extraction, the three providers
- [index.html](index.html): the page and the demo fallback
- [public/index.static.html](public/index.static.html): the same page for separate static hosting

## Tests

There are no automated tests. `npm run check` only checks the syntax of `server.js`:

```bash
npm run check
# > node --check server.js      (no error)
```

## Limits

- The default provider is `groq` (`openai/gpt-oss-120b`). `openai` uses `gpt-6-luna`. Neither was tested with a real key.
- The `huggingface` provider calls `api-inference.huggingface.co`, which did not resolve in December 2026.
- Any server error shows the same sample critique in the page.
- With a key, the resume text is sent to the chosen provider.
- Scanned PDFs have no text layer and are rejected (no OCR). Maximum file size: 6 MB by default.

## Context

Personal project, written in March and April 2026. A coding agent was used (see the commit co-authors).
