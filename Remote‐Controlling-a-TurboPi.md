There are two ways to remote-control a TurboPi, either using your phone or a computer + game controller. The phone method is much harder to drive, but lets you see an image from the robot. The game controller method requires you to have a computer on the same Wi-Fi network as the robot.

## Phone Control
This method works on both factory imaged TurboPis, as well as ones with our custom software, and works whether you're using a direct WiFi connection between your phone and the robot, or if they're connected through a common router. If you have a phone with the [HiWonder App](https://www.hiwonder.com.cn/download/foreignSofts?get_app=1) | [iOS direct link](https://apps.apple.com/cn/app/wonderpi/id1477946178) |  [Android direct link](https://play.google.com/store/apps/details?id=com.Wonder.Pi), simply make sure you're on the same network as the robot. See https://github.com/GMU-ASRC/turbopi/wiki/Connecting-to-the-TurboPi for how to connect via direct WiFi or via a router. Then, open the app and select your robot. You will be able to send commands to the robot to move it in any direction, but you cannot move or turn at the same time.

## Computer + Game Controller

### Installing Python

I recommend you use uv to install and manage Python.

Open a Terminal window (i.e. Windows Terminal, iTerm2)

* Ubuntu/MacOS: See Here https://docs.astral.sh/uv/getting-started/installation/
* Windows: `winget install --id=astral-sh.uv  -e` or see link above for more options

Once installed, try the `uv` command to make sure you can run it. You may need to fully close and re-open your terminal.

On Windows, you may need to disable some App Execution Aliases in your [advanced app settings](ms-settings:developers) (search for `Manage App Execution Aliases`). Disable the following aliases (there may be more than two):

* Python
* Python install manager

Once you can run `uv`, you can use it to install Python with `uv python install --default`. This will install the latest version of Python and add it to your Path.

If you prefer not to use uv, look up a guide for how to install [Python ](https://www.python.org/downloads/)for your OS.

Make sure you can run `python --version` before proceeding to the next step.

### Installing git

On Windows, you can install git by running `winget install Git.Git`.

For Linux/MacOS users, refer to https://git-scm.com/install/

Make sure you can run `git` in your command line before proceeding.

### Downloading and running the robot control script

If you have git, run one of the following commands. Or, [download it as a `.zip` file](https://github.com/GMU-ASRC/turbopi/archive/refs/heads/main.zip) and unzip it.
* `git clone https://github.com/GMU-ASRC/turbopi.git`
* `git clone git@github.com:GMU-ASRC/turbopi.git` (You'll need to register [your computer's SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) with [your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) for this to work)

Navigate to the folder containing the `xremote.py` file, right-click and `Open in Terminal`, or open a terminal and `cd` to the `turbopi` directory.

#### First-time setup

If you're running this script for the first time, you'll need to create a virtual environment, activate it, and install the dependencies.

1. Create a virtual environment

   If you have uv, run `uv venv`.

   Otherwise, first run `pip install virtualenv`, then `virtualenv .`

   Note: If you can't run `pip`, try `python -m pip`. If that doesn't work, first try running `python -m ensurepip` to install pip.

2. Activate the virtual environment

   This differs by OS and the shell you use. First, make sure you're in the correct directory by running

   * `ls -la` (Linux/MacOS)
   * `ls` (PowerShell on Windows)
   * `dir` (CMD on Windows).

   If you're in the right place, you should see `.venv` in the file list.

   Then, run the appropriate activation command:

   Shell | OS | Activation Command
   -|-|-
   CMD.exe 	| (Windows)	 | `.\.venv\Scripts\activate`
   PowerShell 	| (Windows)	 | `.\.venv\Scripts\activate.ps1`
   NuShell 	| (Windows)	 | `overlay use .\.venv\Scripts\activate.nu`
   bash/zsh	| (Unix/Mac) | `source .venv/bin/activate`
   Fish 		| (Unix/Mac) | `source .venv/bin/activate.fish`
   NuShell | (Unix/Mac) | `overlay use .venv/bin/activate.nu`

   You should see something like `(.venv)` or `(turbopi)` at the beginning of your prompt.

3. Install required packages

   Run either `uv pip install -r requirements.txt` or `pip install -r requirements.txt`

#### Running the control script

If you have a game controller, plug it in before running the script.

You will need to activate the environment by running the correct activation command (step 2 above).

If you already activated your environment and can see the `(.venv)` or `(turbopi)` in your prompt, no need to do it again.

Run the script with:

```console
python xremote.py
```

If the script is working correctly, it will scan your network for any Turbopis.

* If the TurboPi you want to control was found, simply type its two-digit number and press `enter`.
* However, the application assumes that Turbopis may not be broadcasting their IDs correctly, so you can enter an IP address of a TurboPi even if it was not found.

The search process uses UDP packets, so some TurboPis may not get found the first try. If you don't see your TurboPi number but you're sure it's connected and working properly, try running the script again.

The application will not check if a connection was successfully established. Once you press `enter`, a white window should appear. If your game controller is connected and the TurboPi is responsive, moving the joystick or pressing any buttons on your controller will set that controller as your active one. Otherwise, the application may close and any errors will be printed to the console/terminal.

You can end the program by closing your terminal, closing the white window, or sending a `Ctrl+C` command.

