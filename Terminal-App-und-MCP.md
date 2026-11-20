# Terminal-App und MCP

Die Terminal-App bringt Finn ins Terminal. Sie liegt im Ordner [`cli/`](https://github.com/BajKasum/PromptPrinter/tree/main/cli) des Haupt-Repos, braucht Node 22 oder neuer und hat keine Abhängigkeiten. **Stand: Version 0.2.0, bereit für npm, aber noch nicht veröffentlicht.** Bis dahin läuft sie aus dem Quellcode; ein Paket namens `promptprinter` auf npm stammt bis dahin nicht von diesem Projekt.

```bash
git clone --depth 1 https://github.com/BajKasum/PromptPrinter.git
cd PromptPrinter/cli
```

## Ohne Konto (`--local`)

Finn läuft auf einem freien Modell auf deinem Rechner, über [Ollama](https://ollama.com), oder auf jedem Server mit der Chat-Schnittstelle von OpenAI. Nichts geht an PromptPrinter.

```bash
ollama pull qwen3
node bin/promptprinter.mjs --local
```

Hat Ollama genau ein Modell, nimmt Finn es; bei mehreren wählst du mit `--model qwen3`. Andere Server gehen über `--base-url`, zum Beispiel LM Studio (`--base-url http://localhost:1234/v1`) oder OpenRouter. Ein Key gehört nur in die Umgebungsvariable `PROMPTPRINTER_API_KEY`, nie in ein Argument.

## Mit Konto

```bash
node bin/promptprinter.mjs
```

Beim ersten Start zeigt das Programm einen Code. Die Adresse öffnen, anmelden, Code eingeben, bestätigen: kein Passwort im Terminal. Es ist derselbe Finn wie im Browser, die Gespräche erscheinen auch dort. Ein Free-Konto chattet mit seinem eigenen KI-Key, den du einmal [im Browser](https://promptprinter.app/settings) hinterlegst; das Terminal sieht ihn nie. Jede Anmeldung ist in den Einstellungen sichtbar und einzeln widerrufbar, höchstens 30 Tage gültig.

## Befehle

| Im Programm | |
|---|---|
| `/pp <Idee>` | neuer Prompt: Finn fragt kurz nach, dann kommt er |
| `/pp --kontext <Idee>` | dasselbe, mit Kontext aus dem aktuellen Ordner (Git-Stand, Projekt-Fakten, passende Stellen); zeigt die ganze Nachricht vorher und sendet erst nach `j` |
| `/new` | neues Gespräch |
| `/copy` | den letzten Prompt kopieren |
| `/save [Datei]` | den letzten Prompt als Markdown speichern, überschreibt nie |
| `/an claude`, `/an codex` | Claude Code oder Codex mit dem letzten Prompt als erster Nachricht starten |
| `/whoami` | Konto, Plan und Key (mit `--local`: Modell und Server) |
| `/login`, `/logout`, `/help`, `/exit` | |

## MCP-Server

`promptprinter mcp` ist ein MCP-Server über stdio, für Claude Code, Claude Desktop und andere MCP-Clients. Er braucht ein Konto und nutzt die Anmeldung aus dem Terminal.

| Werkzeug | |
|---|---|
| `create_prompt` | schickt eine Idee an Finn; gibt die Rückfrage oder den fertigen Prompt zurück |
| `list_saved_prompts` | deine gespeicherten Prompts, die neuesten zuerst |
| `get_saved_prompt` | ein gespeicherter Prompt nach `id` |

Aus dem Quellcode einrichten, mit dem vollen Pfad zum Ordner:

```bash
claude mcp add promptprinter -- node /pfad/zu/PromptPrinter/cli/bin/promptprinter.mjs mcp
```

Mehr, auch was das Programm speichert und sendet: [cli/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/cli/README.md) und auf [promptprinter.app/terminal](https://promptprinter.app/terminal).

Zurück zur [Startseite](Home).
