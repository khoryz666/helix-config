# Helix config

My [Helix](https://helix-editor.com) setup. Clone into `~/.config/helix`:

```sh
git clone git@github.com:khoryz666/helix-config.git ~/.config/helix
```

## Contents

- `config.toml` — editor settings: `github_dark_tritanopia` theme, relative line
  numbers, bufferline, auto-format, soft wrap at 88 columns, rulers at 80/100,
  bar cursor in insert mode, indent guides, LSP inlay hints.

## Language servers

Helix 24.7 picks these up by name, so no `languages.toml` is needed. Install
the binaries:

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

Config keys are validated against Helix 24.7. `[editor.inline-diagnostics]`,
`whitespace.render = "trailing"` and the `position` statusline element need
Helix 24.8+.
