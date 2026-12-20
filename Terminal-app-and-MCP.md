# Terminal app and MCP

The terminal app brings Finn to your terminal. It lives in the [`cli/`](https://github.com/BajKasum/PromptPrinter/tree/main/cli) folder of the main repository, needs Node 22 or newer and has no dependencies. It is on npm as [`promptprinter`](https://www.npmjs.com/package/promptprinter):

```bash
npm install -g promptprinter
promptprinter
```

To try it without installing, run `npx promptprinter`. To run it from source:

```bash
git clone --depth 1 https://github.com/BajKasum/PromptPrinter.git
cd PromptPrinter/cli
node bin/promptprinter.mjs
```

## Without an account (`--local`)

Finn runs on a free model on your computer, through [Ollama](https://ollama.com), or on any server with OpenAI's chat interface. Nothing goes to PromptPrinter.

```bash
ollama pull qwen3
promptprinter --local
```

If Ollama has exactly one model, Finn takes it; with several, choose one with `--model qwen3`. Other servers work through `--base-url`, for example LM Studio (`--base-url http://localhost:1234/v1`) or OpenRouter. A key belongs only in the environment variable `PROMPTPRINTER_API_KEY`, never in an argument.

`--local` is tested against a stand-in for the model API, not yet against a real Ollama.

## With an account

```bash
promptprinter
```

On the first start the program shows a code. Open the address, sign in, enter the code and confirm: there is no password in the terminal. It is the same Finn as in the browser, and your conversations show up there too. A free account gets three prompts on the site's model (you agree to that once in the browser), after that it chats with your own AI key, which you add [in the browser](https://promptprinter.app/settings); the terminal never sees it. Every sign-in is visible in the settings, can be revoked individually and is valid for at most 30 days.

## Commands

| In the program | |
|---|---|
| `/pp <idea>` | New prompt: Finn asks briefly, then prints it |
| `/pp --kontext <idea>` | The same, with context from the current folder (git state, project facts, matching lines); shows the whole message first and sends it only after you confirm |
| `/new` | New conversation |
| `/copy` | Copy the latest prompt |
| `/save [file]` | Save the latest prompt as Markdown, never overwrites |
| `/an claude`, `/an codex` | Start Claude Code or Codex with the latest prompt as the first message |
| `/whoami` | Account, plan and key (with `--local`: model and server) |
| `/login`, `/logout`, `/help`, `/exit` | |

## MCP server

`promptprinter mcp` is an MCP server over stdio, for Claude Code, Claude Desktop and other MCP clients. It is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.BajKasum/promptprinter`. It needs an account and uses the sign-in from the terminal.

| Tool | |
|---|---|
| `create_prompt` | Sends an idea to Finn; returns Finn's question or the finished prompt |
| `list_saved_prompts` | Your saved prompts, newest first |
| `get_saved_prompt` | One saved prompt by `id` |

Register it in Claude Code:

```bash
claude mcp add promptprinter -- promptprinter mcp
```

More, including what the program stores and sends: [cli/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/cli/README.md) and [promptprinter.app/terminal](https://promptprinter.app/terminal).

Back to the [start page](Home).
