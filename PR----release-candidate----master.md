As of June 2021, PR are merged to release-candidate.

Such that any Radium-Dependent project can be tested against it.

Once every thing is ok, release-candidate is moved to master by a repo admin

```
git fetch
git switch master
git reset --hard origin/master
git merge --ff-only origin/release-candidate
```
Then to trigger CI, we need to add an empty commit without [skip ci] tag
```
git commit --allow-empty -m"trigger ci"
git push
```
Wait for CI to add version update commit [skip ci], and finally, update release-candidate
```
git switch release-candidate
git fetch # just in case ;)
git reset --hard origin/release-candidate
git merge --ff-only origin/master
git push
```

