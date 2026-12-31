# claude-fenced

Run `claude`, `codex` (or `agy`, ...) in yolo mode, sandboxed with
[fence](https://github.com/fencesandbox/fence) so the agent can only touch the
project you started it in. No container: the agent uses the real host
filesystem, toolchains and network, so there are no image builds, no file-lock
problems and no state syncing (compare `../claude-contained`).

```
cd ~/Projects/projectA
claude                                   # projectA read-write, projectB invisible
claude --fence-ro ../shared-lib          # plus a read-only folder
claude --fence-rw ../projectA-docs -c    # plus a read-write folder, then `claude -c`
codex                                    # same thing for codex
claude --fence-gpu                       # plus the GPU, e.g. for hardware video encoding
claude --fence-dev                       # plus hot-plugged devices, e.g. to flash an ESP32
claude --fence-shell                     # bash in the same sandbox, to look around
claude --fence-dry-run                   # show the generated fence config
```

## Install

Requires `fence`, `bubblewrap`, `socat` and `jq`.

```bash
# fence: official release binary (the AUR `fence` package lags behind)
curl -fsSL https://cli.fencesandbox.com/install.sh | sh    # or: yay -S fence
sudo pacman -S --needed bubblewrap socat jq

# Put the wrapper's bin/ ahead of ~/.local/bin (Omarchy's mise wrappers)
echo 'export PATH="$HOME/Projects/claude-fenced/bin:$PATH"' >> ~/.bashrc
```

`bin/claude`, `bin/codex`, `bin/agy` are symlinks to `fenced`; the tool is
picked from the name it was called as. For another tool, add a symlink (it gets
the generic profile: no yolo flag, `~/.<tool>` read-write) or a profile in `fenced`.

To bypass the fence for one run: `FENCED_OFF=1 claude`. `--fence-shell` and
`--fence-dry-run` refuse to run with it set.

## What the agent can see

| Access | Paths |
|---|---|
| read-write | current directory; the main repo's `.git` when in a git worktree; `--fence-rw` / `--add-dir` dirs; tool state (`~/.claude`, `~/.codex`, `~/.gemini` for agy); package caches (`~/.npm`, `~/.m2/repository`, `~/.gradle/caches`, `~/.cargo/registry`, `~/.vaadin`, ...); `~/.cache/fenced` as `XDG_CACHE_HOME`, shared by fenced sessions only |
| read-only | `--fence-ro` dirs; mise tool installs and config; git config; system dirs (`/usr`, `/etc`, ...) |
| read-only inside writable state | tool config that would run code in *later* sessions: `~/.claude/{settings.json,hooks,plugins,skills,statusline*,...}`, `~/.codex/{config.toml,hooks.json,skills,...}`, `~/.gemini/{config,antigravity-cli/{settings,hooks}.json,...}` |
| invisible | everything else in `$HOME` (`~/.ssh`, `~/.config/gh`, `~/.aws`, other projects, ...), `/run/user/$UID` (D-Bus, keyring, Hyprland, gnupg sockets), the Docker socket |
| devices | only `/dev/null`, `zero`, `random`, `tty` and the like; `--fence-gpu` / `FENCED_GPU=1` adds the GPU render nodes (`/dev/dri/renderD*`); `--fence-dev` / `FENCED_DEV=1` gives the host's live `/dev` with the devices you could open at launch hidden, except serial ports |
| network | unrestricted in and out; servers bind on the host, so a dev server on `0.0.0.0:PORT` is reachable over Tailscale |

The wrapper refuses to run in `$HOME` or `/`, or to grant them.

Extra dirs can also come from `FENCED_RO` / `FENCED_RW` (colon-separated) or
`~/.config/claude-fenced/config`:

```bash
FENCED_RO_DIRS=(~/Projects/shared-lib)
FENCED_RW_DIRS=()
FENCED_MISE_TOOLS=(gh playwright)   # the default
FENCED_GPU=1                        # the GPU in every session
```

## Tools inside the fence

Omarchy's `~/.local/bin/<tool>` scripts are mise wrappers that run
`mise use -g` before starting the tool. That needs write access to mise's
config, installs and caches, which the fence keeps read-only because those
binaries also run unfenced. So inside the fence, PATH has mise's real bin dirs
(`mise bin-paths`, for the work dir) first and `~/.local/bin` last. Tools in
`FENCED_MISE_TOOLS` that aren't installed yet (playwright's wrapper installs on
first use) are installed by the wrapper before the fence starts. A tool that is
neither installed nor listed won't run inside: add it to `FENCED_MISE_TOOLS`, or
run it once outside.

