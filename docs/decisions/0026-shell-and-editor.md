# 0026. zsh, Neovim, Starship and mise in the image; zsh for new users

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

The dotfiles repository now carries one shell and editor setup for every
machine it applies to, this image and Macs alike: zsh with antidote plugins,
the Starship prompt, fzf, LazyVim, and per-user language versions through
mise. The request is that this image provide the tools, so the same dotfiles
work here, while their settings stay in the dotfiles.

Constraints:

- **Every account, from the first login.** Daily users are homed users whose
  dotfiles apply at login ([0024](0024-dotfiles-apply-themselves.md)). A tool
  the dotfiles call has to be there already.
- **Homebrew has one owner** ([0011](0011-homebrew-single-owner.md)), so a
  Brewfile can't give a tool to every account.

## Decision

Under [0004](0004-where-software-goes.md)'s first row (tools every account
always wants go in the image), `build/70-daily-driver.sh` installs:

- From Fedora: `zsh`, `neovim`, `ripgrep`, `fd-find`, `lazygit`,
  `tree-sitter-cli`. `fzf` and `jq` already come from upstream's phase 20.
- From each project's own COPR, the route its install docs give for Fedora,
  enabled only for that install: `starship` (`atim/starship`), `mise`
  (`jdxcode/mise`).

New daily users log in to `/usr/bin/zsh`: `first-users` uses it unless the
machine defaults name another shell, and `ujust homed-user` takes a `shell=`
argument that defaults to it.

Their configuration is not in the image: no `/etc/zshrc` additions, no
`/etc/skel` dotfiles, no system Neovim config. A user's dotfiles own all of it.

## Alternatives

- **Each user's dotfiles install the tools** (Starship's and mise's install
  scripts into `~/.local/bin`): every account downloads and runs them at
  login, offline first logins fail, and the tools update outside the image's
  rollback.
- **Homebrew:** one owner, so only that account gets them.
- **Keep bash as the default:** a new user with zsh dotfiles then needs
  `homectl update` before any of them take effect.
- **Ghostty** (third-party COPR `scottames/ghostty`): left out. The image's
  terminal is upstream's Ptyxis, and Ghostty has no Fedora or upstream-run
  package to take it from.

## Consequences

- Two more third-party repositories at build time. Each project's own install
  docs name its COPR (mise's is run by mise's author), and
  `copr_install_isolated` leaves them disabled, so machines never pull from
  them; updates arrive with the image.
- `mise self-update` doesn't apply to the RPM; mise updates with the image.
  Language versions it installs stay per user, in each home.
- Existing users keep their shell. To switch one:
  `homectl update <user> --shell=/usr/bin/zsh` **[VERIFY]** (as localadmin, or
  as the user with their password).
- A user with no dotfiles gets zsh with Fedora's system defaults.

## Verification

The build asserts that every binary is on `PATH` and that `/usr/bin/zsh` is in
`/etc/shells`, so CI's image build is the check that the package names exist
on this Fedora release. `tests/contract/daily-driver-helpers_test.bats` covers
the zsh default in `first-users`; `provenance_test.bats` now also reads
`copr_install_isolated` lines.

**[VERIFY]** on a real machine: a new homed user lands in zsh, and whether zsh
shows its first-run configuration menu to a user with no dotfiles.

## Revisit when

Fedora packages Starship or mise (drop the COPR), or Ghostty gets a package
from its own project.
