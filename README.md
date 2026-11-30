# Helix config

My [Helix](https://helix-editor.com) setup. Clone it into `~/.config/helix`:

```sh
git clone git@github.com:khoryz666/helix-config.git ~/.config/helix
```

## Contents

- `config.toml` holds the editor settings. The theme is `ayu_dark`, line
  numbers are relative, the bufferline is multiple, and soft wrap follows the
  88 column text width. Rulers mark columns 80 and 100. The statusline shows
  the mode, file name, modification indicator, version control, diagnostics,
  selections and cursor position. Auto-format, auto-completion, LSP signature
  help and inlay hints are on, along with indent guides and gutter diffs.
- `languages.toml` pins `pylsp`, `nil` and `typescript-language-server` for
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

Helix 24.7 finds these servers by name. `languages.toml` pins the choice so it
stays versioned. Install the binaries:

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
- `typescript-language-server` 6.1 wants Node >= 22 but works on 18 in practice.
  Pin `@4` if it breaks.
- Python uses `pylsp`, the 24.7 default, so there is no type checking. Switch
  to pyright with a `[[language]]` override if wanted.

## Version

Config keys are validated against Helix 24.7. `[editor.inline-diagnostics]` and
`whitespace.render = "trailing"` are not available on 24.7. The
`render = "none"` string form and the `position` statusline element used here
do work on 24.7.
