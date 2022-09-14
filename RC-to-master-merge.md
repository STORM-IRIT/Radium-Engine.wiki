must be done by hand
```
git fetch origin
git switch master
git reset --hard origin/release-candite
(git log to see everything ok)
git rebase -i HEAD^
edit commit message to remove [skip ci]
git push -f
```
