# Prompt Refiner

`prompt-refiner` is a general-purpose Codex skill for clarifying, normalizing, and lightly improving rough requests before execution.

It preserves the user's intent, asks for material missing information, supports role selection, and avoids expanding a request into an unrequested solution design.

## Install

Ask Codex to install the skill:

```text
Use skill-installer to install prompt-refiner from:
https://github.com/z-jjj-y/prompt-refiner/tree/main/skills/prompt-refiner
```

Or run:

```bash
uv run ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo z-jjj-y/prompt-refiner \
  --path skills/prompt-refiner
```

Restart Codex after installation, then invoke the skill explicitly with `$prompt-refiner`.

## Maintain

The installable skill is located at:

```text
skills/prompt-refiner/
```

Validate changes before publishing:

```bash
uv run --with pyyaml \
  ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py \
  skills/prompt-refiner
```
