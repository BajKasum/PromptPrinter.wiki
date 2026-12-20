# Self-hosting

The web app also runs without the services behind promptprinter.app: no Upstash, Turnstile or Resend, with your own model through OpenAI's chat interface (`/v1/chat/completions`). The default is [Ollama](https://ollama.com); any other server with this interface works too (LM Studio, llama.cpp, vLLM, OpenRouter).

You need **Node 24**, **Docker** (for the local Supabase stack) and a **model server**. The full guide with production build, Docker image and reverse proxy is in [docs/SETUP.md, "Self-hosting"](https://github.com/BajKasum/PromptPrinter/blob/main/docs/SETUP.md#self-hosting); this page is the short version.

## 1. Model

```bash
ollama pull qwen3
```

Ollama then listens on `http://localhost:11434`. For another server, point `LLM_BASE_URL` to its base address (LM Studio: `http://localhost:1234/v1`) and set `LLM_API_KEY` only if it asks for a key.

## 2. Code and database

```bash
git clone https://github.com/BajKasum/PromptPrinter.git
cd PromptPrinter
npm ci
npx --yes supabase@2.119.0 start
npx --yes supabase@2.119.0 status -o env
```

The local stack brings Postgres, auth, storage and a mail inbox, built from `supabase/migrations/`. `status -o env` shows `API_URL`, `ANON_KEY` and `SERVICE_ROLE_KEY`.

## 3. Environment

```bash
cp .env.example .env.local
```

Enter these values in `.env.local` and leave the other lines of the template empty:

```bash
SELF_HOSTED=1
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=<ANON_KEY from supabase status>
SUPABASE_SERVICE_ROLE_KEY=<SERVICE_ROLE_KEY from supabase status>
NEXT_PUBLIC_APP_URL=http://localhost:3000
API_KEY_ENCRYPTION_SECRET=<output of: node -e "console.log(require('crypto').randomBytes(32).toString('base64'))">
LLM_BASE_URL=http://localhost:11434/v1
LLM_MODEL=qwen3
```

`ZAI_API_KEY` and `GEMINI_API_KEY` stay empty, otherwise they would take precedence over your endpoint.

## 4. Start

```bash
npm run dev
```

Open `http://localhost:3000`, create an account and chat.

## What the switch `SELF_HOSTED=1` changes

| | promptprinter.app | with `SELF_HOSTED=1` |
|---|---|---|
| Upstash | required in production | optional, the rate limit counts in the memory of the process |
| `LLM_BASE_URL` | a public https address only | also `localhost`, your own network, the Docker host |
| Plan | three free prompts, then your own key | every account chats on your model, without a free allowance |

The hourly limit per account stays, and so does the block on local addresses for endpoints that users enter themselves. On Vercel the switch refuses to start.

## Good to know

- **One process.** The switch is meant for a single installation (`npm run dev`, `npm start` or the Docker image). Several instances would need Upstash.
- **Whoever signs up chats on your model.** If the installation is reachable from the internet, turn sign-up off once your accounts exist (`enable_signup = false` in `supabase/config.toml` or in the Supabase dashboard).
- **The quality** of the prompts depends on the model. Small local models have not been measured yet.

Back to the [start page](Home).
