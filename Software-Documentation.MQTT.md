# Installation
[Long instruction](https://github.com/sukesh-ak/setup-mosquitto-with-docker?tab=readme-ov-file)

Create a working directory with subfolders

```
./mosquitto/config 
./mosquitto/data
./mosquitto/log
```
`$ mkdir -p ./mosquitto/{config,data,log}`

Create the config file:
```
cat <<EOF > ./mosquitto/config/mosquitto.conf
persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log

allow_anonymous true
listener 1883
EOF
```

Don't change to the mosquitto working directory
```
cd mosquitto
cd ..
```

Fetch and run the [Dockerimage](https://hub.docker.com/_/eclipse-mosquitto) 
```
$ docker run -it -p 1883:1883 -v "$PWD/mosquitto/config:/mosquitto/config" -v "$PWD/mosquitto/data:/mosquitto/data" -v "$PWD/mosquitto/log:/mosquitto/log" eclipse-mosquitto

```
or using alpine linux as base (small: 5MB)
```
$ docker run -it -p 1883:1883 -v "$PWD/mosquitto/config:/mosquitto/config" -v "$PWD/mosquitto/data:/mosquitto/data" -v "$PWD/mosquitto/log:/mosquitto/log" eclipse-mosquitto:alpine
```

or use Docker [volumes](https://docs.docker.com/engine/storage/volumes/).

The [restart policy](https://docs.docker.com/engine/containers/start-containers-automatically/) can be used to start the container when docker starts:
```
$ docker run --restart always -d -p 1883:1883 -v "$PWD/mosquitto/config:/mosquitto/config" -v "$PWD/mosquitto/data:/mosquitto/data" -v "$PWD/mosquitto/log:/mosquitto/log" eclipse-mosquitto:alpine
```

# Usage
On a terminal a subscriber can be started
```
mosquitto_sub -h host -t "topic/CaseSensitive"
```
On an other a publisher can be started
```
mosquitto_pub -h host -t "topic/CaseSensitive" -m "Message"
```

# Sources
* https://www.emqx.com/en/blog/mosquitto-mqtt-broker-pros-cons-tutorial-and-modern-alternatives
