# PromptPrinter

**PromptPrinter turns a rough idea into one finished prompt that works in any AI.** You describe your idea, Finn asks once, briefly, for what is missing, and writes the finished prompt. A document, a website, a database, a security review: the prompt stands on its own and runs in any AI that takes text.

PromptPrinter ran as a paid service until November 2026 and is now an **open-source project under the MIT License**. [promptprinter.app](https://promptprinter.app) stays online as a demo.

- Demo: [promptprinter.app](https://promptprinter.app)
- Help: [promptprinter.app/docs](https://promptprinter.app/docs)
- Source code: [BajKasum/PromptPrinter](https://github.com/BajKasum/PromptPrinter), with the web app, the terminal app in [`cli/`](https://github.com/BajKasum/PromptPrinter/tree/main/cli) and the skill in [`skill/`](https://github.com/BajKasum/PromptPrinter/tree/main/skill)

## Three ways to try it

| Way | What you need |
|---|---|
| **The demo** on [promptprinter.app](https://promptprinter.app) | An account. Three prompts run on the site's model (GLM by Z.ai, the app asks for your consent first). After that you chat with your own AI key; the settings walk you to a free Gemini key. |
| **In the terminal, without an account** | Node 22 and a model on your computer, for example through [Ollama](https://ollama.com). See [Terminal app and MCP](Terminal-app-and-MCP). |
| **Host the web app yourself** | Node 24, Docker for the local Supabase stack and a model server. See [Self-hosting](Self-hosting). |

## How it works

1. **Describe** your idea, as rough as it is right now.
2. **Answer one question.** Finn asks one bundled question, only about what matters for this task (for a text: reader, tone and length; for software: screens, data and login).
3. **Copy the prompt** into the AI of your choice, or open it directly in ChatGPT or Claude.

If something is missing that Finn can't know, it stays in the prompt as a visible gap instead of being made up. After every change you get the whole prompt again, never a fragment.

## Features

| Feature | In short |
|---|---|
| Ask instead of guess | Finn asks only what matters for the task, in one go |
| For any AI | The prompt runs anywhere; name the target AI and Finn tailors it |
| Open and test run | One button copies the prompt and opens ChatGPT or Claude, another gives it a test run in the chat |
| Attachments | Photos and files on a message, Finn builds the prompt on them |
| Projects | Instructions, structure, files and several chats in one place |
| Project memory | Have your files, or a public GitHub repository for software projects, analysed once |
| Saved prompts | Keep good prompts, fill in their placeholders, share them by link, keep every version and export them for your own code |
| About me | A few lines about you that Finn takes into every conversation |
| Voice mode | Speak your idea instead of typing it |
| Your own API key | Anthropic, OpenAI, Gemini (recognised by the format) or any OpenAI-compatible endpoint, stored encrypted |
| Five languages | English, German, French, Italian and Spanish in the app, light and dark |
| Terminal and MCP | Finn in your terminal, and with an account your saved prompts for MCP clients ([Terminal app and MCP](Terminal-app-and-MCP)) |
| Skill `/pp` | An Agent Skill for Claude Code, measured and no longer developed ([Skill /pp](Skill-pp)) |

## How the app is built

- **Stack:** Next.js 16 (App Router), React 19, TypeScript (strict), Supabase (auth, Postgres, storage, row-level security), Tailwind 4, Framer Motion, Vitest and Playwright. The demo runs on Vercel with Upstash Redis.
- **One door to the models:** every call goes through `src/server/llm/` (Z.ai, Gemini, your own key or your own endpoint), with a retry on temporary errors and a failover layer. No route talks to a provider directly.
- **Layers:** `src/app` (routing only), `src/features` (one vertical slice per feature), `src/shell` (app frame), `src/server` (never in the browser), `src/shared` (usable everywhere). Features don't know each other; a test holds the boundaries.
- **Security:** your own keys encrypted with AES-256-GCM, a Content Security Policy with a nonce per request, Turnstile on the anonymous sign-in actions, SSRF protection for your own endpoints, rate limits, a security log and an optional second factor (TOTP).
- **Quality:** the CI runs audit, type check, lint, over 5,000 tests and the build. More than 60 guard files hold rules for the whole repository, and browser tests run against a local Supabase stack. The terminal app and the skill have their own tests with mutation runs, on Linux, macOS and Windows.

## Documentation in the repository

| File | Content |
|---|---|
| [README](https://github.com/BajKasum/PromptPrinter/blob/main/README.md) | Overview |
| [docs/SETUP.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/SETUP.md) | Setup, operations, self-hosting, deploy checklist, project structure |
| [docs/DOCKER.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/DOCKER.md) | Starting and stopping with Docker |
| [CONTRIBUTING.md](https://github.com/BajKasum/PromptPrinter/blob/main/CONTRIBUTING.md) | How to contribute |
| [cli/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/cli/README.md) | The terminal app |
| [skill/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/skill/README.md) | The skill `/pp` and its measurement |
| [SECURITY.md](https://github.com/BajKasum/PromptPrinter/blob/main/SECURITY.md) | Reporting security problems |

The design notes and the changelog in [`docs/`](https://github.com/BajKasum/PromptPrinter/tree/main/docs) are in German.

## License

The source code is under the [MIT License](https://github.com/BajKasum/PromptPrinter/blob/main/LICENSE): use it, change it, host it yourself, pass it on.

Not covered are the name PromptPrinter, the logo and the pictures of Finn. A fork may keep them for trying things out; a release of your own gets its own name and its own pictures.

The state as a paid service (with Pro and payments through Lemon Squeezy) is kept in the tag [`v1-saas`](https://github.com/BajKasum/PromptPrinter/tree/v1-saas).

---

Built by Kasum Bajrami in Basel: [GitHub](https://github.com/BajKasum) · [LinkedIn](https://www.linkedin.com/in/kasum-bajrami-885a653a6/) · [Portfolio](https://kasumbajrami.dev/)
