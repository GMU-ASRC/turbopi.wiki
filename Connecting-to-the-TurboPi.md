# Connecting via direct WiFi to the TurboPi

> [!TIP]
> If you're connecting to the TurboPi before we've set it up for the first time, this is your only option.
>
> If the TurboPi has completed [[our setup|Factory-Reset,-Powerup,-and-Automated-Setup]], it will turn on in [router mode](#Connecting-via Router) (described below). You can switch it to the Direct WiFi AP mode by [[using the button 2 towards the rear|Making the TurboPi buttons work#wifi]] (**4H**).

Open your computer's WiFi menu and let it scan for networks.

You should see a network that starts with `HW-` followed by a bunch of random letters and numbers. This is the WiFi access point created by the TurboPi

Note: There's no easy way to tell what the WiFi name will be. However, it is unique to the Pi board that's on the TurboPi, so it won't change.  

If there are multiple TurboPis turned on and in AP mode (direct WiFi access point mode which is the default from the factory), then multiple networks like this will show up.

The password for the WiFi will be `hiwonder`.

> [!NOTE]
> You may not have internet access while connected to the Pi directly!
> Once you connect to the Pi's access point, your computer will likely disconnect from all other WiFi networks.
> You may wish to open any other Wiki pages or internet resources now until you're ready to disconnect from the Pi.

The connection info for all TurboPis in direct AP mode is the same:  
IP: `192.168.149.1`  
Hostname: `raspberrypi`  
`.local` MDNS address: `raspberrypi.local`  

Note: If you connect a TurboPi in direct AP mode via Ethernet to a router, and you're also connected to the router, the IP will be assigned via DHCP, but the hostname and .local adress will be the same as above. Both you and the TurboPi should have Internet while connected this way.

# Connecting via Router

You can connect the Pi to an ethernet port on your router, or advanced users can remote into the Pi using the direct connection method described above and setup a router WiFi connection using nmcli or the settings GUI.

> [!NOTE]
> It is not possible to connect the TurboPi to enterprise WiFi networks (Enterprise WPA2/3) like `eduroam`.

Once the TurboPi is on the network, either via WiFi or otherwise, you can connect to it from any other computer on the network.

The Pi will have a hostname and IP based on the number of the robot, which was assigned during [[robot setup|Factory-Reset,-Powerup,-and-Automated-Setup]]:

IP: <samp>192.168.9.1<kbd>ROBOTNUMBER</kbd></samp>  
Hostname: <samp>turbopi-<kbd>ROBOTNUMBER</kbd></samp>  
`.local` MDNS address: <samp>turbopi-<kbd>ROBOTNUMBER</kbd>.local</samp>  

<kbd>ROBOTNUMBER</kbd> is always a 2-digit number. So, here's what the connection info for robot `01` looks like:  
IP: `192.168.9.101`
`.local` MDNS address: `turbopi-01.local`

Note that this is a static IP where the third byte is `9`. Some routers may not be configured to support this, or may overlap this, causing network issues.

# Getting control of the Pi

## Connecting via SSH

If you're on Windows, press <kbd> ⊞ Start </kbd> and search for <samp><kbd>Terminal</kbd></samp> and open it. Windows 10 users may need to download it from the Microsoft Store.

I presume Mac and Linux users already know which terminal emulator they'd like to use.

Once you're in your terminal, this is the structure of command you'll use to connect:

<kbd>ssh pi@<samp>\<ADDRESS\></samp></kbd>

The `<ADDRESS>` depends on your connection method, i.e. whether you're using direct AP, or if both you and the TurboPi are connected to the same router.

If you're on Windows or Linux, you can use the ip, bare hostname, or .local mdns name as the `<ADDRESS>`  
If you're on a Mac, you can only use the ip or .local name.

So, for robot `01`, you might use  
`ssh pi@turbopi-01.local` or `ssh pi@192.168.9.101` in router mode, or   
`ssh pi@raspberrypi.local` in direct AP mode.

The password is `raspberry`.

## Connecting via VNC

A VNC viewer lets you control the TurboPi by broadcasting its screen to your computer.

* [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) (recommended for Windows/MacOS)
* TigerVNC (recommended for Ubuntu)

Note: The `<ADDRESS>` depends on your connection method, i.e. whether you're using direct AP, or if both you and the TurboPi are connected to the same router.

If you're on Windows or Linux, you can use the ip, bare hostname, or .local mdns name as the `<ADDRESS>`  
If you're on a Mac, you can only use the ip or .local name.

1. Enter the `<ADDRESS>` into the URL bar in VNC viewer.
2. Enter the user info:
  * Username: `pi`
  * Password: `raspberry`
  * (you can select Remember Password as this won't change across TurboPis)
3. If prompted, save the fingerprint (<kbd>Yes</kbd>)
4. Wait to be connected. You should see the Pi desktop once connected.