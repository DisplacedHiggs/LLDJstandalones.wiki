## git tricks

### synching your fork with DisplacedHiggs
```
# first make sure to have set DisplacedHiggs as remote upstream
# git remote add upstream https://github.com/DisplacedHiggs/LLDJstandalones.git

git fetch upstream
get checkout master
git merge upstream/master
git push origin master
```

## bash tricks
From cmslpc nodes, make a file called `~/.login` and put in it just the line `bash --login`. This will log you in to a bash shell automatically, but `scp` still works.