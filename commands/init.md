---
name: init
description: Initialize a new mastermind vault
argument-hint: "<vault-path>"
allowed-tools: ["Read", "Write", "Bash", "AskUserQuestion"]
---

# /mm:init - Initialize Mastermind Vault

Set up a new mastermind vault at the specified path. This is the first command new users should run.

## Behavior

1. **Parse Arguments**
   - `<vault-path>`: Where to create the vault (e.g., `~/Documents/vault`)
   - If not provided, ask the user where they want the vault

2. **Create Vault Structure**
   ```
   [vault-path]/
   ├── config.yaml         # Project registry
   ├── .gitignore          # Standard ignores
   ├── state/              # Sync state tracking
   ├── projects/           # Project specs and session reports
   └── daily/              # Daily digests
   ```

3. **Create Initial Files**

   **config.yaml**:
   ```yaml
   # Mastermind Configuration
   # Add projects with /mm:add <name> <path>

   projects: {}
   ```

   **.gitignore**:
   ```
   # State files (machine-specific)
   state/

   # Local config
   *.local.md

   # OS files
   .DS_Store
   Thumbs.db
   ```

4. **Configure Global Settings**
   Write `~/.claude/mastermind.local.md`:
   ```markdown
   # Mastermind Configuration
   vault: [absolute-vault-path]
   ```

5. **Confirm Setup**
   - Show what was created
   - Explain next steps:
     - `/mm:add <name> <path>` to register projects
     - `/mm:sync` to pull session history
     - `/mm:plan <project>` to create specs

## Arguments

- `<vault-path>`: Required. Path where vault will be created. Supports `~` expansion.

## Examples

```
/mm:init ~/Documents/mastermind
/mm:init ~/vault
/mm:init /home/user/vault
```

## Path Handling

- Expand `~` to home directory
- Convert to absolute path for storage in config
- Create parent directories if needed

## If Vault Already Exists

If the path already contains vault files:
- Ask user if they want to use existing vault
- If yes, just update `~/.claude/mastermind.local.md` to point to it
- If no, ask for different path

## Error Handling

- If path is not writable: Error with explanation
- If `~/.claude/` doesn't exist: Create it
- If `mastermind.local.md` already exists: Ask to overwrite or keep existing
