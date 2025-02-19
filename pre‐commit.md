
```

pip install pre-commit

pre-commit install

pre-commit run

pre-commit run --all-files

```



[Ruff + pre-commitでコミット時にコード品質を保ちたい](https://zenn.dev/nowa0402/articles/79aaeb8db5731c)



設定メモ
>pre-commitについて
apafなどではpython製の必要なツールは全てdev packageとしてuvで作る仮想環境に入れて
languageをsystemで指定して仮想環境の中のツールを使うようにしています。
これによって手動でruffなどを直接実行した際とpre-commitした際で同じ挙動になるようにしています。
このcommitだと、ruff/mypyなどはlanguageを指定していないのでidのデフォルトで定義されたpythonを使用しますが、これはpre-commitが独自に管理するものになります。
別途pyproject.tomlでもdev groupにruff/mypyなどを入れていますが、これだとpre-commitとuvの仮想環境のツールでずれが生じます。
統一したほうが良いので
pre-commit内のruff/mypyでlanguage: systemを指定する。git commitやpre-commitを実行する際にはuv runもしくはuvの仮想環境内に入った状態で行う
pre-commitコマンド自体が仮想環境内にしかないと仮定するといずれにしろuv環境を使う必要がありますが。
or
pyprojec.tomlのdevからruff/mypyを除外。これらのツールでチェックする際は pre-commit run mypyなどpre-commitを使用
のどちらかにしたほうが良いかと思います。
ちなみにapafでは
https://github.com/rcmdnk/pyproject-pre-commit
をpre-commitのrepoで指定していますが、この中ではruff(ruff-lint-diff/ruff-lint/ruff-format-diff/ruf-format), mypyが全てlanguage: systemで再定義されてる



つまり
what: 開発に使うツール(ruff/mypy..etc)は、uvで作る仮想環境のものを使うようにする。

how: .pre-commit-config.yamlにて`language: system`と設定する.

why: これによって手動でruffなどを直接実行した際とpre-commitした際で同じ挙動になるようにしています。


```
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.9.5
    hooks:
      - id: ruff
        args: [--fix]
        language: system # 仮想環境内のpythonを使う
      - id: ruff-format
        language: system # 仮想環境内のpythonを使う

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.15.0
    hooks:
      - id: mypy
        language: system # 仮想環境内のpythonを使う
```

各pre-commitの設定のデフォルト値は、
https://github.com/astral-sh/ruff-pre-commit/の、.pre-commit-config.yamlを見れば良い.

mypyがないと言われる場合
```
source .venv/bin/activate
```

