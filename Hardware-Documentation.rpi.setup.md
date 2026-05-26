# Requirements:<br/>
* Running linux system with SD-Card port
* SD-Card, min 16GB
* Internet Connection
* Raspberry Pi 4 or 5
## Getting image
* [Download](https://www.raspberrypi.com/software/operating-systems/) to `.../Download/Dir`
* decompress with `unxz .../Download/Dir/2026..raspio...xz`
* insert SD-Card and get device name (usally `/dev/sdX`, most likely `/dev/sda`)
* transfer os-image to SD-Card `dd if=.../Download/Dir/2026..raspoi.img of=/dev/sda bs=4k`
## [Enabling headless start](https://www.raspberrypi.com/documentation/computers/getting-started.html#headless-setup)
### for Ethernet
* mount bootfs `mount /dev/sdX1 /mnt`
* create empty file named ssh to start ssh service at boot `touch /mnt/ssh`
* add Username:cryptedPassword to file userconf.txt `echo user:$(openssl passwd -6 password) > /mnt/userconf.txt`
* unmount bootfs `umount /mnt` and insert SD-Card to rasperry pi and power it up
* get IP-Address of rasperry pi from router or connect it to HDMI device, where at the login the address is displayed
* ethernet works out of the box as a dhcp-client
### using USB OTG [more Info](https://www.raspberrypi.com/news/usb-gadget-mode-in-raspberry-pi-os-ssh-over-usb/)
* after verifying system release is at least trixie or newer install rpi-usb-gadget `apt install rpi-usb-gadget` 
  and turn it on ``rpi-usb-gadget on`` and reboot the system ``systemctl poweroff``
* enable ssh `systemctl enable sshd`
* don't forget to add an user

To get it working is a little bit playing around.<br/>
The Raspberry Pi sets up two connection with Networkmanager. One as "shared", that provides a dhcp client. So
setting a connection to "Automatic (DHCP)" to the new adapter called something like "en....." in Networkmanager 
on the host computer enables a direct communication from host to raspberry pi. The ip-address of the raspberry pi 
in this case ends with "xxx.yyy.zzz.1" where "xxx.yyy.zzz" is the network part of the assigned ip-address on 
the newly found ethernet device "en....".<br/>
An other option is the use of the "client" connection, that has been established on raspberry pi, where the 
host computer must provide a dhcp service and assigns the ip address to the raspberry pi.<br/>
In both case the host computer must act as a router, where the "en..." device is masquerated
to enable internet on raspberry pi.  
### [Raspberry Pi Connect](https://www.raspberrypi.com/documentation/services/connect.html)
is also a possibility to connect to raspberry pi, when it has been successfully configurated 
to reach the internet.


