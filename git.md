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
基本は逆マージする

```
git fetch -ap
git switch main 
git pull

git switch feature
git pull
git merge main
```




逆Mergeの運用

[GitのRebaseによるBranchの運用 | DevelopersIO](https://dev.classmethod.jp/articles/development-flow-with-branch-and-rebase-by-git/)


(リベースはしない！できない！)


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


ファイル削除

ファイルは一度追加すると削除できないと思うこと。rm してもリポジトリに残る.
極力入れない。入れても小さいファイルを。

[Gitの歴史上から特定のファイルを削除したい](https://zenn.dev/flyingbarbarian/articles/aaf59c07b71a34)