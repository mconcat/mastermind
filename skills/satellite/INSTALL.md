# Installing the Mastermind Satellite Skill

The satellite skill allows you to read mastermind context from any project directory. Since Claude Code skills are loaded per-directory, you need to install this skill globally.

## Installation Steps

### 1. Create global skills directory (if not exists)

```bash
mkdir -p ~/.claude/skills
```

### 2. Copy the satellite skill

```bash
cp -r /path/to/mastermind-plugin/skills/satellite ~/.claude/skills/mastermind-satellite
```

Or create a symlink:
```bash
ln -s /path/to/mastermind-plugin/skills/satellite ~/.claude/skills/mastermind-satellite
```

### 3. Configure vault path

Create `~/.claude/mastermind.local.md`:

```markdown
# Mastermind Configuration
vault: /path/to/your/mastermind/vault
```

### 4. Verify installation

Start a Claude Code session in any project and ask:
- "Read my mastermind spec"
- "What's the plan for this project?"

The skill should activate and read from your vault.

## Updating

If you update the mastermind plugin, re-copy the satellite skill:

```bash
cp -r /path/to/mastermind-plugin/skills/satellite/* ~/.claude/skills/mastermind-satellite/
```

## Troubleshooting

**Skill not activating**:
- Check `~/.claude/skills/mastermind-satellite/SKILL.md` exists
- Verify the SKILL.md file is valid markdown with proper structure

**Can't find vault**:
- Verify `~/.claude/mastermind.local.md` exists
- Check the vault path is correct and accessible

**Project not found**:
- Ensure the project is registered in vault's `config.yaml`
- The project name should match directory name or configured path
