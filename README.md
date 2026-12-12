# dotfiles

A new machine ready with one command. Development happens in a container that has the same shell and editor as the host.

- **[chezmoi](https://chezmoi.io)** manages the config files (`home/`). Templates handle the differences between macOS, WSL and the container.
- **[mise](https://mise.jdx.dev)** installs tools the same way everywhere: base tools on every machine, languages and dev tools per project.
- **Homebrew** is used only for macOS GUI apps (`home/dot_config/homebrew/Brewfile.tmpl`).
- **devbox** is a container image built from these same dotfiles. Every machine builds it locally, so no registry is needed. It works with both Podman and Docker.

## Installation

### macOS
```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/trinne/dotfiles/main/install.sh)"
```
Installs the Xcode Command Line Tools (if they are missing, run the command again after the dialog), Homebrew, the Brewfile apps, the selected container engine, Docker Sandboxes (`sbx`), the base tools and the macOS defaults, and builds the devbox image. On the first run it asks:

| Question | Default |
|---|---|
| Git `user.name` / `user.email` | – |
| Toolsets to install globally on the host | none |
| Container engine (`podman` / `docker`) | `podman` |
| Color theme (`tokyonight-storm` / `nord` / `catppuccin-mocha`) | `tokyonight-storm` |
| Desktop machine? (plain Linux only) | yes if a graphical session is running |

The answers are stored in `~/.config/chezmoi/chezmoi.toml`. Change them later with `chezmoi init --prompt && chezmoi apply`.

### Windows (WSL)
1. In PowerShell: `wsl --install -d Ubuntu`
2. In Ubuntu, run the same command as above.

Installs the base apt packages, the selected container engine directly inside WSL (Podman or Docker Engine, no Docker Desktop), Docker Sandboxes (`sbx`, also inside WSL) and the base tools. On the Windows side it installs the terminal font, Alacritty (winget) with its config, and a Windows Terminal profile `<distro> (dotfiles)` with the color schemes (see [Fonts and terminal](#fonts-and-terminal)). Finally run `wsl --shutdown` so that the default shell and group memberships take effect. If the devbox image build was skipped because the engine was not usable yet (e.g. the Docker group membership), the image is built on the first `devbox` run.

### Linux (Ubuntu)
The same command as above. It works like WSL without the Windows parts: apt packages, the container engine, Docker Sandboxes (`sbx`) and the base tools.

- **Desktop:** also installs the terminal font, Alacritty and the GUI apps from `packages/snap.txt` (VS Code, IntelliJ IDEA, Vivaldi, Spotify, 1Password) via snap.
- **Server / headless:** command-line tools only.

chezmoi asks which one the machine is (the default comes from whether a graphical session is running). Override it with `DOTFILES_DESKTOP=1` or `DOTFILES_DESKTOP=0`.

## What is installed where

| | Host (mac / WSL) | devbox container |
|---|---|---|
| **Base**: zsh, starship, fzf, zoxide, git, chezmoi, mise, tmux, Neovim (+ tree-sitter CLI), rg, fd, bat, eza, jq, yq, gh, lazygit, delta | ✓ | ✓ (in the image) |
| **Container engine**: Podman or Docker/OrbStack | ✓ | – |
| **Docker Sandboxes** (`sbx`, microVMs for AI agents) | ✓ | – |
| **Toolsets**: node, python, java, kotlin, clojure, k8s, aws, shell | only the selected ones | from the project's `mise.toml` |

- The base tools are defined in `home/dot_config/mise/config.toml`.
- Toolsets are defined in `home/.chezmoidata/toolsets.toml`. A toolset added there is available both to the `toolset` command and as a host option.

### Toolsets in a project
```sh
cd ~/projects/foo
toolset list               # show the available toolsets
toolset add node clojure   # writes ./mise.toml and installs the tools
```
`toolset add` is a shortcut for `mise use`. Edit versions directly in `mise.toml`, or add any other tool with `mise use <tool>@<version>`.

## Themes

Three color themes are installed: **Tokyo Night Storm** (default), **Nord** and **Catppuccin Mocha**. One theme is active everywhere: Alacritty, Windows Terminal, tmux, fzf, starship, k9s and bat/delta, both on the host and in the devbox image.
```sh
theme                      # show the active theme
theme list                 # list the themes
theme set nord             # switch: regenerates the configs, reloads tmux, rebuilds the devbox image
```
- The palettes are defined once in `home/.chezmoidata/themes.toml`, and every themed config is generated from them. To add a theme, add its palette there and its name to the choice list in `home/.chezmoi.toml.tmpl`.
- Most CLI tools (eza, lazygit, git) use the terminal's 16 colors, so they follow the theme automatically.
- **Neovim** follows the theme too: the active theme name is written to `~/.config/dotfiles/theme`, and the [nvim config](https://github.com/trinne/nvim) maps it to a colorscheme and watches the file, so running nvim instances switch along with `theme set`. Interactive shells also export it as `$COLOR_THEME`.

## Fonts and terminal

The terminal is **Alacritty** with **MesloLGS Nerd Font Mono** on every desktop:

| | Font | Alacritty | Config |
|---|---|---|---|
| macOS | Brewfile cask | GitHub release (the Homebrew cask is disabled) | `~/.config/alacritty/alacritty.toml` |
| Linux desktop | downloaded to `~/.local/share/fonts` | snap | `~/.config/alacritty/alacritty.toml` |
| WSL | installed for the Windows user | winget | generated in `~/.config/dotfiles-windows/`, copied to `%APPDATA%\alacritty\` |

On WSL, Alacritty opens straight into the default WSL distribution (`wsl --set-default <name>`), so it works the same with several WSL instances. Windows Terminal gets a `<distro> (dotfiles)` profile for each instance that has been set up, with the same font and theme; set it as the default profile in Windows Terminal's settings if you use it.

The tmux prefix is `Ctrl+Space`. On WSL and in devbox `Ctrl+b` works too, because Windows terminals can deliver `Ctrl+Space` as a plain space. The Windows Alacritty config therefore sends `Ctrl+b` when you press `Ctrl+Space`; in other Windows terminals use `Ctrl+b` if `Ctrl+Space` does not work.

## Developing in a container

### devbox (command line)
`devbox` opens the current directory in a container at `/workspace`. The container has the same zsh, tmux and nvim as the host. The tools from the project's `mise.toml` are installed on first start.
```sh
cd ~/projects/foo && devbox          # interactive zsh
devbox lein test                     # a single command with the project's tools
DEVBOX_ARGS="-p 3000:3000" devbox    # publish a port for a dev server
DEVBOX_DOCKER=1 devbox               # expose the host container API (Testcontainers)
devbox build                         # rebuild the image (--pull: also a fresh Debian base)
```

| Volume | Contents |
|---|---|
| `devbox-mise` | project tools, shared by all projects (e.g. Java is downloaded once) |
| `devbox-nvim` | nvim plugins, treesitter parsers, mason language servers |
| `devbox-cache` | caches, e.g. jdtls project indexes |
| `devbox-gradle` | Gradle dependencies and wrapper distributions |
| `devbox-history` | zsh history |

The base tools live system-wide in the image (`/usr/local/share/mise`), so the volume never hides them and a new image always brings new base tools.

### The image is built locally
The image is not published to any registry. Each machine builds it from its dotfiles checkout `~/.local/share/chezmoi` as `localhost/devbox:latest`:
- **Bootstrap** (`install.sh`) builds the image if the container engine is already usable.
- **`devbox`** builds the image automatically if it does not exist yet.
- **`chezmoi update`** rebuilds the image when the files that go into it (`home/`, `container/`, `packages/`, `install.sh`) have changed.
- **`devbox build --pull`** builds it manually. Run it, for example, when you want the latest versions of the base tools.

Local, not yet pushed dotfiles changes are included as soon as you run `devbox build`.

The git identity is passed in from the host. The SSH agent is forwarded on Linux/WSL, and on macOS with Docker/OrbStack.

### VS Code / JetBrains (Dev Containers)
Copy `container/devcontainer/devcontainer.json` to the project's `.devcontainer/` directory. It uses the same local image (`localhost/devbox:latest`; run `devbox build` if it does not exist yet) and the same volumes, and `postCreateCommand` installs the tools from the project's `mise.toml`. With Podman, VS Code needs the setting `"dev.containers.dockerPath": "podman"`.

## Starting a project

The same process for any stack (a web frontend, Kotlin, or both in one repo). The AI agent (Claude Code) works in a **Docker Sandbox**; you work in **devbox**. Both see the same project folder.

| | sbx | devbox | host |
|---|---|---|---|
| Who | the agent | you | you |
| Isolation | own microVM, network policy, no access to the host | container, your files and git identity | – |
| Tools | the project's `mise.toml` (install mise once per sandbox) | the project's `mise.toml` + nvim, tmux | git, gh, browser, IDE |

Install dependencies (`node_modules`, native builds) only in Linux (devbox or sbx), not on the macOS host: the two would overwrite each other's platform-specific binaries.

1. **Create the repo and choose the tools.**
   ```sh
   mkdir ~/projects/foo && cd ~/projects/foo && git init
   toolset add node kotlin        # any combination: writes ./mise.toml
   ```
2. **Scaffold inside devbox** with the ecosystem's own tool, e.g. `devbox pnpm create vite` (or [Vite+](https://viteplus.dev) `vp create`) or `devbox gradle init`. Commit the result as the baseline.
3. **Define the entry points as mise tasks** in `mise.toml`: the same names in every project, delegating to the ecosystem tools and failing with a non-zero exit code:
   ```toml
   [tasks.check]                  # format, lint, typecheck, test
   depends = ["check:web", "check:api"]
   [tasks."check:web"]
   run = "pnpm exec vp check && pnpm exec vp test"
   dir = "web"
   [tasks."check:api"]
   run = "./gradlew check"
   dir = "api"
   ```
   `mise run check` is then the one command for you, the agent and CI ([`jdx/mise-action`](https://github.com/jdx/mise-action)). Also add `test`, `build` and `dev` as needed. If a project already uses [Task](https://taskfile.dev), its `Taskfile.yml` takes this role (`mise use task`).
4. **Write the agent instructions for this project.** After scaffolding, let the agent draft `CLAUDE.md` (Claude Code: `/init`) and edit it: the stack, the `mise run …` commands, conventions, what it must ask before doing (e.g. new dependencies). Every project writes its own.
5. **Start the agent in a sandbox** from the project folder: `sbx run claude`. In a new sandbox, have it install mise first (`curl https://mise.run | sh && mise install`). Approve network access when the sandbox asks. For a dev server, bind it to `0.0.0.0` and publish the port: `sbx port publish <sandbox> 5173:5173`.
6. **Work one task per branch.** The agent implements, runs `mise run check`, commits and opens a pull request. You review the diff and try it in devbox (`DEVBOX_ARGS="-p 5173:5173" devbox`). When CI is green, you merge.

### Kubernetes projects
- `toolset add k8s`: kubectl, helm, k9s, stern, kind and kustomize.
- The agent gets its own disposable cluster: run the sandbox from the Docker-enabled template (`claude-code-docker`) and create a `kind` cluster inside it. Never give a sandbox a kubeconfig for a real cluster; shared clusters are deployed by CI/GitOps.
- For yourself, a `kind` cluster on the host's container engine, used from devbox with `DEVBOX_DOCKER=1 devbox`.

## Container engine: Podman or Docker

The engine is chosen in `chezmoi init`, and `devbox` uses it automatically (`DEVBOX_ENGINE=docker devbox` switches for a single run).

| | Podman (default) | Docker |
|---|---|---|
| macOS | `podman` + Podman Desktop, VM via `podman machine` | OrbStack |
| WSL / Linux | apt `podman`, rootless, no daemon | Docker Engine (get.docker.com) |
| File ownership in `/workspace` | preserved (`--userns=keep-id`) | the container's `dev` is uid 1000; works when the host user is also 1000 (the WSL default) |
| SSH agent on macOS | not forwarded: use HTTPS + `gh auth login` in the container | forwarded |
| Docker API (Testcontainers, compose) | `DOCKER_HOST` points to Podman's socket, `docker` is an alias for `podman`, `docker-compose` (via mise) serves `podman compose` | native |

**Docker Sandboxes** (`sbx`) is standalone and needs neither Docker Desktop nor Docker Engine, because it runs sandboxes in its own microVMs. It therefore works alongside Podman. It is installed with Homebrew on macOS and from Docker's apt repository on Linux and WSL (only the repository, not Docker Engine). Local sandboxes need a hypervisor: on Linux/WSL `/dev/kvm` (WSL: nested virtualization, on by default on Windows 11). Sign in once with `sbx login`; `sbx diagnose` checks the setup.

## Neovim

- **Installation:** mise installs it as a base tool (`neovim` in `home/dot_config/mise/config.toml`), together with the `tree-sitter` CLI that nvim-treesitter uses to build parsers. The config needs Neovim 0.12+.
- **Config:** not in this repo but in its own repo, [`trinne/nvim`](https://github.com/trinne/nvim). chezmoi clones it to `~/.config/nvim` (`home/.chezmoiexternal.toml.tmpl`) and `chezmoi update` refreshes it weekly.
- **Editing:** `~/.config/nvim` is a regular git repo. Edit it there, commit and push to `trinne/nvim`.
- **Plugins:** the built-in `vim.pack` installs them on first start, at the revisions in the config's `nvim-pack-lock.json`. Update with `:PackUpdate`, then commit the lockfile in `~/.config/nvim`. In the container, plugins live in the `devbox-nvim` volume.
- **Language tools:** mason installs language servers, formatters and debug adapters only for runtimes on `PATH`: Node tools need `node`, Java/Kotlin tools need `java`. On a host without the `node` toolset there are no npm-based servers. In a devbox container, the project's `mise.toml` brings the runtime.
- **Keys:** press `<space>` and wait, and which-key shows what follows. `<space>?` lists the buffer's keymaps. The full list is in the nvim repo's README.
- **Theme:** nvim reads the active theme from `~/.config/dotfiles/theme` (see [Themes](#themes)). The theme names are a contract between the two repos: adding a theme here also needs its colorscheme in `lua/trinne/theme.lua` in the nvim repo.

## Everyday use

| What | Command |
|---|---|
| Edit a file | `chezmoi edit ~/.zshrc` (or edit in the repo and `chezmoi apply`) |
| Pull and apply changes | `chezmoi update` |
| Show the differences | `chezmoi diff` |
| Change the theme | `theme set <name>` |
| Change the toolset, engine or desktop choice | `chezmoi init --prompt && chezmoi apply` |
| Upgrade tools | `mise upgrade` |
| Remove unused tool versions | `mise prune` |

Machine-specific, unversioned settings: `~/.config/zsh/local.zsh.local` and `~/.config/git/local`.

## Layout

```
install.sh                    bootstrap (mise → chezmoi init --apply)
packages/apt.txt              Debian/Ubuntu packages for hosts and the image
packages/snap.txt             GUI apps for Linux desktops
home/                         chezmoi source (.chezmoiroot)
  .chezmoi.toml.tmpl          environment detection, git identity, toolset and engine choice
  .chezmoidata/toolsets.toml  toolset definitions
  .chezmoidata/themes.toml    color theme palettes
  .chezmoiexternal.toml.tmpl  zsh plugins, tpm, nvim config (trinne/nvim), bat themes, Meslo Nerd Font
  .chezmoiscripts/            packages, brew bundle, mise install, chsh, container engine, sbx,
                              desktop (Linux apps, Windows side), macOS defaults, image build
  .chezmoitemplates/          shell snippets shared by the scripts
  dot_local/bin/              devbox, devbox-init (container entrypoint), toolset, theme, wsl-open (WSL)
  dot_zshenv.tmpl, dot_zprofile.tmpl, dot_zshrc.tmpl, dot_config/...
container/Dockerfile          devbox image
container/devcontainer/       devcontainer.json template
.github/workflows/test.yml    tests (container, Linux host and desktop, macOS, devbox build × podman/docker), also weekly
```

The image can also be built from another checkout, e.g. while developing this repo:
```sh
DEVBOX_SOURCE=~/projects/dotfiles devbox build
```
