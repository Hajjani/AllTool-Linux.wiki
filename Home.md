# AllTool-Linux Wiki

Detailed reference for the AllTool-Linux modular CLI toolkit.

---

## 1. Project overview

AllTool-Linux is a modular Python CLI toolkit that bundles 20+ everyday Linux utilities behind a single `alltool` command. It is transitioning from a monolithic `AllTools.py` (legacy, being phased out) to a modular package under `Tools/`.

**Core design principles**
- **One entry point:** every command flows through `Tools.main()`. On a user system, invoke alltool as `alltool [command] [flags if supported]` (e.g. `alltool version`, `alltool create <filename>`, `alltool power pwst`). Internally this may be reached via `./alltool`, `python3 -m Tools`, `python3 AllTools.py`, or the installed `alltool` console script — all delegate to the same `Tools.main()` — but the recommended user-facing form is `alltool [command] [flags if supported]`.
- **One version source:** the canonical version lives in `.confs.json` (`"version"` key). User config `~/.config/alltool/.confs.json` overrides the repo `.confs.json`, which overrides the fallback. Core tools, extensions, packaging, and C components all read from here — bump a release by editing `.confs.json` only.
- **Developer API re-exported:** all developer-facing helpers are importable directly from `from Tools import ...` — no retyping of submodule paths.

## 2. Installation

### From the repo (source)

```sh
# Clone
git clone https://github.com/Hajjani/AllTool-Linux.git
cd AllTool-Linux

# Run directly from source
alltool [command] [flags if supported]
```

### Via installer (Debian, Arch, Fedora, openSUSE)

```sh
curl -fsSL https://raw.githubusercontent.com/Hajjani/AllTool-Linux/refs/heads/Stable/installer.sh | bash
```

The installer is interactive: it lets you pick optional packages by number (`> 1,2,5`, ranges like `1-3`, `all`, or `none`), then installs entry points and config under `~/.config/alltool/`.

### After install

Run `alltool refresh` to add `~/.config/alltool/bin` to your PATH, then `source ~/.bashrc` (or `~/.zshrc`) / restart your terminal.

## 3. Command reference

### Filesystem

| Command | Alias | Usage | Description |
|---|---|---|---|
| `create` | — | `alltool create <filename>` | Create a file, auto-creating parent folders |
| `format` | `fmt` | `alltool format <disk> <type>` | Format a disk (ntfs, ext4, vfat) — destructive, requires confirmation |
| `sf` | `ls` | `alltool sf` | List files in current directory |
| `refresh` | — | `alltool refresh` | Refresh setup, fix permissions, add `~/bin` to PATH |

### Media

| Command | Alias | Usage | Description |
|---|---|---|---|
| `sound` | — | `alltool sound <file\|playlist.txt\|st\|pl\|rp [on\|off]\|N%>` | Play audio via mpv background daemon; `st` stop, `pl` play/resume, `rp` repeat, `N%` volume |
| `video` | — | `alltool video <path>` | Play video via ffplay |

### Networking

| Command | Alias | Usage | Description |
|---|---|---|---|
| `netspeed` | — | `alltool netspeed` | Measure network speed (speedtest-cli) |
| `sr` | `search` | `alltool sr <topic>` | Web search via DuckDuckGo HTML |
| `wea` | `weather` | `alltool wea <city>` | Weather via wttr.in |

### System

| Command | Alias | Usage | Description |
|---|---|---|---|
| `sif` | `sysinfo` | `alltool sif` | Detailed system info (inxi) |
| `up` | `update-check` | `alltool up` | Check for system updates (apt/pacman/dnf/zypper) |
| `cl` | `clear` | `alltool cl` | Clear terminal |
| `requirement` | `req` | `alltool requirement` | Check installed dependencies with distro-specific install hints |

### Power

| Subcommand | Description |
|---|---|
| `pws` | Power-saver profile |
| `pwn` | Balanced/normal profile |
| `pwp` | Performance profile |
| `pwst` | Show current power mode |
| `pwo` | Shut down |
| `pwr` | Reboot |
| `pwl` | Log out (kill session) |
| `pwsu` | Suspend |
| `pwh` | Hibernate |
| `pwlo` | Lock screen |

