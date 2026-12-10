```
:::    ::: :::   ::: :::::::::  :::::::::  :::::::::      :::     :::    ::: ::::    :::: 
:+:    :+: :+:   :+: :+:    :+: :+:    :+: :+:    :+:   :+: :+:   :+:    :+: +:+:+: :+:+:+
+:+    +:+  +:+ +:+  +:+    +:+ +:+    +:+ +:+    +:+  +:+   +:+  +:+    +:+ +:+ +:+:+ +:+
+#++:++#++   +#++:   +#++:++#+  +#++:++#:  +#++:++#:  +#++:++#++: +#+    +:+ +#+  +:+  +#+
+#+    +#+    +#+    +#+        +#+    +#+ +#+    +#+ +#+     +#+ +#+    +#+ +#+       +#+
#+#    #+#    #+#    #+#        #+#    #+# #+#    #+# #+#     #+# #+#    #+# #+#       #+#
###    ###    ###    ###        ###    ### ###    ### ###     ###  ########  ###       ###
```

# hyprraum &nbsp; [![bluebuild build badge](https://github.com/b1gBus/hyprraum/actions/workflows/build.yml/badge.svg)](https://github.com/b1gBus/hyprraum/actions/workflows/build.yml)

Opinionated, immutable Fedora Atomic OCI desktop image built on [Universal Blue (`base-main`, Fedora 45)](https://github.com/ublue-os/main) and [BlueBuild](https://blue-build.org/), centered around **Hyprland**.

<img width="1920" height="1080" alt="swappy-20260819_231729" src="https://github.com/user-attachments/assets/2cd2cdfa-75f7-4dbc-9e8e-ed9a91ce721e" />

## What's Inside

* **Base & Hygiene:** `ghcr.io/ublue-os/base-main` (Fedora 45) with `install-weak-deps: false`, Homebrew enabled (`brew-analytics: false`), and default Firefox/Nano stripped.
* **Wayland / Hyprland Stack:** `hyprland`, `quickshell`, `waybar`, `fuzzel`, `foot`, `sddm`, `dunst`, `hyprlock`, `hypridle`, `hyprpaper`, `hyprpolkitagent`, plus `grim`/`slurp`/`swappy` screenshot workflow.
* **CLI & Dotfiles Workflow:** `stow`, `neovim`, `tmux`, `zsh`, `starship`, `yazi`, `ripgrep`, `fd-find`, `bat`, `fzf`, `eza`.
* **System Flatpaks (Flathub):** LibreWolf, Thunderbird, OnlyOffice, LocalSend, and Loupe.
* **Fonts & Theme:** Nerd Fonts (`FiraCode`, `JetBrainsMono`, `NerdFontsSymbolsOnly`), Google Fonts (`Inter`, `Roboto`, `Open Sans`), and Bibata Modern Ice cursor.

## Installation

> [!WARNING]  
> [OSTree native containers](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable) — test in a VM or keep a working pinned deployment before rebasing.

To rebase an existing Fedora Atomic installation to the latest build:

1. Rebase to the unsigned image first to install signing keys and policies:
   ```bash
   rpm-ostree rebase ostree-unverified-registry:ghcr.io/b1gbus/hyprraum:latest
   systemctl reboot
   ```
2. Switch to the Cosign-signed image:
   ```bash
   rpm-ostree rebase ostree-image-signed:docker://ghcr.io/b1gbus/hyprraum:latest
   systemctl reboot
   ```

The `latest` tag follows the Fedora release pinned in [`recipes/recipe.yml`](recipes/recipe.yml), preventing unintended major-version jumps.

## ISO

Offline ISOs can be generated locally on Fedora Atomic using the [BlueBuild ISO guide](https://blue-build.org/how-to/generate-iso/#_top).

## Verification

Images are signed with [Sigstore](https://www.sigstore.dev/) [cosign](https://github.com/sigstore/cosign). Verify using [`cosign.pub`](cosign.pub):

```bash
cosign verify --key cosign.pub ghcr.io/b1gbus/hyprraum:latest
```
