## Manufacturer Resources:  
[Assembly Guide](https://drive.google.com/drive/folders/1x5IXJTTF_mz3FnN-iiRB4MxgKbYnIj25?usp=sharing)  
[Source Code + System Image](https://drive.google.com/drive/folders/1Y9FdmRe_h6JPQ0ggJe8bi1GDT4IsESSV?usp=sharing)  
[Assembly Video](https://www.youtube.com/playlist?list=PLFbzd0m6AcmLzo53o2Tsa20BS350rWGMj)  
[App links](https://www.hiwonder.com.cn/download/foreignSofts?get_app=1) | [iOS direct link](https://apps.apple.com/cn/app/wonderpi/id1477946178) |  [Android direct link](https://play.google.com/store/apps/details?id=com.Wonder.Pi)  

## Quick Software Links
### Remote Desktop
* MacOS: `Finder`>`Go`>`Connect to Server`, then connect with protocol prefix: `vnc://pi@<turbopi address or ip>`
* [UltraVNC Viewer](https://uvnc.com/)
  * Windows: `winget install ultravnc`
* [Gnome-Connections](https://apps.gnome.org/Connections/)
  * Ubuntu: `sudo apt install gnome-connections`
* TigerVNC
  * Ubuntu: `sudo apt install tigervnc`
* TightVNC Viewer
* ~~[**VNC Viewer by RealVNC**](https://www.realvnc.com/en/connect/download/viewer/)~~ We no longer recommend RealVNC Viewer; they ruined their product by requiring sign-in.
### File Transfer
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

## How-to guides:

* [[Switching from Direct Connection mode to Centralized Router/AP Mode|Disabling HiWonder TurboPi WiFi Access Point]]
* [[Moving files to the TurboPi]]
* [[The buttons on the board|Making the TurboPi buttons work]]
* [[Configuring Camera and Servos]]