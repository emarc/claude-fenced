# claude-fenced — context for agents

## What this is

`fenced` is a bash wrapper that runs coding agents (claude, codex, agy, ...)
in yolo mode inside a [fence](https://github.com/fencesandbox/fence) sandbox
(bubblewrap + Landlock + seccomp on Linux). The goal: never block on permission
prompts, because the agent can only reach the project it was started in.
User-facing docs are in `README.md`.

Sibling project `../claude-contained` does the same with Apple Containers or
Docker on a work Mac. This project targets a dedicated Linux box (Omarchy, Arch)
used for agentic coding, reached over Tailscale. Almost all of claude-contained's
complexity (images, per-folder Codex homes, flock supervisors) exists because
file locks don't work across virtiofs. fence bind-mounts the real host fs, so
that doesn't apply here. Don't port it over.

## Layout

- `fenced`: the whole implementation
- `fence-shell.rc`: rc file for the interactive `--fence-shell`. `~/.bashrc`
  is unreadable in the fence, and fence strips `PS1` from the environment.
- `bin/{claude,codex,agy}`: symlinks to `../fenced`; tool = `basename $0`.
  Installed by putting `bin/` first on PATH (ahead of `~/.local/bin`).

## Requirements (from the user)

- Only the cwd plus explicitly granted ro/rw folders; projectB must be
  invisible while working on projectA. Secrets are the main read concern.
- Full network in and out. Inbound matters: dev servers are opened from a
  laptop via Tailscale.
- Tool config and history shared with normal, unfenced use.
- Drop-in `claude`/`codex` names; Orca (github.com/stablyai/orca) must still
  recognise the agent.
- Remote control: done via `remoteControlAtStartup: true` in
  `~/.claude/settings.json`, not by the wrapper.

## How it works (fenced, top to bottom)

1. **Resolve the real binary.** The config file is sourced first. Then walk
   PATH, skipping ourselves. Omarchy's `~/.local/bin/<tool>` is a mise wrapper
   (`mise use -g`, then `mise x`); a mise install dir or shim directly on PATH
   counts too. For those the wrapper runs, unfenced,
   `mise upgrade --global --no-prune <tool>` (`FENCED_UPDATE=0` skips it), then
   takes `mise which <tool>` with the `latest` symlink resolved to the version
   dir. The real binary keeps basename `<tool>`, which Orca needs.
   `mise use -g` alone never upgrades: with `"latest"` in the config it
   resolves to the installed version (seen 2026-12-30: codex stuck on 0.166.0
   with 0.180.0 out). Old versions are kept so running sessions aren't touched.
   A `--dry-run` comes first; only when it reports a new version is
   "upgrading <tool> A -> B ..." printed and the upgrade run, since the
   download is a silent wait of several seconds otherwise.
   Seen working 2026-12-31: a launch took claude 2.1.351 -> 2.1.358 and kept
   2.1.351 on disk. The announcement and the failure note were only tested
   with a stand-in `mise`.
2. **Tool profile.** Sets the yolo flag, the state dir (rw), and "protect"
   paths (rw state made read-only again: hooks, settings, plugins, statusline,
   codex `config.toml`). Those would otherwise let a fenced agent get code run
   by a later, possibly unfenced, session.
3. **Inside a fence already** (`FENCE_SANDBOX` set, e.g. the agent runs
   `claude -p`): exec the real tool directly. Nested bwrap is not attempted.
   Same branch for `FENCED_OFF=1`, where leading `--fence-*` options are
   dropped, except `--fence-shell`/`--fence-dry-run`, which die: dropped,
   `--fence-shell -c SCRIPT` started an unfenced agent with SCRIPT as its prompt.
4. **Parse `--fence-*` options.** Only leading ones, so prompts aren't mangled.
   `--fence-help` adds the settings in effect and their source (config file,
   environment, option, default); `pre` holds the pre-config environment for that.
   Tool `--add-dir`/`--cd` values also get rw access. `--fence-gpu` puts the
   `/dev/dri/renderD*` nodes in fence's `devices.allow`. `--fence-dev` switches
   to `devices.mode: "host"` and puts every device node the user can open at
   launch in `denyRead`, except `ttyACM*`/`ttyUSB*` and the core nodes.
5. **Build the fence JSON** with jq and pass it via `--settings /dev/fd/3`.
   Settings are always explicit, because otherwise fence auto-loads a
   `fence.json` from the cwd or its parents, and a repo could ship one.
6. **Per-project env**: source `~/.config/claude-fenced/projects<dir>.env`
   for the work dir and its ancestors (plus the worktree main repo's chain),
   outside the fence. `GH_TOKEN` also sets up git via `GIT_CONFIG_COUNT/KEY/VALUE`
   (a credential helper that echoes the token, and ssh→https `insteadOf`).
   Verified: `git credential fill` returns the token inside, and the env dir
   is invisible inside.
   `fenced gh-token` sets it. GitHub has no PAT-creation API (as of
   2026-09), so it shows a prefilled `settings/personal-access-tokens/new?...`
   URL (via OSC 52 clipboard, an OSC 8 link, and plain text; used over ssh/herdr) (name ≤40 chars and unique, `target_name`, `expires_in`, permission
   params; `expires_in` max is 365 in practice, though the docs say 366).
   Repository selection can't be prefilled. The pasted token is checked with
   `gh api repos/O/R` (`.permissions.push`) before it's saved. Enter alone
   opens the env file in a terminal editor, with `omarchy-launch-editor`
   replaced by nano, since it starts GUI editors detached.
   Not `fenced gh`: `fenced <tool>` runs a tool.
7. **PATH for inside**: our `bin/`, then `mise bin-paths`, the rest, and
   `~/.local/bin` last. Its mise wrappers fail in the fence (`mise use -g` writes
   `~/.cache/mise/lockfiles`, config and installs, all ro on purpose). Missing
   `FENCED_MISE_TOOLS` (default gh, playwright) get `mise use -g` outside first.
   The mise shims do work inside, but print permission warnings each time.
8. **`exec -a <tool> fence ...`**, so argv[0] is the tool name for Orca's fast path.

## Verified facts (fence 0.1.67, kernel 7.2, 2026-09-25)

Re-verify these if fence is upgraded.

- `defaultDenyRead: true` really hides `$HOME`: unlisted paths don't exist
  inside. System dirs, `~/.local/bin` and `~/.npm/_logs` are added by fence itself.
- `allowedDomains: ["*"]` means **no network namespace**. Outbound is direct,
  including node (which ignores the proxy). Listening sockets bind on the host:
  a server on `0.0.0.0` inside was reachable on the Tailscale IP with no `-p`.
  Consequence: host localhost services are reachable too.
- **Escape found and fixed:** fence ro-binds all of `/run`, but ro mounts don't
  stop `connect()` on sockets. `systemd-run --user` over the session D-Bus ran a
  command outside the sandbox. `denyRead: ["/run/user/$UID"]` blocks it, and the
  wrapper also unsets `DBUS_SESSION_BUS_ADDRESS`. The abstract X11 socket was
  refused.
- **Docker socket, a second escape (2026-12-07):** the user has been in the
  `docker` group since 2026-09-25, and the group carries into the fence (shown
  as `nobody`). `DOCKER_HOST=unix:///run/docker.sock docker ps` worked inside,
  and that API is root on the host. It went unnoticed because the CLI's default
  `/var/run/docker.sock` doesn't exist inside. The wrapper now adds
  `/run/docker.sock` to `denyRead` (fence binds `/dev/null` over it), but only
  if it exists at launch. Ports published on localhost stay reachable.
  Still connectable and **not assessed**: `/run/dbus/system_bus_socket`,
  `/run/tailscale/tailscaled.sock`, systemd's varlink sockets, cups, avahi.
- **GPU (2026-12-07):** fence's `/dev` holds only null, zero, full, random,
  urandom and tty, so there is no `/dev/dri`. `devices: {allow: [<node>]}`
  binds exactly the listed nodes. With the render nodes allowed, `hevc_vaapi`
  main10 on the Intel HD 630 (`renderD129`; `renderD128` is the Radeon) ran
  inside at host speed, about 2× `libx265 superfast`. `hevc_qsv` fails on this
  box even unfenced.
- **`--fence-dev` (2026-12-10):** `devices.allow` takes no globs and binds each
  node once, so a serial port that re-enumerates (ESP32 on reset) goes stale.
  `devices.mode: "host"` is `--dev-bind /dev /dev`: live, but with the host's
  `/dev/pts` (other terminals' ptys, owned by the user), `/dev/shm`, and on
  this box writable kvm, snd, video, i2c, dri cards, fuse, net/tun, tty1.
  `denyRead` does apply on top of it: a node gets `/dev/null` bound over it, a
  dir an empty tmpfs that is writable (so `/dev/shm` turns private; Python
  `shared_memory` works). Inside, masked nodes look like openable char devices;
  check with `stat -c %Hr:%Lr` (1:3 = masked). After masking, only the core
  nodes were openable. With `/dev/pts` masked, pty creation fails (`script`: "No
  such device") and `ttyname` fails, but `/dev/tty` works, the claude TUI starts
  and `-p` works.
  **Not yet tested with a real board**: that a re-enumerated ttyACM shows up
  inside, and flashing. The user was not in `uucp` at the time.
- A symlink in `allowRead` is **not** reproduced inside: the path is simply
  absent. That, plus claude creating `~/.claude.json.lock` and
  `~/.claude.json.tmp.*` next to the file (with an unlocked in-place write as
  fallback when `$HOME` isn't writable), led to the `~/.claude/.claude.json`
  relocation plus `CLAUDE_CONFIG_DIR`. Checked: unfenced claude resolves the
  symlink and writes temp files next to the target, keeping the symlink.
  Fenced claude logs "written atomically".
- claude's `-p` works, auth works, and remote control only needs HTTPS.
  Both yolo flags are accepted before subcommands (`claude mcp list`, `codex login`).
- Orca detection (source-read plus PTY simulation, not tested in a real Orca pane):
  Orca needs `allowPty: true`. Without it bwrap uses `--new-session` and the tool
  loses the foreground `+` in `ps`, so Orca ignores it.
- Git worktrees: committing from inside works once the main repo's
  `--git-common-dir` is granted rw.
- **Chromium-based browsers** (system chromium 152, google-chrome 154,
  Playwright's bundled chromium and headless shell) abort at launch with
  `chrome_crashpad_handler: --database is required` and SIGTRAP: the crash
  database is always under `$CHROME_CONFIG_HOME` (default
  `~/.config/<browser>`), even with `--headless` and `--user-data-dir`, and
  `~/.config` is read-only. The wrapper sets `CHROME_CONFIG_HOME=/tmp/chrome-config`.
  An *empty* value means the cwd (a stray `chromium/Crash Reports` in the project).
  Their own sandbox cannot start: new user namespaces are denied (`unshare -U`)
  and the SUID helper fails under NoNewPrivs. So `--no-sandbox` is required;
  Playwright passes it by default (`chromiumSandbox: false`).
- fence doesn't expose `/var/cache`, so fontconfig had no cache and rescanned
  all ~800 fonts on each launch ("No writable cache directories"). The wrapper
  grants `/var/cache/fontconfig` and `~/.cache/fontconfig` read-only. Prebuilt
  caches are enough, and rw would let a fenced agent poison files that
  unfenced apps parse.
- **Codex folder trust (codex 0.166.0, 2026-12-22):** in a folder with its own
  `.codex/` config that isn't listed under `[projects]` in `config.toml`, codex
  shows "Trust this folder?" even in yolo mode, and saving fails because
  `config.toml` is read-only inside. The wrapper passes
  `-c 'projects={"<dir>"={trust_level="trusted"}}'` for the work dir, rw dirs,
  git toplevel and worktree main repo; that suppresses the screen. The form
  `-c 'projects."<dir>".trust_level=...'` does not work. Tested with the real
  binary and a throwaway `CODEX_HOME`, not through fence.
  **Not assessed:** on that trust screen codex installs a copy of itself to
  `$CODEX_HOME/packages/app-server-daemon/` and starts it as a daemon
  (`app-server --managed-daemon`, socket in `$CODEX_HOME`) that outlives the
  TUI. That is a writable binary in shared state, and a daemon that sessions
  from other fences (or unfenced ones) might attach to. `codex agents` and
  `codex remote-control` use the same daemon.
- **Codex hook trust (same date):** new or changed hooks give a "Hooks need
  review" screen; trust is saved in `config.toml`, so it fails inside. The
  wrapper passes `--dangerously-bypass-hook-trust` (accepted before
  subcommands; verified that a `hooks.json` hook then runs, and doesn't when
  the screen is skipped). In return `hooks.json` is in `protect`, created as
  `{}` if missing. Unfenced codex still asks for review; the flag is left out
  with `FENCED_OFF=1`. **Not checked:** hooks
  brought in by codex plugins, and where those are stored.
- Claude's `uds-messaging` falls back to a private `/tmp/cc-socks-0`
  (cross-session messaging is isolated; intentional).

## Deliberate choices / open items

- Package caches are rw, a cross-project poisoning risk accepted for
  usability. Dirs whose binaries run unfenced (`~/.cargo/bin`, mise installs,
  `~/.cache/mise` downloads) stay ro or hidden.
- `XDG_CACHE_HOME=~/.cache/fenced` (rw, fenced-only), with symlinks to the
  shared `~/.cache/{pip,uv,...}` dirs, refreshed each run. The real `~/.cache`
  stays hidden: AUR build dirs, nvim luac, pre-commit envs and shell completions
  there run unfenced, and browser caches/HF tokens are secrets.
- herdr's socket is opt-in (`--fence-herdr`), because its API can spawn panes.
  Exposing the socket via `allowWrite` is untested.
- `~/.claude.json` stays writable and can hold MCP server commands, so
  poisoning it remains possible.
- Codex remote control (`codex remote-control start`, an experimental daemon)
  is not wired up.
- `--fence-dev` is a denylist taken at launch: devices plugged in later are
  visible (subject to Unix permissions), including a USB node that had been
  masked and re-enumerates. Chosen over a udev-mirrored directory of serial
  nodes because that needed root-installed rules. Not meant as a default.
- Docker is blocked outright; there is no opt-in. A container started outside
  can still be tested from inside over its published localhost port.
- No automated tests yet. Test manually with `--fence-dry-run` and
  `--fence-shell -c '...'` (e.g. `ls ~/Projects`, `timeout 5 systemd-run --user true`).
  A session working on this repo usually runs unfenced with `FENCED_OFF=1`
  inherited, so run them as `env -u FENCED_OFF ./fenced claude --fence-shell -c '...'`
  and look for `FENCE_SANDBOX=1` in the output.