Destructive actions (`pwo`, `pwr`, `pwl`, `pwsu`, `pwh`) require explicit confirmation. Backends: `powerprofilesctl`, `tlp`, `auto-cpufreq`, `cpupower`, `sysfs` (configurable in `.confs.json`).

### Scripts

| Command | Alias | Usage | Description |
|---|---|---|---|
| `run` | `exec` | `alltool run <script> [-t] [-- args...]` | Auto-detect and run py/sh/js/rb/pl/php/java/c/c++; `-t` compiles temporarily in `/tmp`; C/C++ compiled with caching |

### Security

| Command | Alias | Usage | Description |
|---|---|---|---|
| `psg` | `passgen` | `alltool psg <length> [nose] [nos] [not] [nol]` | Generate a secure password |
| `hs` | `hash` | `alltool hs <file> <type>` | File hash (md5, sha1, sha256, sha512, blake2b, blake2s) |

### Productivity

| Command | Alias | Description |
|---|---|---|
| `pr` | `pomodoro` | Manage Pomodoro sessions |

### Lifecycle

| Command | Alias | Description |
|---|---|---|
| `upa` | `update` | Update AllTool to the latest stable version |
| `un` | `uninstall` | Uninstall AllTool and associated files |
| `version` | `-v`, `--version` | Show version (from `.confs.json`) |

### Help

| Command | Usage | Description |
|---|---|---|
| `help` | `alltool help [lang]` | Show help in en, fr, ar, de |

## 4. Extensions

### How extensions work

AllTool auto-discovers `.py` extension modules from:
1. `AllTool-Linux/extentions/` (repo-shipped, ships with the release)
2. `~/.config/alltool/extentions/` (per-user installed)
3. `~/extentions/` (legacy user directory)

Any `.py` file there that exposes callable functions is loaded as an isolated module, validated, and its top-level functions are registered as `alltool` commands.

### Extension contract (`ALLTOOL_VER`)

Every extension file that offers functions **must** declare a module-level `ALLTOOL_VER`:

```python
ALLTOOL_VER = "3.2.0"

def my_feature(args):
    print("hello from extension")
    return 0
```

`ALLTOOL_VER` may be:
- an exact version: `"3.2.0"`
- a PEP 440 specifier: `">=3.2.0"`, `"~=3.2"`, `"!=4.0.0"`

It is checked against the running version from `.confs.json`. Extensions that:
- declare no `ALLTOOL_VER` → skipped (warning)
- declare a non-`str` `ALLTOOL_VER` → skipped (warning)
- declare a version that doesn't match the running version → skipped (warning)
- expose no functions → exempt (data-only module)

Extensions never silently register commands; failures produce clear warnings.

### Example extension

`AllTool-Linux/extentions/backup.py`:

```python
ALLTOOL_VER = ">=3.2.0"

def backup(args):
    """Create a timestamped backup of a file."""
    import shutil, datetime
    if not args:
        print("Usage: alltool backup <file>")
        return 1
    src = args[0]
    stamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
    dst = f"{src}.{stamp}.bak"
    shutil.copy2(src, dst)
    print(f"✅ Backed up: {dst}")
    return 0
```

After placing this file, `alltool backup <file>` is available.

## 5. Developer API

All developer-facing helpers live in `Tools/APIcalls.py` and are re-exported from the `Tools` package, so you import them directly:

```python
from Tools import (
    RootEx, get_version, get_config, config_value,
    register_command, list_commands, get_command,
    run_cmd, get_output, has_command, confirm, prompt_secret,
    is_root, require_root, is_root,
    home_dir, config_dir, bin_dir, cache_dir, logs_dir, username,
    expand_path, ensure_dir, read_file, write_file, secure_temp,
    version_matches, extension_valid, extension_required_ver,
    sudo_available, status, success, error, warning,
)
```

### 5.1 Version & config (single source of truth)

| Function | Returns |
|---|---|
| `get_version()` | `str` — version from `.confs.json` (user > repo > fallback) |
| `get_config()` | `dict` — full parsed `.confs.json` |
| `config_value(key, default=None)` | value at a dotted key (e.g. `config_value("bin_dir")`) |

