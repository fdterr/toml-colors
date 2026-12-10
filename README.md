# TOML Colors

TOML syntax highlighting for VS Code with distinct colors, tuned for light themes.
Highlighting only: no validation, formatting or schema support.

| Token | Color |
|---|---|
| `[table]` names | bold crimson |
| keys | blue |
| strings | green |
| escapes (`\n`) | orange |
| numbers | orange |
| dates and times | teal |
| booleans | bold red |
| comments | gray italic |
| brackets, `=`, dots, commas | gray |

## Install

Pick one. Both need VS Code's `code` command on your PATH
(Cmd+Shift+P, then "Shell Command: Install 'code' command in PATH").

### Option A: install as a package (recommended for sharing)

```sh
cd vscode-toml
npx @vscode/vsce package --allow-missing-repository
code --install-extension toml-colors-0.0.1.vsix
```

Restart VS Code. To update, bump `version` in `package.json` and repeat.

### Option B: symlink for development

```sh
ln -s "$(pwd)" ~/.vscode/extensions/local.toml-colors-0.0.1
```

Restart VS Code. Edits to the folder apply after the next restart.

### Try it without installing

```sh
code --extensionDevelopmentPath="$(pwd)" sample.toml
```

Opens a separate window with the extension loaded. Nothing is installed.

## Conflict with Even Better TOML

Both extensions claim `.toml` files. Disable Even Better TOML
(Extensions panel, gear icon, Disable) or the two grammars will fight.
You lose its validation, formatting and schema features.

## Change the colors

Colors are defaults in `package.json` under `configurationDefaults`.
To override without editing the extension, add rules to your `settings.json`:

```json
"editor.tokenColorCustomizations": {
  "textMateRules": [
    { "scope": "entity.name.table.toml", "settings": { "foreground": "#c2185b", "fontStyle": "bold" } }
  ]
}
```

Your settings win over the extension's defaults. To find a token's scope,
run "Developer: Inspect Editor Tokens and Scopes" from the command palette.

Scopes used: `entity.name.table.toml`, `entity.name.table.array.toml`,
`variable.other.key.toml`, `string.quoted`, `constant.character.escape.toml`,
`invalid.illegal.escape.toml`, `constant.numeric`, `constant.other.datetime.toml`,
`constant.language.boolean.toml`, `comment.line.number-sign.toml`, plus
`punctuation.*` and `keyword.operator.assignment.toml` for the gray symbols.
Scope matching is by dot-separated prefix: `string.quoted` matches
`string.quoted.double.toml`, but `string.quoted.toml` does not.

## Files

- `package.json`: registers the language, grammar and default colors
- `syntaxes/toml.tmLanguage.json`: the TextMate grammar
- `language-configuration.json`: comment and bracket behavior
- `sample.toml`: test file covering every TOML feature (secrets are fake)
