# Helix config

My [Helix](https://helix-editor.com) setup. Clone into `~/.config/helix`:

```sh
git clone git@github.com:khoryz666/helix-config.git ~/.config/helix
```

## Contents

- `config.toml` — editor settings: `ayu_dark` theme, relative line numbers,
  a multiple bufferline, cursorline, scrolloff 8, 80/100 column rulers and an
  88 column text width, undercurl, soft wrap at text width, block/bar/underline
  cursors, a custom statusline with modification indicator, version control and
  workspace diagnostics, auto-format, auto-completion, LSP signature help and
  inlay hints, indent guides, gutter diff and diagnostics, auto-pairs, and a
  small set of keymaps.
- `languages.toml` — pins `pylsp`, `nil` and `typescript-language-server` for
  Python, Nix and JS/TS. Formatters stay on Helix defaults.

## Keymaps

- `Ctrl-s` saves the current file.
- `Ctrl-h` and `Ctrl-l` move to the previous and next word.
- `Ctrl-a` selects all.
- `Ctrl-c` yanks the selections joined into the clipboard.
- `Ctrl-v` pastes the clipboard after the cursor.
- `kj` in insert mode returns to normal mode.
- `Ctrl-left` and `Ctrl-right` move by word in insert mode.

## Language servers

Helix 24.7 picks these up by name and `languages.toml` pins them, so the choice
is versioned. Install the binaries:

```sh
pipx install python-lsp-server                                # python  -> pylsp
nix profile install nixpkgs#nil                               # nix     -> nil
npm install -g --prefix ~/.local typescript@5 \
  typescript-language-server                                  # ts/js   -> typescript-language-server
```

`~/.local/bin` and `~/.nix-profile/bin` must be on `PATH`.

Notes:

- TypeScript is pinned to 5.x. `typescript@7` has no `lib/tsserver.js` and the
  language server refuses to start.
- `typescript-language-server` 6.1 wants Node >= 22 but works on 18 in practice;
  pin `@4` if it breaks.
- Python uses `pylsp` (the 24.7 default), so there is no type checking. Switch
  to pyright with a `[[language]]` override if wanted.

## Version

Config keys are validated against Helix 24.7. `[editor.inline-diagnostics]` and
`whitespace.render = "trailing"` are not available on 24.7. The
`render = "none"` string form and the `position` statusline element used here
do work on 24.7.
