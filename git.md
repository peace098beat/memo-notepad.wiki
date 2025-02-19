```

alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gd='git diff'
alias gdc='git diff --cached'
alias gb='git branch -a'
alias gsw='git switch'
alias gl='git log --oneline'
alias gg="git log --oneline --graph"
alias gla='git log --oneline'
alias gga="git log --oneline --graph -all "

```

まずやること

```
git fetch -ap
git fetch --all
git fetch --prune # 削除されたリモートブランチを除去
git branch -a

```

basic

```
# 変更の差分を確認
git diff origin/main...add_ci
# もしくは、コミット履歴の関係を視覚的に確認
git log --graph --oneline --all
```

ブランチ削除
```
# ブランチ削除
一度別のブランチに移動

// ローカルのブランチを削除する場合
git branch -d develop
// 強制削除
git branch -D develop 
// リモートのブランチを削除する場合
git push origin --delete develop

```

PR

```
git pull --rebase

rebase可能な場合
git switch bugfix
git rebase origin/main

# 問題があれば中止
git rebase --abort

```

mainが、featureよりも先に行っているばあい -> rebaseできない. mergeが良い.
二度修正が入ることになって前後関係がおかしくなる. 
```
---------main
  \______remote/feat (rebase可能)

git switch feat
git rebase origin/main
--------main______local/feat
  \______remote/feat (rebase可能)

git pull --rebase
--------main______local/feat____remote/feat = ____remote/feat

```

git pullのマージ方法

```
❯ git pull origin main
From github.com:accelstars/oxygen-desaturation-event-detector
 * branch            main       -> FETCH_HEAD
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint: 
hint:   git config pull.rebase false  # merge (the default strategy)
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint: 
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
```


Git は以下の３つの方法を示しています。それぞれの方法の特徴は次の通りです。

- マージ（merge）
コマンド：git config pull.rebase false
説明：リモートブランチの変更とローカルブランチの変更をマージコミットによって統合します。標準ではこの方法が使われます。

- リベース（rebase）
コマンド：git config pull.rebase true
説明：ローカルブランチでの変更を、リモートブランチの先頭に再適用する形で履歴を整理します。コミット履歴が一列に並ぶため、わかりやすくなる利点があります。

- ファストフォワードのみ（fast-forward only）
コマンド：git config pull.ff only
説明：リモートブランチに対してローカルブランチの変更が完全に連続している場合のみ更新を行います。分岐があった場合はエラーを返すため、履歴の分岐を許さない方針です。

fast-forwadのみを許す方が良さそう.


逆Mergeの運用

[GitのRebaseによるBranchの運用 | DevelopersIO](https://dev.classmethod.jp/articles/development-flow-with-branch-and-rebase-by-git/)


ファイル削除

ファイルは一度追加すると削除できないと思うこと。rm してもリポジトリに残る.
極力入れない。入れても小さいファイルを。

[Gitの歴史上から特定のファイルを削除したい](https://zenn.dev/flyingbarbarian/articles/aaf59c07b71a34)