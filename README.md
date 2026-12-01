# EnvironmentSetup

Scripts, fonts and profiles for setting up a new machine to my specs.

- macOS: `01 - Setup Mac Environment.sh` (Homebrew-based) — **actively maintained**
- Windows: `01 - Setup Windows environment.ps1` (winget-based) — **stale, see below**
- WSL/Ubuntu: `01 - Setup Ubuntu Environment WSL.sh` — **broken, never run successfully**

> **Only the macOS script is actively maintained.** I no longer work on Windows machines, so the
> PowerShell script is stale: it has been hardened and statically verified, but it has not been run
> on a real Windows machine in a long time, and it provisions none of the AI tooling the macOS
> script does (no Node/nvm, no Pi, Claude Code or Copilot CLI, no skills bootstrap). It also still
> installs .NET SDK 6 and 7, both out of support. Treat it as a starting point that needs a rework
> and a real test run before trusting it. The WSL/Ubuntu script is worse — it has a syntax error on
> line 4 and has therefore never executed at all; see
> [Reviving the WSL/Ubuntu script](#reviving-the-wslubuntu-script).

## Running the setup

Run each script **from the repo root** — they copy config files using relative paths. The macOS
script `cd`s to its own directory first and verifies it found the repo, so it tolerates being
invoked from elsewhere; the Windows script checks the folders it needs and stops with a clear
message if you run it from the wrong place. The macOS and Windows scripts are idempotent:
re-running updates installed packages and skips what's already present. **The WSL/Ubuntu script
does not currently run at all** — it has a syntax error and has never executed successfully; treat
it as unmaintained until it is repaired or retired.

The macOS and Windows scripts **stop at the first failing cmdlet/command** rather than continuing
with a half-configured machine. Fix the reported problem and re-run. Steps that are expected to
fail benignly on some machines (a missing .NET SDK, an unavailable optional package, a missing
GitHub SSH key) print a `WARNING` and continue instead.

> **Exception — native executables on Windows.** The PowerShell script deliberately sets
> `$PSNativeCommandUseErrorActionPreference = $false`, because `winget upgrade` returns a non-zero
> exit code whenever a package is already current, which would otherwise abort the run. The
> consequence is that failures from `winget` and `git config` are **not** caught and pass silently —
> check their output if a package or your Git identity seems missing afterwards.

Re-running is safe, with two caveats. First, the `.backup` copies the macOS script makes (`~/.zshrc`,
`~/.claude/settings.json`, `~/.pi/agent/*.json`) are **overwritten on every run**, so after a second
run they hold the previous run's files rather than your originals. Two backups do survive re-runs:
the Neovim one (`~/.config/nvim.backup-<timestamp>`) is timestamped, and on Windows the *first*
backup is kept at `$PROFILE.bak` (your original) while later runs write `$PROFILE.<timestamp>.bak`
containing the repo profile — so restore from `$PROFILE.bak`, **not** from a timestamped file.
Second, some configs are replaced with **no backup at all**: on macOS
`~/Library/Application Support/Code/User/settings.json`, `~/.config/ghostty/config`,
`~/.config/yazi/yazi.toml` and `~/custom-theme-oh-my-posh.json`; on Windows the Windows Terminal
and VS Code `settings.json`. Keep your own copy of anything you cannot lose.

### macOS

Requires Git and the Xcode Command Line Tools (`xcode-select --install`). Homebrew is installed
automatically if it's missing.

```sh
git clone https://github.com/BachEndDeveloper/EnvironmentSetup.git
cd EnvironmentSetup
bash "01 - Setup Mac Environment.sh"
```

This runs `brew bundle` against the [`Brewfile`](Brewfile) to install/upgrade all formulae, casks
and fonts; sets up the language runtimes (Node via nvm/LTS, a uv-managed Python, the .NET Aspire
CLI); installs the AI coding-agent CLIs (GitHub Copilot CLI, Claude Code, Pi, and Supacode) plus the
hunk diff reviewer; copies the zsh / Oh My Posh / Ghostty / VS Code / Claude Code / Pi configs into
place (backing up any existing `~/.zshrc`, `~/.claude/settings.json` and `~/.pi/agent/*.json`
first); restores my full LazyVim config into `~/.config/nvim` (plugins, extras and Mason LSPs); and
deploys the private AI-Skills repository at its newest release to `~/.local/share/ai-skills`,
registers that copy with Pi, and links Claude Code to it (never the development checkout). The
.NET SDK is a manual step (see **.NET / C#** below). Finish by setting the Rider fonts manually
(see [Rider](#rider-manual)).

Homebrew packages are declared in the [`Brewfile`](Brewfile) (the source of truth). Add/remove
entries there; regenerate it from a machine with `brew bundle dump --force --file=Brewfile`, or list
undeclared installs with `brew bundle cleanup --file=Brewfile`.

### Windows

> **Stale — needs a rework before it is trusted.** Not used or tested on a real machine for a long
> time. What is known to be outdated: no AI tooling at all (the macOS script installs Node/nvm, Pi,
> Claude Code, Copilot CLI, Supacode, hunk and the skills bootstrap; this one installs none of
> them), and it still requests `Microsoft.DotNet.SDK.6` and `Microsoft.DotNet.SDK.7`, which are both
> out of support. The error handling and font/profile logic were hardened and verified against a
> real PowerShell parser, but **never executed on Windows** — expect to fix things on first run.

Requires [winget](https://learn.microsoft.com/windows/package-manager/winget/) (App Installer) and
Git. Run from an **elevated (Administrator) PowerShell** — installing fonts writes to the system
fonts folder and registry. The script refuses to run unelevated rather than failing part-way
through.

> **Elevate the *same* account you intend to use.** If you elevate with a different administrator
> account, the script silently writes the PowerShell profile, the Oh My Posh theme,
> `git config --global`, and the Windows Terminal / VS Code settings into *that* account's profile,
> not yours — the installs succeed and the personalisation lands somewhere you won't see it.

```powershell
git clone https://github.com/BachEndDeveloper/EnvironmentSetup.git
cd EnvironmentSetup
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
& ".\01 - Setup Windows environment.ps1"
```

This installs the winget packages and bundled fonts, copies the Windows Terminal / PowerShell /
VS Code configs, and prompts for your Git username/email and optional QMK tooling. Afterwards, open
JetBrains Toolbox to install Rider/DataGrip, then set the Rider fonts manually.

### Reviving the WSL/Ubuntu script

`01 - Setup Ubuntu Environment WSL.sh` is **kept for reference only and must not be run as-is**. It
has a syntax error, so it has never executed successfully — `bash -n` fails on it today. It is not
deleted because WSL may come back; if it hasn't been revived by the next review, retire it instead,
because a broken script implies coverage that doesn't exist.

To bring it back, in roughly this order:

1. **Fix the syntax error on line 4** — `if ! command -v brew &> /dev/null then` needs a `;` or a
   newline before `then`. Nothing below this line has ever run. Gate on `bash -n` passing.
2. **Remove every `| echo`** — `brew install $1 | echo "Installed $1"` pipes output *into* `echo`,
   which ignores stdin and prints unconditionally, so every step reports success regardless of
   what happened. There are four of these.
3. **Fix the Linux font paths** — it copies to `/Library/Fonts` and `~/Library/Fonts`, which are
   macOS locations. Use `/usr/share/fonts` or `~/.local/share/fonts`, then `fc-cache -f`. Also fix
   the `cp Font/CascadiaCodeNF/*` typo (the directory is `Fonts/`).
4. **Add `set -euo pipefail`**, as the macOS script now has.
5. **Reconsider Homebrew on Linux** — it installs Linuxbrew just to get `zsh`, `git`, `terraform`,
   `azure-cli` and `exa`. `apt` plus the vendors' own repos is less friction, and `exa` is
   unmaintained (the macOS Brewfile already moved to `eza`).
6. **Decide the scope explicitly** — it currently has no AI tooling, no Neovim, no VS Code config
   and no skills bootstrap. Either port those blocks from the macOS script, or say here that WSL is
   deliberately shell-only.
7. **Back up before overwriting** — it copies `.zshrc` over the existing one with no backup.

The full list, with line references, is in `REVIEW-FINDINGS.md` (finding 1 and Phase B).

## Fonts

I use the [Monaspace](https://monaspace.githubnext.com/) family:

- **Editors** (VS Code, Rider): `Monaspace Neon`
- **Terminals** (Ghostty, VS Code integrated terminal, Rider terminal): `MonaspiceNe Nerd Font`
  (the Nerd-Font-patched Monaspace Neon, for icons/glyphs)
- **Frozen** (`font-monaspace-frozen`): static TTFs with all of Monaspace's stylistic sets baked
  in. Use these in editors that can't configure OpenType features / character variants per-font
  (Rider/JetBrains, Xcode) so ligatures and texture-healing render without extra config.

### macOS

Installed automatically by the setup script via Homebrew casks:

```sh
brew install --cask font-monaspace font-monaspice-nerd-font font-monaspace-frozen
```

### Windows

Font files are bundled in the `Fonts/` folder and installed by the Windows setup script
(Cascadia Code, JetBrains Mono and their Nerd Font variants). Monaspace is not yet wired into
the Windows installer — install it manually from the Monaspace releases or via the Nerd Fonts site.

## macOS specifics

- **Terminal:** Ghostty (config in `ghostty/`). The `iterm2/` folder is kept for history only and
  is no longer used.
- **VS Code:** settings copied to `~/Library/Application Support/Code/User/settings.json`.
- **Shell:** zsh config in `Zsh/`, Oh My Posh theme in `OhMyPosh/`. The `.zshrc` uses
  `bat`, `fzf`, `fd` and `zoxide`, which the setup script installs.
- **Containers:** [OrbStack](https://orbstack.dev) (Brewfile cask) is the container runtime,
  replacing Podman. Only its Docker engine is used: the setup script turns Kubernetes off, caps
  memory at 8 GiB (a ceiling, not a reservation) and keeps published ports local to this Mac via
  `orb config set`. Open OrbStack once after install to finish onboarding (admin prompt for
  `/var/run/docker.sock` and the CLI links); it then adds its PATH line to `~/.zprofile`. Use the
  plain `docker` / `docker compose` CLI. OrbStack is free for personal use only; commercial use
  needs a paid licence.
- **Neovim:** the script installs Neovim + ripgrep and restores my
  [LazyVim](https://www.lazyvim.org/) config from `nvim/` into `~/.config/nvim`, then runs
  `:Lazy sync` to install the **latest** LazyVim plus every plugin/extra the config declares (not
  version-pinned) — along with the Mason LSPs/formatters (auto-installed on first launch).
  Any existing config is backed up to `~/.config/nvim.backup-<timestamp>`. See `nvim/README.md`.
- **Claude Code:** my `~/.claude` customizations are captured in `ClaudeCode/` for restore after a
  reinstall — see `ClaudeCode/README.md`. `settings.json` holds the model, effort level and the
  enabled official plugins, plus an experimental flag; it carries **no hooks, no statusline, no secrets and no machine-specific paths**. The GSD
  ("get-shit-done") setup that previously supplied nine hooks and a statusline footer has been
  removed. Claude Code fetches the marketplace and installs the plugins itself on next launch.
- **Pi:** non-secret Pi settings, custom provider/model catalog, and local extensions are captured
  in `Pi/` and restored by the setup script. Repository-managed skills are instead cloned from the
  private AI-Skills repository into a deployment-only copy at its newest release. Declared packages install on first `pi` launch; no secrets are
  vendored (`/login` per provider afterwards). See `Pi/README.md`.
- **AI coding agents:** the script installs three terminal CLIs — **GitHub Copilot CLI**
  (`gh.io/copilot-install`) and **Claude Code** (`claude.ai/install.sh`) as standalone binaries in
  `~/.local/bin`, and **Pi** (`@earendil-works/pi-coding-agent`) as an npm global. Each needs a
  one-time `/login` on first run. `~/.local/bin` is added to `PATH` in `Zsh/.zshrc`.
  **Supacode** is installed separately via the [`Brewfile`](Brewfile), and **hunk** as an npm
  global (see below).
- **hunk:** [hunk](https://github.com/modem-dev/hunk) (`hunkdiff` on npm) is a review-first terminal
  diff viewer built for reviewing agent-generated changes. Installed as an npm global
  (`npm i -g hunkdiff`, needs Node 18+). Use `hunk diff` to review the working tree (including
  untracked files), `hunk diff --watch` to auto-reload as it changes, and `hunk show [rev]` to
  review a commit. Docs: [hunk.dev](https://hunk.dev).

### Agent skills — who installs what

Skill and plugin *content* is never vendored in this repository; it is always pulled from upstream.
Two sources feed the agents:

| Source | Pi | Claude Code |
| --- | --- | --- |
| [AI-Skills](https://github.com/BachEndDeveloper/AI-Skills) (private) | deployed to `~/.local/share/ai-skills` and registered as a local Pi package at its newest release tag | symlinks to that same released deployment |
| Supacode | — | Supacode installs its own skills **and** its surface-tracking hooks when it is installed via the [`Brewfile`](Brewfile) |

The upstream `dotnet/skills` and `microsoft/aspire-skills` collections were dropped on 2026-11-11
to avoid skill bloat; useful third-party skills are imported into AI-Skills as managed snapshots
instead. Supacode's contributions are deliberately left
out of `ClaudeCode/settings.json`, since vendoring them would fight with Supacode on every launch.

### MCP servers

The [MCP](https://modelcontextprotocol.io/) servers this machine runs are declared in
[`MCP/servers.json`](MCP/servers.json) and installed by `MCP/install-mcp-servers.sh`, which the
setup script calls. The two managed Git servers are deployed at their newest release tags under
`~/.local/share/mcp/`, never from working checkouts. Four additional Pi servers are declared as
machine-local references, with a read-only missing-entry check and documented manual auth/config
steps. Adding a server is a data change in the manifest. **Our repositories run releases**: see
[`RELEASES.md`](RELEASES.md) for the release/deployment contract and external-server exceptions.

- **Claude Desktop:** local MCP config is merged with a backup; remote connectors remain manual.
- **Claude Code:** `claude mcp add-json --scope user`, never hand-editing `~/.claude.json`.
- **Pi:** keeps **pi-mcp-adapter**, with built-in MCP disabled. The installer uses `pi mcp add` to
  write `~/.pi/agent/mcp.json`, which the adapter reads alongside `~/.config/mcp/mcp.json`.

Local Node servers launch through `~/.local/bin/mcp-node`, following nvm's `default` alias.
See [`MCP/README.md`](MCP/README.md) for the six-server inventory, machine-local checks and auth.

No secrets or tenant ids live here. To override the M365 tenant on a machine:

```sh
M365_TENANT_ID=<your-tenant-id> bash "01 - Setup Mac Environment.sh"
```

Each server prints its own one-time sign-in step (for m365, `npm run auth`) at the end of its
install. See [`MCP/README.md`](MCP/README.md) for the full pattern.

The m365 server's two capability gates — `ALLOW_SEND` and `ALLOW_DELETE`, both default-off — are set
in `MCP/servers.json`, never in a host's own config: the installer rebuilds each host `env` block
from that file and drops anything added by hand. See
[Capability gates](MCP/README.md#capability-gates).

### Personal AI skills

Personal skills live in the private [AI-Skills](https://github.com/BachEndDeveloper/AI-Skills)
repository, not in this machine-setup repository. Full macOS setup calls
`scripts/install-ai-skills.sh`, which deploys a detached release copy at
`~/.local/share/ai-skills` (or `AI_SKILLS_DIR`), registers it with Pi and relinks
Claude Code skills. It never installs from the development checkout.

The repository URL and default release rule live in `scripts/install-ai-skills.sh`
(`AI_SKILLS_REPO`, `AI_SKILLS_REF`). `latest` follows the newest stable release tag;
set `AI_SKILLS_REF` to an exact tag only to hold a machine back (see
[`RELEASES.md`](RELEASES.md)). Shipping a skill change means releasing AI-Skills,
not editing this repository.

AI-Skills and managed MCP clones try GitHub SSH first. On an **SSH authentication
failure** (for example, no loaded key), the shared clone helper retries the same
repository over HTTPS using existing Git credential helpers. No credentials are
embedded; HTTPS terminal password prompts are disabled. Private repositories
still require authorised access (configure GitHub HTTPS authentication beforehand
if SSH is unavailable). Host-key, network and other failures do not trigger a
fallback. Existing deployments keep their current origin for fetches; this is a
clone fallback, not a remote migration. Failed access/release installation warns
and skips the skills bootstrap during full setup.

## Local search (qmd)

Use the **separate, standalone** installer; full macOS setup also calls it after
MCP/AI-Skills and before the on-demand memory runner/disabled scheduler template. It pins npm-global
**`@tobilu/qmd@2.8.3`** and ensures Homebrew SQLite. Requirements: Node >=22, npm,
Homebrew, Python 3 and macOS Ruby's standard-library YAML parser. Bun is not
required by the npm distribution. Git/pgrep are used for rebuild safety checks.

```sh
bash scripts/install-qmd.sh              # validate/copy config, install, update, embed
bash scripts/install-qmd.sh --no-embed   # configure/update, defer embeddings/models
bash scripts/install-qmd.sh --rebuild    # fresh named index; retain model cache
bash scripts/install-qmd.sh --check      # read-only doctor; no repair or proposal
```

**Canonical config:** `$MEMORY_REPO/qmd/dailydriver.yml` belongs in private
DailyDriver, reviewed and committed **by Martin**, never in this public repository.
If absent, installation writes an **uncommitted proposal** with four generic
collections/contexts and explicit upstream model pins, then prints the manual
review/commit command. It never runs Git add/commit/push or changes memory files.
Existing canonical config is authoritative: no ad hoc collection/context changes.

Portable canonical paths use literal `$MEMORY_REPO/memory/...` tokens for `wiki`,
`archive/decisions`, `archive/sources` and `bank`, each with `**/*.md`. The installer
validates before installing, renders only those paths into
`~/.config/qmd/dailydriver.yml`, and validates resolved roots again. All other
bytes are preserved. Quarantine, core, other roots and any `update:` key are
refused. Repository resolution is `MEMORY_REPO` → `memoryRepo` in
`~/.config/memory-mcp/config.json` → `$HOME/source/DailyDriver`.

The disposable index lives at `~/.cache/qmd/dailydriver.sqlite`; models download
on first use to `~/.cache/qmd/models/`. **Never copy or commit either.** Rebuild on
a new machine by cloning DailyDriver and running the installer, not by migrating
cache files. `--rebuild` discards only this named index/sidecars, refuses running
qmd, an active WAL or a held memory writer lock, then updates/embeds. Existing
indexes with changed names/roots/masks/ignore globs **require `--rebuild`**: qmd
otherwise retains orphan rows from removed collections/paths. Labels alone need
no rebuild. **Go-live needs `--rebuild`** because the benchmark used a lane-worktree
root and extra ignore globs. Rebuild time is **not yet measured
(hardware-dependent)**; allow additional time for cold model downloads (roughly
2 GB for all models).

`--check` verifies the pin, canonical/rendered-copy consistency, installed-YAML
topology and last embedded-chunk age without writing; it prints `topology: matches`
or `topology: differs (rebuild required)`. `mcp-node`
adds local launchers and the selected Node bin to GUI-host PATH; the qmd installer
supplies a local launcher for custom npm prefixes. No `MEMORY_QMD_BIN` entry in
`MCP/servers.json` is needed, and qmd's own MCP server/skill is not registered.
Agents use `memory_search`; memory-mcp owns retrieval policy and BM25 fallback.

See [the qmd ADR/runbook](docs/qmd.md) for exact model pins, private-config
ownership, rebuild guards, upgrade procedure, doctor caveats and GUI discovery.
Sandbox gate (temporary HOME; real YAML/Node; mocked installers/Git/process check):

```sh
python3 scripts/test-qmd-install.py
```

## Daily memory run

**On demand only (DEC-0029); no scheduled automation until further notice.** Martin
wants to watch the runs first. Run it yourself, or explicitly ask for a run:

```sh
bash scripts/memory-run.sh daily
bash scripts/memory-run.sh catch-up
bash scripts/memory-run.sh daily --model provider/id
bash scripts/memory-run.sh status
```

`daily` invokes `pi -p --no-session 'Run the memory-daily skill.'`; `catch-up` uses
`run memory-daily catch-up`. Both stream to your terminal **and** the private
Copenhagen-dated `~/Library/Logs/memory-daily/YYYY-MM-DD.log`, then print the final
`MEMORY-DAILY` marker and log path. `--model` overrides `MEMORY_DAILY_MODEL` for the
run; otherwise Pi's default applies. A nonzero exit, FAILED marker or missing/invalid
terminal marker fails the wrapper; PARTIAL exits successfully but requires review.
No log content is interpreted as instructions.

`status` shows the latest log's latest-attempt summary and marker, launchd loaded
state (`install-memory-daily.sh --status`), and the read-only qmd doctor
(`install-qmd.sh --check`). It does not start Pi/MCP, refresh an index, create state
or enable anything. Missing/truncated summaries are explicit; earlier successes
are not substituted. A failed qmd check produces a nonzero status exit.

The shared runner retains read-only preflight (Python/Pi, DailyDriver checkout,
memory/M365 registration shape), nvm PATH discovery, Copenhagen TZ, private logs
with 30-day retention, overlap/stale-lock protection and generic failure/partial
notifications. Preflight is **not** an auth/health check. Authenticate interactively
and review the deployed `memory-daily`/`second-brain` skills first. Runs can write
memory within the skill and MCP gates; core remains reviewed. No confirmation,
login or configuration change is granted by the runner. Keep logs out of this
public repository.

Full macOS setup installs `~/.local/share/memory-daily/memory-run.sh` (same arguments),
shared helpers and a disabled launchd template (`Disabled=true`, `RunAtLoad=false`).
It calls `--install-disabled`, **ignores `MEMORY_DAILY_ENABLE` and prior opt-in for
loading**, and never loads/reloads a schedule. A previously loaded job is left
untouched with a prominent warning; explicitly disable it rather than leaving it
running under the on-demand policy. Old Cowork tasks are not resumed or modified.

```sh
bash scripts/install-memory-daily.sh --install-disabled  # install on-demand files
bash scripts/install-memory-daily.sh --disable           # unload/persist opt-out
bash scripts/memory-run.sh status
```

`install-memory-daily.sh --enable` remains available for **future automation, not
now**. The standalone default installer preserves prior opt-in; use
`--install-disabled` for today's policy. See [the future automation
plan](docs/memory-automation.md) for readiness criteria, enable/disable controls,
risks, launchd/timezone details, and staged collect → compile → weekly lint rollout.

Sandbox regression gate (temporary HOME; mocked Pi/launchctl/qmd/osascript):

```sh
python3 scripts/test-memory-daily.py
```

## Languages & runtimes

The macOS script installs and configures these automatically:

- **Node** — via [nvm](https://github.com/nvm-sh/nvm), defaulting to the latest **LTS**
  (`nvm install --lts`). Install a Current release on demand with `nvm install node`.
  Update Node later with `nvm-update-lts` (`scripts/nvm-update-lts`, installed to `~/.local/bin` by the
  setup script): installs the newest LTS, carries global npm packages over and points `default` at
  `lts/*`. Supports `--dry-run`; see `--help`. It also restores corepack (the `pnpm`/`yarn` shims),
  which Node 25+ no longer bundles. After an update: re-run `bash scripts/install-qmd.sh --no-embed`
  under the new Node to repoint the qmd launcher, keep one Node 24 install for M365 MCP (engine
  `^24`; `nvm install lts/krypton`), then `nvm uninstall` the old versions.
- **Python** — managed by [uv](https://docs.astral.sh/uv/) (installed as a Homebrew formula).
  `uv python install` provides the latest stable CPython. Pin per project with a `.python-version`
  file or `requires-python`; `uv run` / `uv sync` auto-download the matching version. uv replaces
  pyenv, pip, venv and pipx (use `uv tool install` for global tools).
- **.NET Aspire CLI** — installed via `aspire.dev/install.sh` into `~/.aspire/bin` (already on
  `PATH`). It needs the .NET SDK, so **install .NET first** — the setup script skips Aspire (with a
  warning) if `dotnet` isn't on `PATH`; just re-run setup after installing .NET.

### .NET / C #

Install the .NET SDK with the **official installer** (not Homebrew), so it lands at the standard
`/usr/local/share/dotnet` location:

1. Download the latest **LTS** SDK installer (`.pkg`, Arm64 for Apple Silicon) from
   <https://dotnet.microsoft.com/download/dotnet>.
2. Run the `.pkg` and follow the prompts.
3. Verify with `dotnet --version` and `dotnet --list-sdks`.

The `.zshrc` sets `DOTNET_ROOT=/usr/local/share/dotnet` (the official installer's path) and adds
`~/.dotnet/tools` to `PATH` for global tools. .NET releases on even-numbered majors (8, 10, …) are
LTS; odd-numbered (9, 11, …) are STS — prefer LTS unless you need the newer one.

Do this **before** running the setup script so the Aspire CLI step can find `dotnet` (otherwise the
script skips Aspire and you re-run setup afterwards).

## Rider (manual)

Rider settings aren't portable, so set these by hand after install:
enable the new UI, set the **editor font to `Monaspace Neon`** (ligatures on), set the
**terminal font to `MonaspiceNe Nerd Font`**, theme Rider Night, and install the Azure Toolkit +
Rainbow Brackets plugins.
