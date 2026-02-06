# Running Two Claude Code Accounts on macOS

## Problem
Claude Code stores auth globally in `~/.claude/`, so you can't run two accounts simultaneously.

## Solution
Create a wrapper script that isolates the second account's config while preserving keychain access.

## Setup

### 1. Create Second Account Directory
```bash
mkdir -p ~/.claude-second
```

### 2. Create Wrapper Script
```bash
cat > ~/.local/bin/claude2 << 'EOF'
#!/bin/bash

REAL_HOME="/Users/$(whoami)"
FAKE_HOME="$REAL_HOME/.claude-second"

mkdir -p "$FAKE_HOME"

# Symlink Library for keychain access
if [ ! -L "$FAKE_HOME/Library" ]; then
    ln -sf "$REAL_HOME/Library" "$FAKE_HOME/Library"
fi

# Symlink other important directories
for dir in .nvm .config Desktop Documents Downloads; do
    if [ -e "$REAL_HOME/$dir" ] && [ ! -e "$FAKE_HOME/$dir" ]; then
        ln -sf "$REAL_HOME/$dir" "$FAKE_HOME/$dir"
    fi
done

export HOME="$FAKE_HOME"
exec claude "$@"
EOF
```

### 3. Make It Executable
```bash
chmod +x ~/.local/bin/claude2
```

### 4. Verify PATH
Ensure `~/.local/bin` is in your PATH (usually already set).

## Usage

### Account 1 (Original)
```bash
claude
```

### Account 2 (New)
```bash
claude2
# First time: run /login and enter second account credentials
```

## Using tmux (Recommended)

### Start Both Accounts
```bash
# Account 1
tmux new-session -s acc1
claude
# Press Ctrl+B then D to detach

# Account 2
tmux new-session -s acc2
claude2
# Press Ctrl+B then D to detach
```

### Switch Between Sessions
```bash
tmux attach -t acc1    # Switch to account 1
tmux attach -t acc2    # Switch to account 2
tmux ls               # List all sessions
```

### tmux Quick Reference
```bash
Ctrl+B D                      # Detach (keeps running)
tmux kill-session -t acc1     # Stop account 1
tmux kill-session -t acc2     # Stop account 2
```

## How It Works

- **Account 1**: Uses `~/.claude/` and `~/.claude.json`
- **Account 2**: Uses `~/.claude-second/.claude/` and `~/.claude-second/.claude.json`
- Keychain access preserved via `Library` symlink
- Both accounts completely isolated
