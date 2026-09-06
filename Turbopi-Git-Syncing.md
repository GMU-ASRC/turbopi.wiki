While it's possible to move files to and from a single TurboPi without going through git, doing so for multiple robots can be tedious and error-prone. Instead, we use git to synchronize the state of the home directory. 
Git syncing requires the pi to be connected to the internet. We have a guide for how to connect it to the lab router here: [[Disabling HiWonder TurboPi WiFi Access Point]]


# Initializing the turbopi-root git repository on the Pi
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

# Pushing code from your computer to a robot

This is outside the scope of this wiki, sorry. There are lots of [resources online for learning how to use git](https://git-scm.com/learn), and what `git` even is. But a quick summary:

Git is version control software, which lets you see past versions of the code, store multiple versions of the codebase (branches) which can be developed separately and combined later, and upload and download changes to the code from computer to computer.

Git is "local first", which means that it's designed to work even if you have no internet. You do most things on your computer first, and only move information between your computer and the internet on demand, with certain commands like `git fetch`/`git pull`/`git clone` downloading information from the web, and `git push` to push code from your local repository of files to the web.

In typical development, you have a local repository of files called the working tree. You make a branch, make changes to the files on your computer, and then make a snapshot of the current state of your working tree by `git commit`ting your changes to a branch. Then, you can `git push` these changes to send these files to the internet for safe-keeping and for others to download with `git fetch` and `git pull`. When other people make changes, you'll be able to merge them together with yours with `git pull`, resolve any merge conflicts on your computer, and then upload the merged version again.

> [!CAUTION]
> We have two big rules for code on the TurboPis:
> 1. **Do NOT** push code from the TurboPis.
> 2. Assume any un-pushed code or changes (i.e. not uploaded to GitHub) on the TurboPis will be **overwritten** by someone else when they use it.

# Pulling code from GitHub to a robot

To get code from GitHub to a robot, you'll need to type commands into a terminal on the TurboPi. See [[Connecting via SSH|Connecting to the TurboPi#Connecting-via-ssh]] for how to get an SSH terminal connected to the TurboPi. Or, you can [[connect via VNC|Connecting to the TurboPi#Connecting-via-vnc]] or attach a monitor to the robot and open a terminal window on the Pi itself.

To move to a different branch, run
```console
git switch main
```
where `main` is the name of the branch you want to be on.

> [!Important]
> If you're trying to switch to a branch that you've just created but never used on a particular TurboPi before, you may need to `git fetch` first which will make git go online to find out what new branches and changes were made. Remember, git is local first!

> [!TIP]
> If git complains that `pull`ing would overwrite local changes, you can try forcing it: <code>git switch <kbd>BRANCH TO SWITCH TO</kbd> --force</code>. Obviously, this will overwrite any uncommitted and unpushed changes on the Turbopi.

To update the Pi with code from Github, first make sure you're on the right branch, then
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
<pre><code class="console">git reset origin/<kbd>main</kbd> --hard</code></pre>

where <kbd>main</kbd> is replaced by the name of the branch you want to be on.
> [!WARNING]
> A `--hard` reset may overwrite any conflicting files.