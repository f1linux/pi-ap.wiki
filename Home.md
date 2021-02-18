Welcome-

_**pi-ap**_ is a series of bash scripts that automate the configuration of a Raspberry Pi into a Wireless Access Point. Using _**pi-ap**_ is quite simple and requires really no Linux knowledge or experience.

_**pi-ap**_ is really just a wrapper using a series of bash scripts to automate the configuration of ***hostapd***, ***wpa_supplicant***, ***dnsmasq*** and ***dhcpcd***.  _**pi-ap**_ additionally sets the hostname, configures some basic FW rules and masquerading and a few other things, but delivering the AP functionality is done by automating the config of those (4) key services.

Uses Cases:
--
_**pi-ap**_ is not intended to replace enterprise class WiFi solutions.  A few obvious use cases are:

- Covering a WiFi dead spot in your home
- Extending WiFi access into your backyard for surfing the Internet from your Hammock on a sunny DRY afternoon
- Teaching networking

Requirements:
--

- Raspberry Pi 3B+ or Pi 4
- Internet-connected Router with at least 1 port enabled for DHCP enabled
- Ethernet Cable to uplink the Pi on eth0 to the router

**NOTE**: Most ISP will ship their consumer routers with DHCP enabled on the free Ethernet port(s)

Instructions:
--
In addition to below instructions, there's a YouTube video tutorial that demonstrates a _start-to-finish_ install of pi-ap at: [https://rumble.com/vdy5t1-create-a-cheap-wifi-access-point-with-a-raspberry-pi.html](https://rumble.com/vdy5t1-create-a-cheap-wifi-access-point-with-a-raspberry-pi.html). Video is 8 minutes in total, but you only need to watch the first 4 minutes of it really.

1. Connect Pi to Internet connected Router via Pi's _**eth0**_ Ethernet port BEFORE continuing!

2. Login to your Pi and download _**pi-ap**_:

`git clone https://github.com/f1linux/pi-ap`

3. Change working path to:

`cd pi-ap`

4. Edit default values in "variables.sh" file. Although pi-ap will probably "**_just-work_**" without changing anything (assuming you're not using same subnet as the Pi's 192.168.0.0/28 used to assign AP clients IPs). I really suggest you change at least the _**SSID**_ & _**APWPASSWD**_ variables:
    
`nano variables.sh`

5. After saving and exiting the file, execute the main install script:

`sudo ./install.sh`

6. After it reboots, choose the SSID you set in _**variables.sh**_ from your list of WiFi networks and connect using the password you set for it.  That's it, you're all done.

7. SSH into Pi on AP Address:  If you haven't changed the default subnetting, you can SSH into Pi using the AP's address now:

`ssh pi@192.168.0.1`

Hope you find Pi-AP useful!

Terrence Houlahan, Linux & Network Engineer

[StackExchange Raspberry Pi Profile](https://raspberrypi.stackexchange.com/users/97613/f1linux)

[www.YouTube.com/user/LinuxEngineer](https://www.YouTube.com/user/LinuxEngineer)

[raspberrypi.stackexchange.com pi-ap](https://raspberrypi.stackexchange.com/a/104175/97613)