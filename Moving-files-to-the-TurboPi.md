There's two parts to getting the files onto a TurboPi:
1. Getting the files from GitHub onto your computer
2. Transferring them to the TurboPi


## Step 1
For **Step 1**, we recommend you use Git. Git is version control software: It helps teams of people work on the same bits of code at the same time. With Git, two or more people can make modifications to a file, and Git can help reconcile them later. If you decide to use Git, you would be able to easily get updated code we put here on GitHub to your computer by running the command: `git pull`.

It's important to note the distinction between Git and GitHub: Git is the actual software that does the controlling of versions, and GitHub is where the collection of code, the 'repository', is stored. If you're interested in using Git, you can either [download the command-line version](https://www.git-scm.com/downloads), or, if typing commands isn't your thing, [check out some GUI apps](https://git-scm.com/downloads/guis).

* [Why programmers use git, in 2 minutes](https://www.youtube.com/watch?v=2ReR1YJrNOM)
* [How to use git (basics) in 100 seconds](https://www.youtube.com/watch?v=hwP7WQkmECE)

If you're still not sold, you can still just download zip files of the entire codebase. Either way, for step 1, head to the repository root page.  
Double check that you're on the correct branch. Here it says `main`, but you might need to work on your own separate branch at some point. 
![branch main](https://github.com/kenblu24/GMU-ASRC/assets/7890808/6ea9fee1-710c-49ec-a04b-8b6fe071f9ba)
![Click the green code button and choose Download Zip, or copy the HTTPS link.](https://github.com/kenblu24/GMU-ASRC/assets/7890808/df9e429f-89c8-4949-8469-58c81b515a6d)

Find a good spot for your files, somewhere that you won't lose them. If you're using git, open a command window in the directory you want and do a git clone command like so:
```command-line
C:\Users\you\Desktop> git clone https://github.com/kenblu24/GMU-ASRC.git
```   
This will create a folder named `GMU-ASRC` on the desktop in this case, and download the repository into it.  
If the code on GitHub changes, you can update the files by running:
```command-line
C:\Users\you\Desktop\GMU-ASRC> git pull
```   
Git will try to merge your changes, if any, with the new code.  

If you are downloading the ZIP file, simply unzip the folder. You'll need to manually resolve any modifications you've made to previous copies you've worked on.

Either way, the code that belongs on the Pi itself resides in `GMU-ASRC/hiwonder/turbopi/pi/`

## Step 2:
There are a couple methods you can use to move code to the TurboPi:
* Remoting in using [**RealVNC Viewer**](https://www.realvnc.com/en/connect/download/viewer/) or other Remote Desktop apps and copy/pasting code for each file
* Syncing the directories using a GUI app such as [**WinSCP**](https://winscp.net/eng/download.php) (Windows) or [**Cyberduck**](https://cyberduck.io/) (Windows or Mac)

The idea is to **replicate the file tree** of everything in `GMU-ASRC/hiwonder/turbopi/pi/` (from **your computer**) **to** `/home/pi/` on the **Pi**.  
Because there are multiple methods of doing this and since it is easy for something to go wrong, **ask one of us to help** guide you using your preferred method.


**!! Be aware!**
If you're using a method of automatically syncing from your computer to the Pi, beware of time differences: The Pi image was created by HiWonder in China, so the time zone on the Pi is different. Many file syncing programs use the file modification date as syncing criteria, so this time zone may cause issues.  
We can resolve this by changing the localization time. You can do this by using the `sudo raspi-config`, which is mostly self-explanatory.  
[Related StackExchange post (not recommended for most people)](https://raspberrypi.stackexchange.com/questions/87164/setting-timezone-non-interactively)  
Additionally, the Pi has no real-time clock, so as soon as the robot loses power, it stops counting the seconds going by.  
This can partially be resolved by connecting the Pi to the internet once it's powered on, which *should* allow the Pi to sync with a time server.  
But be aware that sometimes the time can still get out-of-sync.