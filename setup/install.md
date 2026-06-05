# Install the operator foundation

Copy and paste one box at a time. Start in the built-in Mac Terminal (Applications, Utilities, Terminal). After iTerm2 is installed, switch to it for the rest.

## 1. Install Homebrew

```
BREW_URL=https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh
/bin/bash -c "$(curl -fsSL $BREW_URL)"
```

If Homebrew prints different next steps after install, follow those. Then add it to your shell path (works on Apple Silicon and Intel):

```
if [ -x /opt/homebrew/bin/brew ]; then
  BREW=/opt/homebrew/bin/brew
elif [ -x /usr/local/bin/brew ]; then
  BREW=/usr/local/bin/brew
fi
BREW_LINE='eval "$('$BREW' shellenv)"'
grep -qxF "$BREW_LINE" ~/.zprofile || echo "$BREW_LINE" >> ~/.zprofile
eval "$($BREW shellenv)"
```

## 2. Install the core tools

```
brew install --cask iterm2
brew install tmux git ripgrep node
brew install --cask obsidian
brew install --cask 1password
brew install --cask 1password-cli
```

Open iTerm2 and run the rest there:

```
open -a iTerm
```

## 3. Install Claude Code

```
curl -fsSL https://claude.ai/install.sh | bash
CLAUDE_PATH='export PATH="$HOME/.local/bin:$PATH"'
grep -qxF "$CLAUDE_PATH" ~/.zshrc || echo "$CLAUDE_PATH" >> ~/.zshrc
export PATH="$HOME/.local/bin:$PATH"
claude --version
claude doctor
```

Claude Code requires a paid Claude account (Pro or Max). Sign in when it opens.

## 4. Add shell shortcuts

```
cat <<'EOF' >> ~/.zshrc
alias cc='claude'
alias cc-danger='claude --dangerously-skip-permissions'
EOF
source ~/.zshrc
```

`cc` opens Claude Code normally. `cc-danger` skips permission prompts and should only be used in a trusted folder after the task is clear. Never use bypass mode for credentials, inboxes, billing, deletes, external sends, or anything externally visible.

## 5. Work in a persistent session

```
cd ~/path/to/ai-operator-starter-kit
tmux new -s operator
claude
```

To detach without killing the session, press Ctrl-b then d. Reattach later with `tmux attach -t operator`.

## 6. Point Claude at your rules

Inside Claude Code, tell it to read `CLAUDE.md` and follow it. From there, ask it to set up your Obsidian vault, adapt the example skills and agents, and start on your first real workflow.
