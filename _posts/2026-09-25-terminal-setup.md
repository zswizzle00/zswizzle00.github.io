---
layout: post
title: "One script for the same terminal everywhere"
summary: "Ghostty, zsh and powerlevel10k on macOS and Debian, set up by one install script."
tags: [tooling]
---
I bounce between a Mac and a few Debian machines, and every one of them had a slightly
different shell. Aliases missing here, a plugin missing there, a font that rendered the
prompt as boxes.

I put the whole setup in [ghostty_config](https://github.com/zswizzle00/ghostty_config).
`install.sh` detects the OS and then:

- installs the CLI tools I actually use,
- sets up oh-my-zsh with its plugins and the powerlevel10k prompt,
- installs a Nerd Font so the prompt icons render,
- writes `~/.zshrc` and a Ghostty config from the files in the repo.

```sh
git clone https://github.com/zswizzle00/ghostty_config.git
cd ghostty_config
./install.sh
exec zsh
```

The Ghostty config is split into a shared file plus one small file per OS, because font
sizes and keybindings differ a little between macOS and Linux. A new machine now takes
about five minutes to feel like home.
