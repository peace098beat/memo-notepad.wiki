まずやること

```
git fetch -a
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
