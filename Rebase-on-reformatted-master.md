PR[#575](https://github.com/STORM-IRIT/Radium-Engine/pull/575) apply code style to all files.

To easily update on reformatted master __this has not been deeply tested, use with caution, understand what you do__

first clean you history, it will ease further merges.

then prepare rebase, by creating a master without reformating:

```
git fetch
git checkout origin/master
git checkout -b noformat
# do not pick **format only *** commits in the rebase
git rebase -i cd71758a5
```
rebase your branch on this noformat branch, resolve appropriately conflicts
```
git checkout mybranch
git rebase -i noformat
```

then rebase on master, see below how to manage conflict
```
git rebase -i origin/master
```
in case of conflict take your branch version (ie REMOTE version in the case of a rebase).
then format __after each merge, before rebase --continue__ and add all modified files (`git add -u`).
To this end you can call clang-format on the modified files,  use script that format all `./scripts/format-all.sh`
or use the gh-formatter trick, but it's longer ...
```
git checkout -b gh-formatter
git push --set-upstream yourrepo
```
wait end of github action
```
git pull
git checkout mybranch
git reset --hard gh-formatter
git push
``` 
Double check everything is fine, `git diff origin/master` and `git diff myrepo/mybranch` could help.

