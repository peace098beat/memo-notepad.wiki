

```
# 開発で使う場合はこれ (uv.lockは最新にアップデートされる. devもインストールされる)
uv sync

# サービスで使う場合はこれ (uv.lockが使われる. dev不要)
uv sync --frozen --no-dev

# 依存関係はuv.lockと異なる
uv install -e .

```


