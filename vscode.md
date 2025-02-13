
## usint ruff on vscocde

拡張機能charliermarshのRuffをinstall後、.vscode/settings.jsonに以下を追加する.
.vscode/がない場合は作ればOK

https://github.com/astral-sh/ruff-vscode

pyproject.tomlの内容でreformatされる



```json
  {
    "notebook.formatOnSave.enabled": true, # notebook 保存時にフォーマットする
    "notebook.codeActionsOnSave": {
      "notebook.source.fixAll": "explicit", # 保存時に lint 違反を修正する
      "notebook.source.organizeImports": "explicit" # 保存時にインポートを整理
    },
    "[python]": { # python ファイルの設定
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
          "source.fixAll": "explicit", # 保存時に lint 違反を修正する
          "source.organizeImports": "explicit" # 保存時にインポートを整理
        },
        "editor.defaultFormatter": "charliermarsh.ruff"
      }
  }
```

[【Python】Linter・Formatter決定版 Ruffの詳細設定](https://zenn.dev/mutex_inc/articles/4183b992ccd701)

れい

```toml

[tool.ruff]
line-length = 120

[tool.ruff.format]
docstring-code-format = true

[tool.ruff.lint]
select = ["ALL"]
ignore = [
    "D1",    # undocumented
    "D203",  # one blank line before class
    "D213",  # multi-line summary second line
    "TD001", # invalid todo tag
    "TD002", # missing todo author
    "TD003", # missing todo link
    "PD011", # pandas use of dot values
]
unfixable = [
    "F401", # unused import
    "F841", # unused variable
]

```