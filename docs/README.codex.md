# MySuperpowers for Codex

MySuperpowers is a lighter, more execution-oriented skill framework for Codex.

## Quick Install

Tell Codex:

```text
Fetch and follow instructions from https://raw.githubusercontent.com/hzzzzzzzzz1/mysuperpowers/refs/heads/main/.codex/INSTALL.md
```

## Manual Installation

1. Clone the repo:
   ```bash
   git clone https://github.com/hzzzzzzzzz1/mysuperpowers.git ~/.codex/mysuperpowers
   ```

2. Link the skills directory:
   ```bash
   mkdir -p ~/.agents/skills
   ln -s ~/.codex/mysuperpowers/skills ~/.agents/skills/mysuperpowers
   ```

3. Restart Codex.

### Windows

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\mysuperpowers" "$env:USERPROFILE\.codex\mysuperpowers\skills"
```

## How It Works

Codex discovers skills from `~/.agents/skills/` at startup.
MySuperpowers exposes its skill set through one directory link:

```text
~/.agents/skills/mysuperpowers/ -> ~/.codex/mysuperpowers/skills/
```

## Notes

- `quick` tasks should stay lightweight.
- `standard` tasks usually keep `brief` and `plan` inline.
- `deep` tasks keep stronger planning and verification discipline.
