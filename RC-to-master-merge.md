must be done by hand
```
git fetch origin
git switch master
git reset --hard origin/release-candidate
git log # to see everything ok
git rebase -i HEAD^ # to edit commit message
edit commit message to remove [skip ci]
git push -f # this will trigger github action to bump version, doc, etc ...
```
