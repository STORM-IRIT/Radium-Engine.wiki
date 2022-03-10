As of June 2021, PR are merged to release-candidate.

Such that any Radium-Dependent project can be tested against it.

Once every thing is ok, release-candidate is moved to master by a repo admin

# SOLUTION 1
```
git fetch
git switch master
git reset --hard origin/master
git pull --ff-only origin/release-candidate
```
Then to trigger CI, we need to remove [skip ci] from the last commit (increase version)
```
git commit --amend -m "`git log -1 --pretty=%B | sed 's/ \[skip ci\]//g'`"
git push
```

Reset release candidate
```
git switch release-candidate
git reset --hard origin/master
git push -f
```

# OR SOLUTION 2

Then to trigger CI, we need to add an empty commit without [skip ci] tag
```
git commit -m "ci commit"
git push
```

Update release-candidate
```
git switch release-candidate
git merge --ff-only master
git push
```

