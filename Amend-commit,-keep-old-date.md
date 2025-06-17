```
GIT_COMMITTER_DATE="$(git log -1 --format=%cI)" \
git commit --amend --no-edit --date="$(git log -1 --format=%aI)"
```