# Installation
We need to identify the device for the modbus usb dongle.
```
ls /dev/ttyUSB*
```

We use a Docker image of debian and include the modpull package.

```
docker run -d --device=/dev/ttyUSBxx:/dev/ttyUSB0 --name deb-mbpoll debian:bookworm-slim tail -f /etc/fstab
```

Inside the running container we install mbpoll

```
docker ps
docker exec -it deb-mbpoll bash

apt update
apt install mbpoll
```

Now we can try to read some values: (-a DeviceId)
```
mbpoll -m rtu -a 4 -r 8192 -t4:float -c 3 -0 -B -l 1000 -b 9600 -d 8 -s 1 -P none -q /dev/ttyUSB0
```

Get only the values:
```
mbpoll -m rtu -a 4 -r 8192 -t4:float -c 12 -0 -B -1 -b 9600 -d 8 -s 1 -P none -q /dev/ttyUSB0 |  \
 grep ":" | cut -d ":" -f 2   | tr "\n" " " | sed -e "s/\([[:digit:]]*\)\ (\(-[[:digit:]]*\))/\2/g"
```

And that in a loop
```
while (true); do \
echo $(mbpoll -m rtu -a 4 -r 8192 -t4:float -c 12 -0 -B -1 -b 9600 -d 8 -s 1 -P none -q /dev/ttyUSB0 | \
  grep ":" | cut -d ":" -f 2   | tr "\n" " " | sed -e "s/\([[:digit:]]*\)\ (\(-[[:digit:]]*\))/\2/g"); \
  sleep 0.2; \
done
```
When we have enough, we simply exit from the container with e. g. 
<kbd>Ctrl</kbd> + <kbd>d</kbd>, and stop the container 

```
docker container stop deb-mbpoll
```

and remove it, when not longer needed:

```
docker container rm deb-mbpoll
```

# Documentation
[Manual](https://www.chintglobal.com/content/dam/chint/global/product-center/instruments-meters/electricity-meter/din-rail-meter/dtsu666/manual/DTSU666%20DSSU666%20User%20Manual.pdf)

## Hex <--> Dec Table

hex | dec
--- | ---
2000 | 8192
2002 | 8194
2004 | 8196
2006 | 8198
2008 | 8200
200A | 8202
200C | 8204
200E | 8206
2010 | 8208
2012 | 8210
2014 | 8212
2016 | 8214
2018 | 8216
201A | 8218
201C | 8220
201E | 8222
2020 | 8224
2022 | 8226
2024 | 8228
2026 | 8230
2028 | 8232
202A | 8234
202C | 8236
202E | 8238
2030 | 8240
2032 | 8242
2034 | 8244
2036 | 8246
2038 | 8248
203A | 8250
203C | 8252
203E | 8254
2040 | 8256
2042 | 8258
2044 | 8260

