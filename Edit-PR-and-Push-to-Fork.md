
<img width="650" alt="Screen Shot 2022-02-17 at 10 19 59 AM" src="https://user-images.githubusercontent.com/1670421/154392353-39d15fec-14d0-42dd-bd12-0a20887870f2.png">


1. Add remote to forked repository
```
$ git remote add PR-023 https://github.com/fuddl/bare-minimum-3d.git 
```
2. check if remote is added correctly
```
$ git remote -v                                                     
PR-023  https://github.com/fuddl/bare-minimum-3d.git (fetch)
PR-023  https://github.com/fuddl/bare-minimum-3d.git (push)
origin  git@github.com:mithi/bare-minimum-3d.git (fetch)
origin  git@github.com:mithi/bare-minimum-3d.git (push)
```
3. Fetch the branches at the remote we added 

```
$ git fetch PR-023        

remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 9 (delta 6), reused 9 (delta 6), pack-reused 0
Unpacking objects: 100% (9/9), done.
From https://github.com/fuddl/bare-minimum-3d
 * [new branch]      master     -> PR-023/master
```
4. Checkout the branch of the pull request
```
$  bare-minimum-3d git:(master) git checkout PR-023/master
```

5. Create a local branch pointing to that pr branch and check it out
```
$ git switch -c feat/PR-023 
Switched to a new branch 'feat/PR-023'
```

6. Do commits or rebases
```
<-------------------->
ADD SOME COMMITS HERE
<-------------------->
```

7. Push to the remote url by specifying the remote name,  the local branch name and the remote branch to push to
```
$ git push <remote> <local branch name>:<remote branch to push into>
$ git push PR-023 feat/PR-023:master --force

Enumerating objects: 14, done.
Counting objects: 100% (14/14), done.
Delta compression using up to 4 threads
Compressing objects: 100% (11/11), done.
Writing objects: 100% (11/11), 15.17 KiB | 2.17 MiB/s, done.
Total 11 (delta 8), reused 0 (delta 0)
remote: Resolving deltas: 100% (8/8), completed with 3 local objects.
To https://github.com/fuddl/bare-minimum-3d.git
   d547d41..43329b5  feat/PR-023 -> master
```


## Misc
Change remote url
```
➜  typescript-react-examples git:(main) git remote set-url origin https://github.com/mithi/front-end-playground.git
```

Check remote branches
```
$ git branch -r 
  origin/chore/github-workflow
  origin/docs/update-readme
  ...
```
