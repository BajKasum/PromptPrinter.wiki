# Skill /pp

`/pp` is an Agent Skill for Claude Code. It turns what should happen next into a finished work order for the coding agent: it reads the conversation, the git state, the project structure, the rule files and the files that matter for the task, and the agent's model writes the order from them. It never changes a file and runs nothing without an explicit yes. No server, no account, no telemetry.

It lives in the [`skill/`](https://github.com/BajKasum/PromptPrinter/tree/main/skill) folder of the main repository, the skill itself in `skill/pp/`.

## Measured and no longer developed

Versions 0.1.0 to 0.3.0 were measured on twelve tasks against a bar that was fixed beforehand, and missed it every time: 84, 88 and 82 of 99 facts found where 90 were required. Writing the order cost 21 to 73 percent of the work that followed, the target was about 15. Claude did the rating, not blind. In all 36 runs `/pp` invented no file or function and changed nothing before the yes.

Version 0.4.0 fixes defects that a later review found (among them secrets that got through the redaction), and 0.4.1 fixes two more. Neither was measured. The skill is no longer developed, apart from security fixes, and stays as it is together with its measurement. The numbers in detail: [skill/README.md](https://github.com/BajKasum/PromptPrinter/blob/main/skill/README.md) and [skill/eval/](https://github.com/BajKasum/PromptPrinter/tree/main/skill/eval).

## Install

From a clone of the repository (Node 22 or newer):

```bash
git clone --depth 1 https://github.com/BajKasum/PromptPrinter.git
node PromptPrinter/skill/install.mjs
```

The installer puts the skill into `~/.claude/skills/pp`. You can also copy the folder `skill/pp/` there by hand. Then type `/pp` in Claude Code, followed by what should happen next.

[promptprinter.app/skill](https://promptprinter.app/skill) offers version 0.4.1 as a ZIP with a checksum.

Back to the [start page](Home).
