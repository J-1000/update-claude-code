# 🚀 Claude Code Updater Script

A simple bash script to cleanly update `@anthropic-ai/claude-code` when npm gives you trouble.

```bash
rm -rf /Users/jan/.nvm/versions/node/v24.2.0/lib/node_modules/@anthropic-ai/claude-code

# Install fresh
npm install -g @anthropic-ai/claude-code
```

## 📋 What This Does

This script automates the process of updating Claude Code by:
- 🛑 Stopping any running Claude Code processes
- 🗑️ Removing the old installation directory
- 🧹 Cleaning npm's cache
- 📦 Installing the latest version
- ✅ Verifying the installation

## 🔧 Prerequisites

- Node.js and npm installed via nvm
- zsh shell (or adapt for bash)
- Claude Code previously installed

## 📥 Installation

### Step 1: Create the Update Script

```bash
cat > ~/.update-claude-code.sh << 'SCRIPT_EOF'
#!/bin/bash

echo "🔄 Updating Claude Code..."

# Step 1: Kill any running claude-code processes
echo "Stopping any running Claude Code processes..."
pkill -f claude-code 2>/dev/null

# Step 2: Remove the directory
echo "Removing old installation..."
rm -rf ~/.nvm/versions/node/v24.2.0/lib/node_modules/@anthropic-ai/claude-code

# Step 3: Clean npm cache
echo "Cleaning npm cache..."
npm cache clean --force

# Step 4: Install fresh
echo "Installing Claude Code..."
npm install -g @anthropic-ai/claude-code

# Step 5: Reload nvm and verify
echo ""
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

if command -v claude-code &> /dev/null; then
    echo "✅ Claude Code updated successfully!"
    claude-code --version
else
    echo "⚠️  Installation completed but command not found in PATH."
    echo "Please restart your terminal or run: source ~/.zshrc"
fi
SCRIPT_EOF

chmod +x ~/.update-claude-code.sh
```

### Step 2: Add Alias to Your Shell

For **zsh** (macOS default):
```bash
echo 'alias update-claude-code="~/.update-claude-code.sh"' >> ~/.zshrc
source ~/.zshrc
```

For **bash**:
```bash
echo 'alias update-claude-code="~/.update-claude-code.sh"' >> ~/.bashrc
source ~/.bashrc
```

### Step 3: Verify Installation

```bash
# Check if alias exists
alias update-claude-code

# Check if script is executable
ls -la ~/.update-claude-code.sh
```

## 🎯 Usage

Simply run:
```bash
update-claude-code
```

## 🔍 Troubleshooting

### Script shows no output
Check if the script file has content:
```bash
cat ~/.update-claude-code.sh
```
If it's empty, recreate it using Step 1 above.

### Command not found after update
Reload your shell configuration:
```bash
source ~/.zshrc  # or ~/.bashrc
```

### Different Node.js version
If you're using a different Node.js version, update line 11 in the script to match your version:
```bash
# Find your current Node version
node --version

# Update the path in the script accordingly
# Example for v20.x.x:
rm -rf ~/.nvm/versions/node/v20.x.x/lib/node_modules/@anthropic-ai/claude-code
```

### Permission errors
If you get permission errors, you may need to add `sudo`:
```bash
sudo rm -rf ~/.nvm/versions/node/v24.2.0/lib/node_modules/@anthropic-ai/claude-code
```

## 🐛 Why This Script Exists

npm sometimes fails to update `@anthropic-ai/claude-code` with an `ENOTEMPTY` error:
```
npm error ENOTEMPTY: directory not empty, rename...
```

This script works around that issue by manually cleaning up before reinstalling.

## 📝 License

Free to use and modify as needed!

---

**Created:** October 2025  
**Tested on:** macOS with nvm + zsh
