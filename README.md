# Skills

Personal collection of agent skills.

## Install

```bash
npx skills add favylicious/skills
```

Or install a single skill:

```bash
npx skills add favylicious/skills --skill aight-imma-sleep
npx skills add favylicious/skills --skill deslop-text
npx skills add favylicious/skills --skill deslop-ui
npx skills add favylicious/skills --skill git
```

## aight-imma-sleep

Works through a project's open tickets overnight, one agent per ticket (T3 Code threads when available), then leaves a summary. Running it lets agents commit and merge without asking.

## deslop-text

Rules for removing AI slop from written and UI copy: concise structure, plain literal wording, clean typography, and unambiguous interface text.

## deslop-ui

Rules that remove AI slop from UI: less text, tighter UI copy, fewer borders, and better layout.

## git

Git conventions: focused commits, `<type>(<scope>): <description>` messages, pre-commit checks, and `gh` for GitHub operations.

## Attribution

- [`deslop-ui`](skills/deslop-ui/SKILL.md) is based on Grant Evans' [`deslop-ui`](https://github.com/gwevans/skills) skill (MIT License; see [`skills/deslop-ui/LICENSE`](skills/deslop-ui/LICENSE)), extended with additional UI copy guidelines.
- [`deslop-text`](skills/deslop-text/SKILL.md) adapts the text and copy rules from Grant Evans' [`deslop-ui`](https://github.com/gwevans/skills) skill (MIT License) alongside custom UI copy guidelines.
