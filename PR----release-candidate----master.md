As of June 2021, PR are merged to release-candidate.

Such that any Radium-Dependent project can be tested against it.

Once every thing is ok, release-candidate is moved to master by a repo admin
```
git fetch
git checkout origin/master
git pull --ff-only origin/release-candidate
git push
```