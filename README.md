# Prompt Refiner

`prompt-refiner` is a general-purpose Codex skill for clarifying, normalizing, and lightly improving rough requests before execution.

It preserves the user's intent, asks for material missing information, supports role selection, and avoids expanding a request into an unrequested solution design.

## Install

The recommended installation method uses the cross-agent Skills CLI so future updates can be applied in place:

```bash
npx skills add z-jjj-y/prompt-refiner \
  --skill prompt-refiner \
  --global \
  --agent codex \
  --yes
```

Restart Codex after installation, then invoke the skill explicitly with `$prompt-refiner`.

## Update

After a new version is pushed to GitHub, update the installed skill with:

```bash
npx skills update prompt-refiner --global --yes
```

Restart Codex or start a new conversation after updating.

## Codex Installer

The built-in Codex installer can also perform the initial installation. Ask Codex:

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

The built-in installer does not overwrite an existing destination, so use the Skills CLI above when ongoing updates are required.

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