### 5.2 Command registry

| Function | Description |
|---|---|
| `register_command(name, handler, aliases=None, help_text="")` | Register a command handler |
| `unregister_command(name)` | Remove a command; returns `True` if it existed |
| `list_commands()` | `list[str]` — all registered command names |
| `get_command(name)` | Look up a handler by name (alias-aware) |

### 5.3 Process / shell

| Function | Description |
|---|---|
| `run_cmd(cmd, capture=True, check=True, timeout=60)` | Run an external command; returns `CompletedProcess` |
| `get_output(cmd)` | `str` — stripped stdout, or `""` on failure |
| `has_command(cmd)` | `bool` — is an executable on PATH? |
| `confirm(message, default=False)` | `bool` — ask user yes/no |
| `prompt_secret(message)` | `str` — read a secret without echoing |
| `is_root()` | `bool` — is euid 0? |

### 5.4 Privileged execution — `RootEx`

`RootEx(action, description)` runs a zero-argument callable (typically an extension function) with **root privileges**, prompting the user **every time**. Privileges are never cached.

```python
from Tools import RootEx

def wipe_logs():
    import os
    os.remove("/var/log/alltool.log")
    return 0

# User is asked: "Grant root privilege to run 'wipe system logs'?"
# If accepted and not already root, re-launches under sudo with a sanitized env.
RootEx(wipe_logs, "wipe system logs")
```

**Security properties**
- Confirmation required on **every** call (default `No`).
- When not already root, the action is re-launched in a throwaway interpreter under `sudo` with a **sanitized environment** (only `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TERM`, `LANG`, `LC_*` kept — `LD_PRELOAD`/`PYTHONPATH`/etc. stripped).
- The action reference is passed via a mode-`0600` temp file (never on the command line where `ps` could expose it), and the file is removed after use.
- A recursive-escalation guard (`ALLTOOL_PRIV_ENTRY`) prevents privilege loops.
- `action` must be a top-level function so the sudo child can re-import it by module + name.

### 5.5 Paths (from `.confs.json`)

| Function | Returns |
|---|---|
| `home_dir()` | `Path` — acting home dir |
| `config_dir()` | `Path` — `~/.config/alltool` |
| `bin_dir()` | `Path` — entry-point directory |
| `cache_dir()` | `Path` — cache directory |
| `logs_dir()` | `Path` — logs directory |
| `username()` | `str` — configured identity / OS user |
| `expand_path(path)` | `str` — expand `~` and `$VARS` |

### 5.6 File / directory helpers

| Function | Description |
|---|---|
| `ensure_dir(path, mode=0o700)` | Create a directory (parents included) with safe perms |
| `read_file(path, binary=False)` | Read file contents (text default); `None` if missing |
| `write_file(path, content, binary=False, mode=0o600)` | Write file with mode `0600` by default (sensitive-safe) |
| `secure_temp(content="", prefix="alltool_", suffix=".tmp")` | Create mode-`0600` temp file; caller removes it |

### 5.7 Version / extension helpers

| Function | Description |
|---|---|
| `version_matches(required, current=None)` | `bool` — exact or PEP 440 specifier vs running version |
| `extension_required_ver(module)` | `str\|None` — the module's `ALLTOOL_VER` |
| `extension_valid(module)` | `bool` — modules with functions must declare a str `ALLTOOL_VER` |

### 5.8 Sudo / privilege helpers

| Function | Description |
|---|---|
| `sudo_available()` | `bool` — is `sudo` on PATH? |
| `require_root()` | `bool` — `True` if root, else prompt to escalate (no action run) |

### 5.9 Standardized output

| Function | Description |
|---|---|
| `status(msg, icon="ℹ️")` | Print `icon msg` |
| `success(msg)` | Print with `✅` |
| `error(msg)` | Print with `❌` |
| `warning(msg)` | Print with `⚠️` |

## 6. Configuration — `.confs.json`

The canonical config lives at:
- User: `~/.config/alltool/.confs.json` (takes precedence)
- Repo: `.confs.json` (ships the release version)

Key fields:

