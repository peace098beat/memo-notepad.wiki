

```
# 開発で使う場合はこれ (uv.lockは最新にアップデートされる)
uv sync

# サービスで使う場合はこれ (uv.lockが使われる
uv sync --frozen

# 依存関係はuv.lockと異なる
uv install -e .

```


