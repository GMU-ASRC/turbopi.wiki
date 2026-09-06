There are a couple methods you can use to move code or files to and from the pi filesystem:
* Making a git branch with your changes, and pulling the code to the TurboPi
  * This is the best option when you want to push code to the whole swarm or save your work.
* Remote Desktop or [[VNC software|Connecting to the TurboPi#connecting-via-vnc]] which let you see the TurboPi screen through your computer and then copy/pasting code for each file or writing code directly on the Pi
* VSCode Remote Development
* File transfer apps

### File Transfer Software
#### Windows
* [WinSCP](https://winscp.net/eng/index.php)
* built-in `scp` command ([guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/4/html/system_administration_guide/configuring_an_openssh_client-using_the_scp_command))
#### MacOS
* [Cyberduck](https://cyberduck.io/)
* [Transmit](https://panic.com/transmit/) (paid)
#### Linux
* Ubuntu with GNOME: [File Manager>`Other Locations` in sidebar>`Connect to Server`](https://help.gnome.org/gnome-help/nautilus-connect.html)

   Connect with either SSH or SFTP protocol scheme:
   * `sftp://pi@<turbopi address or ip>`
   * `ssh://pi@<turbopi address or ip>`

* All distros: built-in `scp` command ([guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/4/html/system_administration_guide/configuring_an_openssh_client-using_the_scp_command))


**!! Be aware!**
If you're using a method of automatically syncing from your computer to the Pi, beware of time differences: The Pi image was created by HiWonder in China, so the time zone on the Pi is different. Many file syncing programs use the file modification date as syncing criteria, so this time zone may cause issues.  
We can resolve this by changing the localization time. You can do this by using the `sudo raspi-config`, which is mostly self-explanatory.  
[Related StackExchange post (not recommended for most people)](https://raspberrypi.stackexchange.com/questions/87164/setting-timezone-non-interactively)  
Additionally, the Pi has no real-time clock, so as soon as the robot loses power, it stops counting the seconds going by.  
This can partially be resolved by connecting the Pi to the internet once it's powered on, which *should* allow the Pi to sync with a time server.  
But be aware that sometimes the time can still get out-of-sync.


