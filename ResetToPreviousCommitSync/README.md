> [!TIP]
> git rebase 等於 VS Code 的 drop

先找出你要後退到的 commit 的 Hash 識別碼：

```git log --oneline```

做 Rebase 破壞性後退：

```git rebase -i 【你要的 commit 的 Hash 識別碼】```

強制性上推到 GitHub 雲端：

```git push origin <branch-name> --force```
