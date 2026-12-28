# setup

## Prerequisites

1. Install nerd font and apply it to terminal emulator
   1. (osx) `brew install --cask font-jetbrains-mono-nerd-font`
   2. (linux) `(cd /tmp && curl -fLo JetBrainsMono.zip https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip && mkdir -p ~/.local/share/fonts/JetBrainsMonoNerdFont && unzip -qo JetBrainsMono.zip -d ~/.local/share/fonts/JetBrainsMonoNerdFont && rm -f JetBrainsMono.zip) && fc-cache -fv ~/.local/share/fonts`
2. Additional setting for shell
   1. (zsh) Install. zsh-syntax-highlighting
3. Set up global agent prompt
```sh
ln -sf ~/.config/GLOBAL_AGENTS.md ~/.codex/AGENTS.md
ln -sf ~/.config/GLOBAL_AGENTS.md ~/.gemini/AGENTS.md
ln -sf ~/.config/GLOBAL_AGENTS.md ~/.claude/CLAUDE.md
```
