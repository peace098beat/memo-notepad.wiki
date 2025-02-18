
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

# PR

```
rebase可能な場合
git switch bugfix
git rebase origin/main

# 問題があれば中止
git rebase --abort

# 変更の差分を確認
git diff origin/main...add_ci
# もしくは、コミット履歴の関係を視覚的に確認
git log --graph --oneline --all
```