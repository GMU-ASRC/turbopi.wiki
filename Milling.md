This is an exercise designed to get you familiar with both our TurboPis and the overall process of discovering, engineering, and deploying emergent behaviors in swarms of robots.

Let's say you've designed an entirely new robot from scratch. How do you make it do an emergent behavior? We propose 4 distinct steps:

1. Characterize  
   1. Create models of the robot's sensing and actuation characteristics  
2. Program  
   1. Program the models from Step 1. into a simulator  
3. Simulate and Explore  
   1. Find a control strategy which produces the behavior you want in your simulator  
4. Deploy  
   1. Program that same control strategy into each of the real robots  
   2. Profit???  

This is the process we used to make the TurboPis mill (follow each other in a circle).

![infovaya_graphicalabstract-card](https://github.com/user-attachments/assets/c1ffd332-83c6-4d7d-8f7f-2fac09c86939)

Today, we'll have you repeat this process.
You'll learn the ins and outs of working with TurboPis,  
how to work with a simulator and find emergent behaviors,  
and boost your technical skills.

But once also understand the overall process well enough, the idea is that you'll be able to repeat it with a new behavior or even a new robotic platform.

Let's get started!

# 1. Characterize

First, you'll need a fully-built TurboPi.  
If you've been given a pre-built one, you should re-flash the TurboPi to restore it to factory condition.

## Re-flashing the TurboPi

If you just built a TurboPi out-of-the-box, you can probably skip this section.

<details> <summary> How to factory reset a TurboPi </summary>
To re-flash the TurboPi, you'll need:

* The correct factory TurboPi image for your model of TurboPi
  * There are two models of TurboPi. There's Pi 4 and Pi 5 models. If you don't know which one you have, look up images of the Pi 4b vs Pi 5.
  * You can find the system images on Hiwonder's Google Drive. There's a link to that on the [[Home]] page of this wiki.
* Software to flash it
  * We recommend BalenaEtcher for most users on Windows, MacOS, and Ubuntu.
  * If you're on a different Linux distro, you may want to find another way to <kbd><samp> Write a bootable iso to USB </samp> (name of your distro here) </kbd>
* A microSD reader/writer
  * There are 2 fast USB A/USB C microSD writers available for use in the lab.
* Access to the microSD card slot on the Pi

Once you've downloaded the system image .iso and have a way to flash it, here's the steps:

1. Using a screwdriver, remove the four screws around the ultrasonic sensor housing.
2. Using tweezers or your fingers, gently rock the SD card around until it comes out. Be careful not to snap or scratch the SD card!
3. Plug the SD card into your computer
4. Unzip the folder you downloaded. You should see an `.iso` file.
5. Open BalenaEtcher  (or flash via your favorite utility)
   1. Select the `.iso` file
   2. Select the drive you plugged in. Careful, whatever you select will have its contents **ERASED!!!!**
   3. Click <kbd>Flash!</kbd> and wait for it to finish writing and validating.
   4. BalenaEtcher automatically dismounts and ejects the drive.
6. Remove the microSD card from the reader and put it back into the Pi.
   * The side with the gold contacts should face UP.
   * Be gentle, the microSD card **does not** require force to insert
   * Tweezers may help, but fingers give you more tactile feedback.
   * Once fully inserted, it'll still stick out a little bit.
</details>

## Powering up the TurboPi

Here's how to turn on the TurboPi:

1. Insert the two batteries into the battery holder on the bottom of the TurboPi.
   * Be sure to insert them in the correct orientation marked in the battery holder! `+` to `+` and `-` to `-`.
2. Turn on the switch on the battery holder and turn on the switch under the metal shield on the top of the robot.
3. The light on the ultrasonic sensor at the front of the robot should be blue.
4. Once the TurboPi has booted up, it will let out a short beep, and the blue light will turn off.

You can now connect to the TurboPi via VNC or `ssh`.

## Setting up the TurboPi with our software goodies

The factory TurboPi software setup has many downsides, such as requiring a direct WiFi connection (you may not have internet on your computer because it'll be connected to the TurboPi via WiFi).

We have extensively tweaked the software experience to better suit our needs. Here's the list of major changes:

* [[Connect the Pi to a local WiFi/router|Disabling HiWonder TurboPi WiFi Access Point]]
* [[Make the on-board buttons more useful|Making the TurboPi buttons work]]
* [[Manage the home `~` directory via Git|Turbopi Git Syncing]]
* Expand the system drive to get more space, set the language to `en-US` English, set the system time, and more.
* Install other nice utilities like `aptitude`, `ncdu`, `zoxide`, `pyenv` (for Python >3.9) and more.

Luckily for you, we now have an automated setup script that does these things for you.

1. Download or clone this git repo.
   * We highly recommend git cloning via the `ssh` url so you can do (Step 4. Deploy) easier.
      1. [Install Git](https://git-scm.com/downloads)
      2. [Find your computer's/user's public ssh key](https://kenblu24.github.io/RobotSwarmSimulator/devel/install.html#ssh-keys)
      3. Upload it to your github
      4. Ask one of us to add your github account to this repo (if you're not added, you won't be able to clone)
   * To clone this repo via `ssh`: `git clone git@github.com:GMU-ASRC/turbopi.git`
   * To clone this repo via `https`: `https://github.com/GMU-ASRC/turbopi.git`
   * To download this repo as a zip folder, or find those URLs again, go to [this repo's github page](https://github.com/GMU-ASRC/turbopi) and click the green `Code` button. Make sure to unzip the folder!
2. In the folder you downloaded/cloned, copy the `scripts/` folder to a USB drive.
3. (optional): Rename the `wpa.secret.EXAMPLE` file to `wpa.secret`, and fill out the correct SSID and passphrase inside that file. If you don't do this, you'll be prompted for the router info in step 7.
4. Plug the drive into a TurboPi.
5. [[Connect via VNC or SSH|Connecting to the TurboPi]]
   * Make sure you leave this page open, as you may not have internet while connected to the Pi!
6. Open a terminal in the `scripts/` folder of the USB drive.
7. Run `bash provision.sh` and follow the instructions.
8. Wait for setup to finish. The Pi will reboot to finish changing language and hostname, and continue setup after rebooting.
   * If you did this correctly, you'll need to reconnect via Router mode.
   * You may see a terminal window after the Pi reboots. If not, the setup logs can be seen with `sudo journalctl -u resume_turbopi_setup.service`.

Once setup has finished, you'll need to calibrate the TurboPi's servos and color thresholds.  
See: [[Configuring Camera and Servos]]


