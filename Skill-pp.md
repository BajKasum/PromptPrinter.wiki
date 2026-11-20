# Skill /pp

`/pp` ist ein Agent Skill für Claude Code. Er macht aus dem, was als Nächstes passieren soll, einen fertigen Auftrag für den Coding-Agenten: er liest das Gespräch, den Git-Stand, die Projektstruktur, die Regeldateien und die Dateien, die für die Aufgabe zählen, und das Modell des Agenten schreibt daraus den Auftrag. Er ändert nie eine Datei und führt nichts ohne ausdrückliches Ja aus. Kein Server, kein Konto, keine Telemetrie.

Er liegt im Ordner [`skill/`](https://github.com/BajKasum/PromptPrinter/tree/main/skill) des Haupt-Repos, der Skill selbst in `skill/pp/`.

## Gemessen und beendet

Die Versionen 0.1.0 bis 0.3.0 wurden auf zwölf Aufgaben gegen eine Schwelle gemessen, die vorher feststand, und haben sie jedes Mal verfehlt: 84, 88 und 82 von 99 Fakten gefunden, verlangt waren 90. Den Auftrag zu schreiben kostete 21 bis 73 Prozent der Arbeit danach, das Ziel waren etwa 15. Bewertet hat Claude, nicht blind. In allen 36 Läufen hat `/pp` keine Datei und keine Funktion erfunden und vor dem Ja nichts geändert.

Version 0.4.0 behebt Fehler, die eine Prüfung danach fand (unter anderem Geheimnisse, die durch die Schwärzung rutschten), und ist nicht mehr gemessen. Der Skill wird nicht weiterentwickelt und bleibt mit seiner Messung, wie er ist. Die Zahlen im Einzelnen: [skill/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/skill/README.md) und [skill/eval/](https://github.com/BajKasum/PromptPrinter/tree/main/skill/eval).

## Installieren

Aus einem Klon des Repos (Node 22 oder neuer), mit der aktuellen Fassung 0.4.0:

```bash
git clone --depth 1 https://github.com/BajKasum/PromptPrinter.git
node PromptPrinter/skill/install.mjs
```

Der Installer legt den Skill nach `~/.claude/skills/pp`. Von Hand geht es auch: den Ordner `skill/pp/` dorthin kopieren. Danach in Claude Code `/pp` und was als Nächstes passieren soll.

Auf [promptprinter.app/skill](https://promptprinter.app/skill) gibt es die gemessene Fassung 0.3.0 als ZIP mit Prüfsumme.

Zurück zur [Startseite](Home).
