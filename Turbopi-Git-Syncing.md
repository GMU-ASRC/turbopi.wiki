## Initializing the turbopi-root git repository on the Pi
From [StackOverflow](https://stackoverflow.com/a/18999726/2712730):
```console
git init
git remote add origin PATH/TO/REPO
git fetch
git reset origin/main --hard  # Required when the versioned files existed in path before "git init" of this repo.
git checkout -t origin/main
```  
> NOTE: -t will set the upstream branch for you, if that is what you want, and it usually is.  
Also, --hard will not stage the changes made to the repo. If any files managed by git already existed, they will be overwritten with the repository's version.

To install caspyan, you can run:  
```console
git submodule update --init --recursive
```
You will need my Personal Access Token (PAT) to download caspyan.

## Updating code from Github

To move to a different branch, run
```console
git fetch --all
git switch main
```
where `main` is the name of the branch you want to be on.

To update the Pi with code from Github, first run
```console
git pull
```

If someone has changed a git-managed file, you will see this: 
```console
> error: Your local changes to the following files would be overwritten by merge:
> 	...
> Please commit your changes or stash them before you merge.
> Aborting
```

to override this, you can do
```console
git reset origin/main --hard
```
where `main` is replaced by the name of the branch you want to be on.  
WARNING: This will overwrite any conflicting files.