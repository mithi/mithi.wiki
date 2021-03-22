```
$ git remote -v                                                          
origin  git@github.com:mithi/bare-minimum-3d.git (fetch)
origin  git@github.com:mithi/bare-minimum-3d.git (push)

$ git remote add PR-023 https://github.com/fuddl/bare-minimum-3d.git 

$ git remote -v                                                     
PR-023  https://github.com/fuddl/bare-minimum-3d.git (fetch)
PR-023  https://github.com/fuddl/bare-minimum-3d.git (push)
origin  git@github.com:mithi/bare-minimum-3d.git (fetch)
origin  git@github.com:mithi/bare-minimum-3d.git (push)

$ git branch -r 
  origin/chore/github-workflow
  origin/docs/update-readme
  origin/feat/replace-polygons-with-lines
  origin/fix/duplication
  origin/fix/various-bug
  origin/lazy-load/scene-cube
  origin/master
  origin/playground
  origin/refactor/scene-cube-renderer

$ git fetch PR-023        

remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 9 (delta 6), reused 9 (delta 6), pack-reused 0
Unpacking objects: 100% (9/9), done.
From https://github.com/fuddl/bare-minimum-3d
 * [new branch]      master     -> PR-023/master

$  bare-minimum-3d git:(master) git checkout PR-023/master

$ git switch -c feat/PR-023 
Switched to a new branch 'feat/PR-023'

<-------------------->
ADD SOME COMMITS HERE
<-------------------->

$ git push PR-023 feat/PR-023 --force
```
