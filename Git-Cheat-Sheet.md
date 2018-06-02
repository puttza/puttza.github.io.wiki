Welcome to the puttza.github.io wiki!

git clone

`$ git clone "repository_url"`

git add

`$ git add --all`

undo git add

`$ git reset`
or

`$ git reset [filename]`

git commit

`$ git commit -m "commit message"`

undo git commit

`$ git reset HEAD`

git push

`$ git push` or

`$ git push  <REMOTENAME> <BRANCHNAME>` e.g. `$ git push origin master`

git set username and email

`$ git config --global user.name "Mona Lisa"` or `git config user.name "Mona Lisa"`

`$ git config --global user.email "email@email.com"` or `$ git config user.email "email@email.com"`

git show remote url

`$ git remote show origin` or `$ git config --get remote.origin.url`

git set remote url

`$ git config --set remote.origin.url "remote_url"`

git show all branch

`$ git branch -a`

git create new branch and checkout

`$ git checkout -b "new_branch_name"`

Misc:
```
$ git diff
$ git log
$ git status
$ git pull - fetch and update the source code
$ git fetch - just see if there're any updates
```

Merge branch develop into master
```
$ git checkout master 
$ git merge develop
$ git push origin master 
```