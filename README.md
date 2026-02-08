# Running Two Claude Code Accounts Simultaneously on macOS

This guide enables you to run two different Claude Code accounts at the same time on macOS, each with independent authentication and usage limits.

## Problem
Claude Code stores authentication and session data globally in `~/.claude/` and credentials in `~/Library/Keychains/`. This means:
- You can only be logged into one account at a time
- Switching accounts requires logout/login
- Both terminal sessions share the same account credentials
- Usage limits are shared between sessions

## Solution
Create an isolated environment for the second account by:
1. Using a separate HOME directory (`~/.claude-second/`)
2. Creating an isolated Library directory with its own Keychain
3. Using a wrapper script (`claude2`) that automatically sets up the isolation

## Quick Start

```bash
# 1. Create and run the setup script
cat > ~/.local/bin/claude2 << 'EOF'
#!/bin/bash

REAL_HOME="/Users/$(whoami)"
FAKE_HOME="$REAL_HOME/.claude-second"

mkdir -p "$FAKE_HOME"

# Create isolated Library for separate keychain
if [ ! -d "$FAKE_HOME/Library" ]; then
    mkdir -p "$FAKE_HOME/Library/Keychains"
    mkdir -p "$FAKE_HOME/Library/Caches"
    mkdir -p "$FAKE_HOME/Library/Application Support"
fi

# Symlink other important directories (NOT Library)
for dir in .nvm .config Desktop Documents Downloads; do
    if [ -e "$REAL_HOME/$dir" ] && [ ! -e "$FAKE_HOME/$dir" ]; then
        ln -sf "$REAL_HOME/$dir" "$FAKE_HOME/$dir"
    fi
done

export HOME="$FAKE_HOME"

# Initialize keychain if it doesn't exist
if [ ! -f "$FAKE_HOME/Library/Keychains/login.keychain-db" ]; then
    security create-keychain -p "" login.keychain 2>/dev/null
    security default-keychain -s login.keychain 2>/dev/null
    security unlock-keychain -p "" login.keychain 2>/dev/null
fi

exec claude "$@"
EOF

# 2. Make it executable
chmod +x ~/.local/bin/claude2

# 3. Use your accounts
claude      # Account 1 (default)
claude2     # Account 2 (isolated)
```

## Detailed Setup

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

# Create isolated Library for separate keychain
if [ ! -d "$FAKE_HOME/Library" ]; then
    mkdir -p "$FAKE_HOME/Library/Keychains"
    mkdir -p "$FAKE_HOME/Library/Caches"
    mkdir -p "$FAKE_HOME/Library/Application Support"
fi

# Symlink other important directories (NOT Library)
for dir in .nvm .config Desktop Documents Downloads; do
    if [ -e "$REAL_HOME/$dir" ] && [ ! -e "$FAKE_HOME/$dir" ]; then
        ln -sf "$REAL_HOME/$dir" "$FAKE_HOME/$dir"
    fi
done

export HOME="$FAKE_HOME"

# Initialize keychain if it doesn't exist
if [ ! -f "$FAKE_HOME/Library/Keychains/login.keychain-db" ]; then
    security create-keychain -p "" login.keychain 2>/dev/null
    security default-keychain -s login.keychain 2>/dev/null
    security unlock-keychain -p "" login.keychain 2>/dev/null
fi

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

## Use Cases

This setup is useful when you:
- Have a personal Claude account and a work/team Claude account
- Want to use different accounts for different projects simultaneously
- Need to avoid hitting usage limits on one account by switching to another
- Are testing or comparing behavior between accounts
- Want to maintain separate conversation histories per account

## How It Works

- **Account 1**: Uses `~/.claude/` and `~/Library/` (default locations)
- **Account 2**: Uses `~/.claude-second/.claude/` and `~/.claude-second/Library/` (isolated)
- Each account has its own isolated Library directory with separate Keychain
- Both accounts are completely isolated and can run simultaneously with different credentials

## Verification

After setup, verify both accounts are isolated:

```bash
# Terminal 1: Check Account 1
claude /status
# Should show: Login method: Claude Pro Account
#              Email: your-first-account@email.com

# Terminal 2: Check Account 2
claude2 /status
# Should show: Login method: Claude Pro Account
#              Email: your-second-account@email.com
```

Both should show different email addresses and independent usage percentages.

## Troubleshooting

### "Keychain Not Found" Error

If you see `A keychain cannot be found to store "themadme"` when logging in with `claude2`:

**Solution**: The keychain is automatically created by the script. This error usually appears only once. Simply:
1. Click "Cancel" on the error dialog
2. The script has already created the keychain in the background
3. Try logging in again - it should work now

**Why this happens**: macOS shows this error when a new keychain is being initialized, but the keychain is actually created successfully.

### Both Accounts Showing Same Usage

If both `claude` and `claude2` show the same usage/account:

**Check for Library symlink**:
```bash
ls -la ~/.claude-second/ | grep Library
```

If you see `Library -> /Users/themadme/Library` (symlink), fix it:
```bash
rm ~/.claude-second/Library
mkdir -p ~/.claude-second/Library/Keychains
mkdir -p ~/.claude-second/Library/Caches
mkdir -p ~/.claude-second/Library/Application\ Support
```

Then logout and login again with `claude2`.

### claude2 Command Not Found

**Add to PATH**:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

## Important Notes

- **DO NOT** symlink `~/.claude-second/Library` to your real `~/Library` - this will cause both accounts to share credentials
- Each account maintains separate:
  - Authentication tokens (in separate Keychains)
  - Session history
  - Usage limits
  - Project settings
- The accounts share file access (Desktop, Documents, Downloads) through symlinks for convenience
- The default `claude` command is never modified - it always works normally

## Cleanup / Removal

To remove the second account setup:

```bash
# Remove the wrapper script
rm ~/.local/bin/claude2

# Remove the isolated directory (this deletes all session data for account 2)
rm -rf ~/.claude-second

# Your default claude command continues to work normally
```

## Contributing

If you encounter issues or have improvements, please:
1. Check the Troubleshooting section first
2. Open an issue with details about your setup
3. Submit a PR with fixes or enhancements

## License

MIT License - Feel free to use and modify
