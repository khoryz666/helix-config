# Helix config

My [Helix](https://helix-editor.com) setup. It sets only what differs from the
Helix defaults. Clone it into `~/.config/helix`:

```sh
git clone git@github.com:khoryz666/helix-config.git ~/.config/helix
hx --health
```

`hx --health` shows whether the config loads, which clipboard provider Helix
found and which language servers are missing.

## Contents

- `config.toml` holds the editor settings. The theme is `ayu_dark`, line
  numbers are relative, the bufferline shows when more than one buffer is open,
  and soft wrap follows the 88 column text width. The statusline adds the mode,
  version control, diagnostics, selections and cursor position. Inlay hints,
  indent guides and gutter diffs are on. The file picker shows dotfiles.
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

### Differences from stock Helix

The Helix tutor and docs assume the default keys. Three of them change here.

| Key      | Helix default     | Here                  | Default still on |
| -------- | ----------------- | --------------------- | ---------------- |
| `Ctrl-s` | `save_selection`  | save file             | none             |
| `Ctrl-a` | `increment`       | select all            | `%`              |
| `Ctrl-c` | `toggle_comments` | yank to clipboard     | `Space c`        |

`kj` holds back every `k` typed in insert mode until the next key arrives. A
lone `k` appears only once the next key is pressed.

The clipboard keys need a provider such as `xclip`, `xsel` or `wl-clipboard`.
Without one they do nothing.

## Language servers

`languages.toml` pins the 24.7 defaults so the choice stays versioned. Install
the binaries:

```sh
pipx install python-lsp-server                                # python  -> pylsp
nix profile install nixpkgs#nil                               # nix     -> nil
npm install -g --prefix ~/.local typescript@5 \
  typescript-language-server                                  # ts/js   -> typescript-language-server
```

`~/.local/bin` and `~/.nix-profile/bin` must be on `PATH`. A missing server
fails silently in the editor, so check with `hx --health python`.

Notes:

- TypeScript is pinned to 5.x. `typescript@7` has no `lib/tsserver.js` and the
  language server refuses to start.
- `typescript-language-server` 6.1 wants Node >= 22 but works on 18 in practice.
  Pin `@4` if it breaks.
- Python uses `pylsp`, so there is no type checking. Switch to pyright with a
  `[[language]]` override if wanted.

## Version

Config keys are validated against Helix 24.7. `[editor.inline-diagnostics]` is
not available on 24.7. The `position` statusline element works on 24.7.