```json
{
  "version": "3.2.0",
  "username": "",
  "home_dir": "~/.config/alltool",
  "bin_dir": "~/.config/alltool/bin",
  "cache_dir": "~/.config/alltool/cache",
  "logs_dir": "~/.config/alltool/logs",
  "shm_path": "/dev/shm/alltool_chain",
  "sudo": { "cached": true, "username": "...", "encrypted_password": "...", "salt": "..." },
  "compiler": { "default_cc": "gcc", "default_cxx": "g++", "flags": "-O2 -pipe", "temp_dir": "/tmp/alltool_compile" },
  "installed_files": [ ... ],
  "tools": { "create": {}, "format": {}, ... }
}
```

Bump releases by editing the `"version"` key only — everything else reads from it.

## 7. Security notes

- **Sudo credentials** (scheme `v2`) are stored in `.confs.json`: the password is ChaCha20-encrypted under a key derived with PBKDF2-HMAC-SHA256 from a per-record random key bound to your username, with an HMAC-SHA256 tag. Renaming your OS user invalidates the old record automatically (self-heal: the tool detects the owner mismatch, clears the stale cache, and re-caches on the next sudo run). Legacy `v1` XOR records are upgraded in place on first use.
- **`RootEx`** never caches privileges; every call re-prompts and uses a sanitized sudo environment.
- Destructive commands (`format`, `power pwo/pwr/pwl/pwsu/pwh`) require interactive confirmation.

## 8. Entry points

All entry points delegate to the same `Tools.main()`. On a user system, invoke alltool as:

```
alltool [command] [flags if supported]
```

| Entry point | How to invoke |
|---|---|
| Recommended (user system) | `alltool [command] [flags if supported]` |
| Legacy wrapper | `python3 AllTools.py <command> [args]` |
| Module | `python3 -m Tools <command> [args]` |
| Installed console script | `alltool <command> [args]` (after `pip install -e .` or installer) |

## 9. Directory layout

```
AllTool-Linux/
├── AllTools.py           # Legacy monolithic entrypoint (being phased out)
├── .confs.json           # Single source of truth: version + config
├── .help.json            # Multi-language help texts (en, fr, ar, de)
├── installer.sh          # Interactive distro installer
├── AllTool.py            # (note: legacy path inconsistency — see AGENTS.md)
├── AllToolInstaller.py   # Separate installer script
├── Makefile              # build-c, install-c, install-user, install-python, uninstall, test, dev-test
├── pyproject.toml        # Packaging (dynamic version from .confs.json)
├── README.md             # This project summary
├── extentions/           # Extension modules (auto-discovered)
│   └── *.py              # Each must declare ALLTOOL_VER
├── assets/               # Images (AllTool.png, traffic graphs)
├── Tools/                # Modular package
│   ├── __init__.py       # Command registry, dispatcher, API re-exports
│   ├── base.py           # ToolBase, CommandRegistry, command() decorator
│   ├── version.py        # get_version/get_config (single source of truth)
│   ├── APIcalls.py       # Developer API (re-exported from Tools)
│   ├── extentionsManager.py  # Extension discovery, validation, registration
│   ├── file_ops.py       # create, format
│   ├── system.py         # refresh, sf, sif, up, cl, requirement
│   ├── media.py          # sound, video
│   ├── network.py        # netspeed, sr, wea
│   ├── power.py          # power profiles + system control
│   ├── script_runner.py  # run (auto-detect + C/C++ compile cache)
│   ├── security.py       # psg, hs
│   ├── pomodoro.py       # pr
│   ├── updater.py        # upa
│   ├── uninstaller.py    # un
│   ├── help.py           # help (multi-language)
│   ├── identity.py       # user identity ensure/heal
│   ├── bindings.py       # C bindings + pure-Python fallbacks
│   └── c_src/            # C components (shm, compiler, sudo, runner)
└── LICENSE
```

## 10. Contributing

- Add extensions in `extentions/` — declare `ALLTOOL_VER`, they auto-register.
- Use the `Tools` API (`from Tools import ...`) rather than reaching into internals.
- New core commands: add a module under `Tools/`, register with `@command("name")`, and import it in `Tools/__init__.py`.