### Updates

With `"latest"` in mise's config, `mise use -g` installs a missing tool but
never moves an installed one forward, so Omarchy's wrappers don't update
anything. `fenced` therefore runs `mise upgrade --global --no-prune <tool>` for
the agent itself before each launch, outside the fence, and says so when the
version changed. Sessions already running keep their version: the old install
stays on disk, and each session is started from its versioned path.
`FENCED_UPDATE=0` (environment or config file) turns this off.

Don't use the tools' own updaters (`codex`'s "Update available" hint,
`claude update`, `npm i -g`): they fail inside the fence, and outside they
install a second copy next to mise's. Other mise tools (`gh`, `playwright`, ...)
are not upgraded by `fenced`; run `mise upgrade` for those.

`claude --fence-help` (or `codex`, ...) lists the settings in effect for the
current directory, with where each one is set: the real binary, the arguments
added, granted dirs, herdr/gpu/dev, env files and the config file.
`fenced --help` lists the ones that don't depend on the tool.

## Secrets and per-project tokens

No credentials are visible by default: no `gh` auth, SSH keys or agent,
cloud credentials or keyring. If an agent should push or deploy, give that
project a narrowly scoped token, e.g. a fine-grained GitHub PAT for just that
repo. Anything the agent can push to or deploy with is as good as write access.

### GitHub token

```bash
cd ~/Projects/projectA
fenced gh-token
```

This shows a link to GitHub's "new fine-grained token" page, pre-filled with
name (host, repo, date), owner, expiry (365 days, or `FENCED_TOKEN_DAYS`) and
permissions: contents, pull requests, issues and discussions (write), actions
and statuses (read). The link is meant to work over ssh and inside herdr: it's
copied to your *local* clipboard (OSC 52), shown as a short clickable link
(OSC 8), and printed in full. GitHub has no API for creating tokens, and the
link can't pre-select the repository, so on that page pick *Only select
repositories* → the repo, and generate.

Then paste the token at the prompt. It's saved only after it's verified to
have push access to the repo. Pasting when a token is already set replaces it,
which is also how you renew one. The token is stored for the main repo root, so
worktrees and subdirs share it.

The token deliberately lacks **workflows** write access. With it the agent
could edit `.github/workflows` and run arbitrary CI with the repo's secrets
(publish/deploy credentials, a possibly more powerful `GITHUB_TOKEN`,
unprotected environments). Without it, pushes that touch workflow files are
rejected; push those yourself, or make a token with it:
`FENCED_TOKEN_WORKFLOWS=1 fenced gh-token`. This isn't airtight: an existing
workflow that runs repo code (tests, build scripts) with secrets in its env can
still be abused through ordinary code changes. Only secrets behind protected
branches or environments with required reviewers are out of reach.

### Other variables

Pressing just Enter at the `fenced gh-token` prompt opens the project's env file
(`~/.config/claude-fenced/projects/<project path>.env`) in a terminal editor.
That's `FENCED_EDITOR`, else `$VISUAL`/`$EDITOR`; Omarchy's
`omarchy-launch-editor` is replaced by `nano`, because it starts GUI editors
like VS Code detached on the desktop. You can also edit the file directly, and
create one for a non-GitHub dir by hand (`mkdir -p` + `chmod 600`).

```bash
GH_TOKEN=github_pat_...                 # plain values
NPM_TOKEN=$(pass show npm/projectA)     # or pulled from a secret manager (sourced by bash)
```

How it works:
- The files mirror the project path (mode 600) and are sourced by bash
  **outside** the fence. Only the resulting variables go in. The directory is
  invisible inside, so projectA's agent can't read projectB's tokens.
