# PromptPrinter

**PromptPrinter. Für jede KI, jede Aufgabe.** Du beschreibst deine Idee, Finn fragt einmal kurz nach, was fehlt, und schreibt dir den fertigen Prompt. Ein Dokument, eine Webseite, eine Datenbank, eine Sicherheitsprüfung: der Prompt steht für sich und läuft in jeder KI, die Text annimmt.

PromptPrinter lief bis November 2026 als bezahlter Dienst und ist jetzt ein **Open-Source-Projekt unter der MIT-Lizenz**. [promptprinter.app](https://promptprinter.app) bleibt als Demo online.

- Demo: [promptprinter.app](https://promptprinter.app)
- Hilfe: [promptprinter.app/docs](https://promptprinter.app/docs)
- Quellcode: [BajKasum/PromptPrinter](https://github.com/BajKasum/PromptPrinter), mit der Web-App, der Terminal-App in [`cli/`](https://github.com/BajKasum/PromptPrinter/tree/main/cli) und dem Skill in [`skill/`](https://github.com/BajKasum/PromptPrinter/tree/main/skill)

## Drei Wege zum Ausprobieren

| Weg | Was du brauchst |
|---|---|
| **Die Demo** auf [promptprinter.app](https://promptprinter.app) | ein Konto. Drei Prompts gehen auf den Server (Modell GLM von Z.ai, die App fragt vorher nach deiner Zustimmung), danach chattest du mit deinem eigenen KI-Key; die Einstellungen führen dich zu einem kostenlosen Gemini-Key. |
| **Im Terminal, ohne Konto** | Node 22 und ein Modell auf deinem Rechner, etwa über [Ollama](https://ollama.com). Siehe [Terminal-App und MCP](Terminal-App-und-MCP). |
| **Die Web-App selbst betreiben** | Node 24, Docker für den lokalen Supabase-Stack und einen Modell-Server. Siehe [Selbst betreiben](Selbst-betreiben). |

## So funktioniert es

1. **Beschreiben**, so grob, wie es gerade ist.
2. **Eine Rückfrage beantworten.** Finn stellt eine gebündelte Rückfrage, nur zu dem, was für diese Aufgabe zählt (bei einem Text zum Beispiel Leser, Ton und Länge, bei Software Screens, Daten und Login).
3. **Prompt kopieren** und in die KI deiner Wahl einfügen, oder direkt in ChatGPT oder Claude öffnen.

Fehlt etwas, das Finn nicht wissen kann, lässt er es als sichtbare Lücke im Prompt stehen, statt etwas zu erfinden. Nach jeder Änderung bekommst du den ganzen Prompt neu, nie ein Bruchstück.

## Funktionen

| Funktion | Kurz |
|---|---|
| Rückfrage statt Raten | Finn fragt nur, was für die Aufgabe zählt, in einem Zug |
| Für jede KI | Der Prompt läuft überall; nennst du die Ziel-KI, schneidet Finn ihn darauf zu |
| Öffnen und Probelauf | ein Knopf kopiert den Prompt und öffnet ChatGPT oder Claude, ein anderer lässt ihn direkt im Chat einmal laufen |
| Anhänge | Fotos und Dateien an der Nachricht, Finn baut den Prompt darauf |
| Projekte | Anweisungen, Struktur, Dateien und mehrere Chats an einem Ort |
| Projekt-Gedächtnis | Dateien oder, bei Software, ein öffentliches GitHub-Repo einmal analysieren lassen |
| Gespeicherte Prompts | gute Prompts im Projekt sichern und per Link teilen; jeder Prompt lädt sich auch als Markdown herunter |
| Über mich | ein paar Zeilen über dich, die Finn in jedes Gespräch mitnimmt |
| Sprachmodus | Idee einsprechen statt tippen |
| Eigener API-Key | Anthropic, OpenAI, Gemini (am Format erkannt) oder jeder OpenAI-kompatible Endpunkt, verschlüsselt gespeichert |
| Fünf Sprachen | Deutsch, Englisch, Französisch, Italienisch, Spanisch, hell und dunkel |
| Terminal und MCP | Finn im Terminal, mit Konto auch deine gespeicherten Prompts für MCP-Clients ([Terminal-App und MCP](Terminal-App-und-MCP)) |
| Skill `/pp` | ein Agent Skill für Claude Code, gemessen und beendet ([Skill /pp](Skill-pp)) |

## Wie die App gebaut ist

- **Technik:** Next.js 16 (App Router), React 19, TypeScript (strict), Supabase (Anmeldung, Postgres, Speicher, Row Level Security), Tailwind 4, Framer Motion, Vitest und Playwright. Die Demo läuft auf Vercel mit Upstash Redis.
- **Ein Weg zu den Modellen:** jeder Aufruf geht durch `src/server/llm/` (Z.ai, Gemini, der eigene Key oder ein eigener Endpunkt), mit Wiederholung bei vorübergehenden Fehlern und einer Ausweich-Schicht. Keine Route spricht direkt mit einem Anbieter.
- **Schichten:** `src/app` (nur Routing), `src/features` (je Funktion ein Schnitt), `src/shell` (App-Rahmen), `src/server` (nie im Browser), `src/shared` (von überall nutzbar). Features kennen einander nicht; ein Test hält die Grenzen fest.
- **Sicherheit:** eigene Keys mit AES-256-GCM verschlüsselt, Content Security Policy mit Nonce je Anfrage, Turnstile bei den anonymen Anmelde-Aktionen, Schutz vor SSRF bei eigenen Endpunkten, Ratenlimits, ein Sicherheitsprotokoll, optional ein zweiter Faktor (TOTP).
- **Qualität:** vor jedem Commit läuft dieselbe Kette wie in der CI (Audit, Typecheck, Lint, über 4000 Tests, Build). Über 50 Guard-Dateien halten Regeln für das ganze Repo fest, Browser-Tests laufen gegen einen lokalen Supabase-Stack. Terminal-App und Skill haben eigene Tests mit Mutationen, auf Linux, macOS und Windows.

## Dokumentation im Repository

| Datei | Inhalt |
|---|---|
| [README](https://github.com/BajKasum/PromptPrinter/blob/main/README.md) | Überblick (englisch) |
| [docs/SETUP.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/SETUP.md) | Setup, Betrieb, Selbst betreiben, Deploy-Checkliste, Projektstruktur |
| [docs/DESIGN.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/DESIGN.md) | Design-System |
| [docs/DOCKER.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/DOCKER.md) | Starten und Stoppen mit Docker |
| [docs/MASCOT.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/MASCOT.md) | Finn, das Maskottchen-System |
| [docs/REDESIGN.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/REDESIGN.md) | das Workspace-Modell (Projekte, Chats) |
| [docs/CHANGELOG-2026.md](https://github.com/BajKasum/PromptPrinter/blob/main/docs/CHANGELOG-2026.md) | Verlauf und Entscheide |
| [cli/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/cli/README.md) | die Terminal-App (englisch) |
| [skill/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/skill/README.md) | der Skill `/pp` und seine Messung |
| [SECURITY.md](https://github.com/BajKasum/PromptPrinter/blob/main/SECURITY.md) | Sicherheitsmeldungen |

## Lizenz

Der Quellcode steht unter der [MIT-Lizenz](https://github.com/BajKasum/PromptPrinter/blob/main/LICENSE): nutzen, ändern, selbst betreiben, weitergeben.

Nicht darunter fallen der Name PromptPrinter, das Logo und die Bilder von Finn. Ein Fork darf sie zum Ausprobieren behalten; eine eigene Veröffentlichung bekommt einen eigenen Namen und eigene Bilder.

Der Stand als bezahlter Dienst (mit Pro und Bezahlung über Lemon Squeezy) liegt im Tag [`v1-saas`](https://github.com/BajKasum/PromptPrinter/tree/v1-saas).

---

Gebaut von Kasum Bajrami in Basel: [GitHub](https://github.com/BajKasum) · [LinkedIn](https://www.linkedin.com/in/kasum-bajrami-885a653a6/) · [Portfolio](https://kasumbajrami.dev/)
