[Git](http://www.sbf5.com/~cduan/technical/git/git-1.shtml)


##### Undo local commited changes
```
# nuke committed changes and never see it again
git reset --hard HEAD~1

# undo the commit but keep your changes
git reset HEAD~1
```

##### Merge develop -> feature 

```sh
git merge develop
```

##### Delete branch

```sh
# delete local branch
git branch -d feature/kanuku/hystrix-integration

# remove it from remote after deletion
git push origin :feature/kanuku/hystrix-integration

```

