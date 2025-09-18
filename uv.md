

```
# 開発で使う場合はこれ (uv.lockは最新にアップデートされる. devもインストールされる)
uv sync

# サービスで使う場合はこれ (uv.lockが使われる. dev不要)
uv sync --frozen --no-dev

# 依存関係はuv.lockと異なる
uv install -e .

```


```
uv 環境のreset
ChatGPT:

uv の環境を「リセット」したい場合、いくつかの方法があります。目的に応じて選んでください。

1. プロジェクト環境のリセット

プロジェクトごとの依存関係や Python バージョンをリセットしたい場合：

# 依存キャッシュをクリア
uv cache clean

# lockファイル削除して再解決
rm uv.lock
uv sync


※ uv.lock が残っていると、そこに固定された Python やパッケージが再利用されます。消すと再解決されます。

2. Python バージョンのリセット

インストール済みの Python を消して入れ直す：

# 利用可能な Python 確認
uv python list

# 特定のバージョンを削除
uv python uninstall 3.13.2

# 最新を入れ直す
uv python install latest


もし「どの Python を使うか勝手に変わる」のを防ぎたいなら、pin を必ず使うと安定します：

uv python pin 3.13.2

3. uv 全体の初期化に近いことをしたい場合

全キャッシュを削除

uv cache clean --all


インストール済み Python を全部消す

uv python uninstall --all


これでほぼ「まっさら」状態に戻ります。
```


