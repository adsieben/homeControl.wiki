# Requirements:<br/>
* Running linux system with SD-Card port
* SD-Card, min 16GB
* Internet Connection
* Rasperry Pi 4 or 5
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
### using USB OTG [more Info](https://www.raspberrypi.com/news/usb-gadget-mode-in-raspberry-pi-os-ssh-over-usb/)
* after verifying system release is at least trixie or newer install rpi-usb-gadget `apt install rpi-usb-gadget` 
  and turn it on ``rpi-usb-gadget on`` and reboot the system ``systemctl poweroff``


