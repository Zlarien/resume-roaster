# API and deployment

## Environment variables

| Variable | Default |
|---|---|
| `LLM_PROVIDER` | `groq` (also `openai`, `huggingface`) |
| `GROQ_API_KEY`, `GROQ_MODEL` | model: `openai/gpt-oss-120b` |
| `OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_BASE_URL` | model: `gpt-6-luna` |
| `HF_API_KEY`, `HF_MODEL` | model: `meta-llama/Llama-3.1-8B-Instruct` |
| `PORT` | `7860` |
| `MAX_FILE_SIZE_MB` | `6` |
| `CORS_ORIGIN` | `*` |

## API

`GET /health` returns `{"ok":true,"provider":"..."}`.

`POST /api/roast`, `multipart/form-data` with a `resume` file, returns `{"feedback":"...","meta":{"provider":"...","model":"..."}}`. The system prompt is set by the server.

## Hugging Face Spaces (Docker)

1. Create a Docker Space.
2. Push this repository to it, with this block at the very top of the Space `README.md`:

```yaml
---
title: Resume Roaster
emoji: 🔥
colorFrom: red
colorTo: orange
sdk: docker
app_port: 7860
---
```

3. In the Space settings, add `LLM_PROVIDER` and the matching API key as secrets.

## Static front end on another host

Serve `public/index.static.html`, set `window.RESUME_ROASTER_API_BASE = "https://your-api-domain.com"` before its script, and set `CORS_ORIGIN` on the server to the site's address.

## Keys

Keep keys in the environment or in host secrets. Never commit a `.env` file.
