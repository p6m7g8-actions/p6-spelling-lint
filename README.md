# p6m7g8-actions/p6-spelling-lint

- [p6m7g8-actions/p6-spelling-lint](#p6m7g8-actionsp6-spelling-lint)
  - [Usage](#usage)
  - [Configuration](#configuration)

## Usage

```yml
      - name: Spellcheck
        uses: p6m7g8-actions/p6-spelling-lint@main
```

## Configuration

The action builds a cspell config from the consuming repo's
`.vscode/settings.json`, the same keys the VS Code cSpell extension reads:

- `cSpell.words`: words specific to this repo.
- `cSpell.ignorePaths`: globs to skip, relative to the repo root.

On top of that it always adds:

- `words.txt` from this action: vocabulary shared across every consuming repo.
- Fleet ignores for generated files: `**/*.snap`, `**/__snapshots__/**`,
  `**/cdk.context.json`, `**/cdk.json`, `**/jsii/**`.

Consumers can add words and ignore paths, but cannot remove fleet ignores.
