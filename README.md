# AI DUO

A Ukrainian-language Next.js app that sends one task to OpenAI and Gemini independently, asks each model to review the other's answer, then asks OpenAI to synthesize a final result.

## Environment variables

Set these in Vercel Project Settings → Environment Variables:

- `OPENAI_API_KEY` — OpenAI API key
- `GEMINI_API_KEY` — Gemini API key
- `OPENAI_MODEL` — optional; default `gpt-6.3-astra`
- `GEMINI_MODEL` — optional; default `gemini-3.8-flash`

Never commit real API keys to GitHub or expose them with a `NEXT_PUBLIC_` prefix. Keys are read only by the server route.

## Run locally

```bash
npm install
cp .env.example .env.local
# Put your real keys in .env.local
npm run dev
```

Open http://localhost:3000.

## Deploy

Import this repository into Vercel. Add the environment variables in Project Settings → Environment Variables, then redeploy.

## Notes

Each analysis currently makes five model requests: two independent analyses, two cross-reviews, and one synthesis. API usage may incur charges. The models do not share hidden reasoning; they only receive the task and each other's written answers.
