# Installing MySuperpowers for Codex

Enable MySuperpowers in Codex through native skill discovery.

## Prerequisites

- Git

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/hzzzzzzzzz1/mysuperpowers.git ~/.codex/mysuperpowers
   ```

2. Create the skills link:
   ```bash
   mkdir -p ~/.agents/skills
   ln -s ~/.codex/mysuperpowers/skills ~/.agents/skills/mysuperpowers
   ```

   Windows (PowerShell):
   ```powershell
   New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
   cmd /c mklink /J "$env:USERPROFILE\.agents\skills\mysuperpowers" "$env:USERPROFILE\.codex\mysuperpowers\skills"
   ```

3. Restart Codex.

## Verify

```bash
ls -la ~/.agents/skills/mysuperpowers
```

You should see a symlink or junction pointing to the local `skills` directory.

## Updating

```bash
cd ~/.codex/mysuperpowers && git pull
```

## Uninstalling

```bash
rm ~/.agents/skills/mysuperpowers
```