- Files for the work dir and every parent directory are loaded, outermost
  first. A worktree also gets its main repo's file. Subdirs and worktrees
  inherit the project's token, and a `~/Projects.env` could hold shared values.
- With `GH_TOKEN` set, `gh` uses it, and git gets a credential helper for
  `https://github.com` plus a `git@github.com:` → https rewrite, all via
  `GIT_CONFIG_*` env vars. `git push` works with no gitconfig changes.
- It's automatic on every launch, so Orca, `claude -c` and so on get it too.
  The startup summary lists which files and variable names were loaded.
- The agent can of course read its own token (it's in its environment).

## Integrations

- **Remote control**: `remoteControlAtStartup: true` in `~/.claude/settings.json`
  works inside the fence (needs only outbound HTTPS).
- **Orca** recognises the fenced agent: it looks for a foreground process whose
  argv[0] basename is `claude`/`codex`. `allowPty` keeps the real binary in a
  foreground process group, and fence itself runs with argv[0] = the tool name.
- **herdr**: its status hook talks to `~/.config/herdr/herdr.sock`, which is
  hidden by default because herdr's socket API can open panes and run commands
  outside the fence. `--fence-herdr` / `FENCED_HERDR=1` exposes it (untested).

## Caveats

- **`~/.claude.json` is moved** to `~/.claude/.claude.json` on first run, with a
  symlink left at the old path. Claude writes it via a lock and temp file next
  to it, which can't be created in `$HOME` inside the fence. Unfenced claude
  follows the symlink, so both keep using the same file. Inside the fence
  `CLAUDE_CONFIG_DIR=~/.claude` points claude at it directly.
- `/tmp` is private per session, so you can't hand files over through `/tmp`.
- Docker doesn't work inside: its socket is hidden, because the Docker API
  amounts to root on the host. Build and start containers from a normal
  terminal. The ports they publish on localhost are reachable from inside.
- `--fence-gpu` exposes every render node. On a machine with two GPUs, ffmpeg
  picks the first one (`renderD128`) unless told otherwise, so name the node
  if you need the other.
- `--fence-dev` is for flashing and serial monitors: `/dev/ttyACM*` and
  `/dev/ttyUSB*` work and survive the board re-enumerating on reset. Everything
  else your user can open when the session starts is hidden (other terminals'
  ptys, sound, cameras, kvm, ...), and `/dev/shm` is private. Two catches:
  a device plugged in *after* the start is visible if your user may open it,
  and nothing inside can create a new pty (tmux, `script`). Use it for the
  sessions that need it, not as a default. Your user still needs permission
  on the port itself (on Arch: the `uucp` group).
- Codex saves folder trust and hook approvals in `~/.codex/config.toml`, which
  is read-only inside, so the wrapper answers both up front: the granted
  folders count as trusted for that run, and hooks run without the "Hooks need
  review" screen. They run inside the fence. Install or change codex hooks from
  an unfenced session (`FENCED_OFF=1 codex`), where the review still applies.
- Fence always write-protects `.git/hooks`, shell rc files and `.vscode`/`.idea`
  dirs, so e.g. `husky install` fails.
- Chromium, Chrome and Playwright browsers run, but only with `--no-sandbox`
  (Playwright's default): their own sandbox needs user namespaces, which the
  fence denies. Their crash reports go to a private `/tmp/chrome-config`.
- Shell rc files are empty inside the fence, so the environment comes from
  the shell that launched the wrapper.
- Claude's cross-session messaging (`/run/user/$UID/cc-socks`) is unavailable,
  so fenced sessions can't message other sessions.
- Changing settings from inside a fenced claude (`/config`) fails for
  `settings.json`. Edit it from outside.
- `~/.claude.json` must stay writable and can define MCP servers, so a
  malicious agent could still plant a command that a later session runs. That
  later session is also fenced when it's started through this wrapper.
- fence is defense-in-depth against a misbehaving or prompt-injected agent,
  not a hard boundary against targeted kernel exploits.
