# How to upgrade discourse version
```
$ git checkout master
$ git fetch upstream
$ git merge upstream/master
$ git checkout production
$ git merge master
```
Normally, you have to solve conflicts.