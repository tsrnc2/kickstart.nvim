# Neovim revival

Status: **REACTIVATING**

This repository is the personal Neovim configuration/developer-environment track.
It is cross-project developer tooling rather than a child of the Home Assistant
stack. The HA Stack may consume this environment for C/C++, shell, YAML, and
configuration work, but does not own it.

## Baseline

- Configuration base: `nvim-lua/kickstart.nvim`
- Upstream baseline: `33f589f6116566c8d520f34a5528331f51134a4f`
  (2026-12-21), joined with a real merge so later upstream merges stay small
- Required Neovim: **v0.13.0** (the current stable release) or newer. Older versions
  show a message and skip the configuration.
- GitHub Actions remain intentionally absent from this fork. Validation is local
  unless CI is deliberately reintroduced later.

## Two preserved work tracks

1. **Personal configuration**
   - Keep this fork current enough to support the current stable Neovim release.
   - Make user-specific changes in small reviewable commits.
   - Track a plugin lockfile after the first validated local plugin sync.
   - Keep project-specific behavior modular instead of baking HA Stack assumptions
     into the base editor configuration.

2. **Neovim source-build/development**
   - Preserve the older Steam Deck source-build work as a related track rather
     than confusing it with the configuration fork.
   - The previous build-state issue involved stale CMake state and a misspelled
     build type. Current Neovim documentation uses `RelWithDebInfo`.
   - Recovery sequence from the Neovim source root:

```sh
make distclean
make CMAKE_BUILD_TYPE=RelWithDebInfo
./build/bin/nvim --version
```

   - If changing build type or install prefix again, clear `build/` first;
     `make distclean` also clears bundled dependency state.

## Trying it next to an existing setup

Nothing here needs to overwrite a working configuration. Neovim keeps the
configuration, plugins and state of each `NVIM_APPNAME` apart:

```sh
nvim --version    # needs v0.13.0 or newer
git clone https://github.com/tsrnc2/kickstart.nvim ~/.config/nvim-next
NVIM_APPNAME=nvim-next nvim
```

The first start installs the plugin revisions in `nvim-pack-lock.json`. The
`tree-sitter` command line tool, a C compiler, `make`, `git` and `ripgrep` need
to be on the `PATH`; `:checkhealth` reports what is missing.

## Going back

The configuration before this revival is commit `1ac1131`. It used lazy.nvim,
which keeps its plugins in a different directory, so switching back does not
disturb either set:

```sh
git -C ~/.config/nvim checkout 1ac1131
```

To undo only a plugin update, restore `nvim-pack-lock.json` with git and run
`:packupdate ++offline ++lockfile`.

## Checks on the target machine

These still need the Arch/Steam Deck machine:

1. Confirm which `nvim` is active, the packaged one or the local source build.
2. Start the configuration with `NVIM_APPNAME` as above and run `:checkhealth`.
3. Let Mason install the Lua language server and StyLua (`:Mason`).
4. Open representative C++, CMake, shell, YAML, Markdown and JSON files.
5. Check LSP, completion, Telescope, Git signs, the system clipboard and the
   terminal.

## Relationship to HA Stack

No Neovim/Nvim-owned files or historical matching commits were found in the
current `tsrnc2/librem5-ha-stack` repository during the revival audit.
Treat HA Stack as a consumer of this editor environment, not as its canonical
parent. If an HA-specific module is added later, keep it optional and isolated.
