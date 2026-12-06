# CRACKRAMMER Arch Linux Repository (`[crackrammer]`)

Unified Arch Linux Pacman repository hosted on GitHub Pages for CRACKRAMMER open-source projects.

Repository Index: **https://crackrammer.github.io/arch-repo/**

## Setup

Add the repository block to `/etc/pacman.conf`:

```ini
[crackrammer]
SigLevel = Optional TrustAll
Server = https://crackrammer.github.io/arch-repo/arch/$arch
```

Refresh package databases:

```bash
sudo pacman -Sy
```

## Available Packages (`x86_64`)

| Package | Project | Install |
| --- | --- | --- |
| `omnireader` | [OmniReader](https://github.com/CRACKRAMMER/OmniReader) — Cross-platform local-first e-book reader (includes desktop entry & hicolor icons) | `sudo pacman -S omnireader` |
| `omnivault` | [OmniVault](https://github.com/CRACKRAMMER/OmniVault) — Self-hosted OBLP v1 book server + Admin Console + `systemd` unit | `sudo pacman -S omnivault` |
| `prismray` | [PrismLink](https://github.com/CRACKRAMMER/PrismLink) — PrismRay Desktop | `sudo pacman -S prismray` |
| `prismray-server` | [PrismLink](https://github.com/CRACKRAMMER/PrismLink) — PrismRay Server | `sudo pacman -S prismray-server` |
| `prismlink` | [PrismLink](https://github.com/CRACKRAMMER/PrismLink) — PrismLink Client | `sudo pacman -S prismlink` |
| `prismlink-relay` | [PrismLink](https://github.com/CRACKRAMMER/PrismLink) — PrismLink Relay | `sudo pacman -S prismlink-relay` |
