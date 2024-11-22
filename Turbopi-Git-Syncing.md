While it's possible to move files to and from a single TurboPi without going through git (see this guide), doing so for multiple robots can be tedious and error-prone. Instead, we use git to synchronize the state of the home directory. 
Git syncing requires the pi to be connected to the internet. We have a guide for how to connect it to the lab router here: [[Disabling HiWonder TurboPi WiFi Access Point]]


## Initializing the turbopi-root git repository on the Pi
Before we can sync the home directory, we need to initialize git for the first time.  
You can find out if it's been setup already with `git remote -v`. If it's setup, it'll show you the URL where it came from.

From [StackOverflow](https://stackoverflow.com/a/18999726/2712730):
```console
git init
git remote add origin https://github.com/GMU-ASRC/turbopi-root.git
git fetch
git reset origin/main --hard
git checkout -t origin/main
```  
NOTE: -t will set the upstream branch for you, if that is what you want, and it usually is.  
Also, --hard will not stage the changes made to the repo. If any files managed by git already existed, **they will be overwritten** with the repository's version.

To suppress the pull warning message, set the default pull merge method. We want it to warn you if there's a merge conflict, so run:  
```console
git config pull.ff only
```  
which only allows fast-forwards.

To install caspyan, you can run:  
```console
git submodule update --init --recursive
```
You will need @kzhu4's Personal Access Token (PAT) to download caspyan.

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