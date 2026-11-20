# Selbst betreiben

Die Web-App läuft auch ohne die Dienste von promptprinter.app: ohne Upstash, Turnstile und Resend, mit einem eigenen Modell über die Chat-Schnittstelle von OpenAI (`/v1/chat/completions`). Standard ist [Ollama](https://ollama.com); jeder andere Server mit dieser Schnittstelle geht auch (LM Studio, llama.cpp, vLLM, OpenRouter).

Du brauchst **Node 24**, **Docker** (für den lokalen Supabase-Stack) und einen **Modell-Server**. Die ausführliche Anleitung mit Produktions-Build, Docker-Image und Reverse Proxy steht in [docs/SETUP.md, "Selbst betreiben"](https://github.com/BajKasum/PromptPrinter/blob/main/docs/SETUP.md#selbst-betreiben); diese Seite ist die Kurzfassung.

## 1. Modell

```bash
ollama pull qwen3
```

Ollama hört danach auf `http://localhost:11434`. Bei einem anderen Server zeigt `LLM_BASE_URL` auf seine Basis-Adresse (LM Studio: `http://localhost:1234/v1`), `LLM_API_KEY` nur, wenn er einen Key verlangt.

## 2. Code und Datenbank

```bash
git clone https://github.com/BajKasum/PromptPrinter.git
cd PromptPrinter
npm ci
npx --yes supabase@2.119.0 start
npx --yes supabase@2.119.0 status -o env
```

Der lokale Stack bringt Postgres, Anmeldung, Speicher und ein Postfach mit, gebaut aus `supabase/migrations/`. `status -o env` zeigt `API_URL`, `ANON_KEY` und `SERVICE_ROLE_KEY`.

## 3. Umgebung

```bash
cp .env.example .env.local
```

In `.env.local` eintragen, die übrigen Zeilen der Vorlage leer lassen:

```bash
SELF_HOSTED=1
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=<ANON_KEY aus supabase status>
SUPABASE_SERVICE_ROLE_KEY=<SERVICE_ROLE_KEY aus supabase status>
NEXT_PUBLIC_APP_URL=http://localhost:3000
API_KEY_ENCRYPTION_SECRET=<Ausgabe von: node -e "console.log(require('crypto').randomBytes(32).toString('base64'))">
LLM_BASE_URL=http://localhost:11434/v1
LLM_MODEL=qwen3
```

`ZAI_API_KEY` und `GEMINI_API_KEY` bleiben leer, sonst kämen sie vor dem eigenen Endpunkt.

## 4. Starten

```bash
npm run dev
```

`http://localhost:3000` öffnen, ein Konto anlegen, chatten.

## Was der Schalter `SELF_HOSTED=1` ändert

| | promptprinter.app | mit `SELF_HOSTED=1` |
|---|---|---|
| Upstash | in Produktion Pflicht | optional, das Ratenlimit zählt im Speicher des Prozesses |
| `LLM_BASE_URL` | nur eine öffentliche https-Adresse | auch `localhost`, das eigene Netz, der Docker-Host |
| Plan | drei Gratis-Prompts, dann eigener Key | jedes Konto chattet auf dem eigenen Modell, ohne Gratis-Rahmen |

Unverändert bleiben das Stundenlimit je Konto und die Sperre gegen lokale Adressen bei Endpunkten, die Nutzer selbst eintragen. Auf Vercel verweigert der Schalter den Start.

## Gut zu wissen

- **Ein Prozess.** Der Schalter ist für eine Installation gedacht (`npm run dev`, `npm start` oder das Docker-Image). Mehrere Instanzen bräuchten Upstash.
- **Wer sich registriert, chattet auf deinem Modell.** Steht die Installation im Internet, schalte die Registrierung ab, sobald deine Konten angelegt sind (`enable_signup = false` in `supabase/config.toml` oder im Supabase-Dashboard).
- **Die Qualität** der Prompts hängt am Modell. Kleine lokale Modelle sind noch nicht gemessen.

Zurück zur [Startseite](Home).
