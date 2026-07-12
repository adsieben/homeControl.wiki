[source](https://wiki.archlinux.org/title/Udev), [source](http://www.linux-usb.org/USB-guide/c607.html)
# Tools for obtaining information

Get some information about the device /dev/ttyUSBxx

```
udevadm info --attribute-walk --path=$(udevadm info --query=path --name=/dev/ttyUSBxx)
```
or sometimes that is enough info to get attributes to use afterwards
```
udevadm info --attribute-walk --name=/dev/ttyUSBxx
```
To find a device the port can be monitored and gives informations when the device gets plugged in
```
udevadm monitor
```

If rules fail to reload automatically:
```
udevadm control --reload
```
To manually force udev to trigger your rules:
```
udevadm trigger
```

Also `lsusb` is a strong and powerful tool

# udev - rules
Add a file to `/etc/udev/rules.d/`
```
touch 99-setUSBNames.rules
```
Depending of the kind of attribute used to choice the device in a unique way the rules 
can differ. For example vendor and type, usb-id ... can be used.

In this case the USB-Port is used, so when the USB-stick put in that specific port it 
gets a new alias. Run as root:

```
cat << EOF >> /etc/udev/rules.d/99-setUSBNames.rules
ACTION=="add", SUBSYSTEMS=="usb", KERNELS=="1-1", SYMLINK+="ttyUSBEVSEcontrol"
EOF
```
Afterwards reload and trigger udev.