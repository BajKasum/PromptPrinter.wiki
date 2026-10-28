# PromptPrinter

**PromptPrinter. Für jede KI, jede Aufgabe.** Du beschreibst deine Idee, Finn fragt kurz nach, was fehlt, und schreibt dir den fertigen Prompt. Ein Dokument, eine Webseite, eine Datenbank, eine Sicherheitsprüfung: der Prompt steht für sich und läuft in jeder KI, die Text annimmt.

- App: [promptprinter.app](https://promptprinter.app)
- Hilfe in der App: [promptprinter.app/docs](https://promptprinter.app/docs)
- Quellcode (nur zum Ansehen): [BajKasum/PromptPrinter](https://github.com/BajKasum/PromptPrinter)

## So funktioniert es

1. **Beschreiben**, so grob, wie es gerade ist.
2. **Eine Rückfrage beantworten.** Finn stellt eine gebündelte Rückfrage, nur zu dem, was für diese Aufgabe zählt (bei einem Text zum Beispiel Leser, Ton und Länge, bei Software Screens, Daten und Login).
3. **Prompt kopieren** und in die KI deiner Wahl einfügen.

Fehlt etwas, das Finn nicht wissen kann, lässt er es als sichtbare Lücke im Prompt stehen, statt etwas zu erfinden.

## Funktionen

| Funktion | Kurz |
|---|---|
| Rückfrage statt Raten | Finn fragt nur, was für die Aufgabe zählt |
| Für jede KI | Der Prompt läuft überall; nennst du die Ziel-KI, schneidet Finn ihn darauf zu |
| Anhänge | Fotos und Dateien an der Nachricht, Finn baut den Prompt darauf |
| Projekte | Anweisungen, Struktur, Dateien und mehrere Chats an einem Ort |
| Projekt-Gedächtnis | Dateien oder ein öffentliches GitHub-Repo einmal analysieren lassen |
| Prompts speichern | gute Prompts im Projekt sichern und als Markdown exportieren |
| Sprachmodus | Idee einsprechen statt tippen |
| Eigener API-Key | Anthropic, OpenAI, Gemini oder jeder OpenAI-kompatible Endpunkt |
| Fünf Sprachen | Deutsch, Englisch, Französisch, Italienisch, Spanisch, hell und dunkel |

## Wie die App gebaut ist

- **Technik:** Next.js 15 (App Router), React 19, TypeScript (strict), Supabase (Anmeldung, Datenbank mit Row Level Security), Tailwind 4, Vitest und Playwright, ausgeliefert auf Vercel.
- **Modellzugang** läuft an einer einzigen Stelle (`src/server/llm/`). Routen sprechen nie direkt mit einem Anbieter.
- **Schichten:** `src/app` (nur Routing), `src/features` (je Funktion ein Schnitt), `src/shell` (App-Rahmen), `src/server` (nie im Browser), `src/shared` (von überall nutzbar). Features kennen einander nicht. Ein Test hält die Schichtgrenzen fest.
- **Qualität:** vor jedem Commit läuft dieselbe Kette wie in der CI (Audit, Typecheck, Lint, Test, Build). Dazu kommen Browser-Tests gegen einen lokalen Supabase-Stack.

## Dokumentation im Repository

| Datei | Inhalt |
|---|---|
| [README](https://github.com/BajKasum/PromptPrinter/blob/main/README.md) | Überblick |
| [docs/SETUP.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/SETUP.md) | Setup, Betrieb, Deploy-Checkliste, Projektstruktur |
| [docs/DESIGN.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/DESIGN.md) | Design-System |
| [docs/DOCKER.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/DOCKER.md) | Starten und Stoppen mit Docker |
| [docs/MASCOT.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/MASCOT.md) | Finn, das Maskottchen-System |
| [docs/REDESIGN.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/REDESIGN.md) | das Workspace-Modell (Projekte, Chats) |
| [docs/CHANGELOG-2026.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/CHANGELOG-2026.md) | Verlauf und Entscheide |
| [SECURITY.md](https://github.com/BajKasum/PromptPrinter/blob/main/SECURITY.md) | Sicherheitsmeldungen |

## Verwandtes Projekt

[promptprinter-pp](https://github.com/BajKasum/promptprinter-pp) ist ein Agent Skill (`/pp`) für Coding-Agenten, der aus einer Absicht einen fertigen Prompt macht. Er ist gemessen worden und in dieser Form beendet; das Repo bleibt als Aufzeichnung stehen.

## Lizenz

Der Quellcode ist nur zum Ansehen veröffentlicht. Nutzen, Kopieren, Verändern und Weitergeben sind nicht erlaubt. Die Details stehen in der [LICENSE](https://github.com/BajKasum/PromptPrinter/blob/main/LICENSE).

Gebaut von [Kasum Bajrami](https://github.com/BajKasum) in Basel.
