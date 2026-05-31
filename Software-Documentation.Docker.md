# Install docker on raspberry pi
Follow these [instructions](https://docs.docker.com/engine/install/debian/)

## Summary of official doku:
### Activate docker repository
```
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

### Install the Docker packages
```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Start, enable (to start after boot) and check with systemctl
```
sudo systemctl status docker
sudo systemctl start docker
sudo systemctl enable docker
```

## Post Install Routines
### [Running docker images as non root](https://docs.docker.com/engine/install/linux-postinstall/)

To create the docker group and add your user:

Create the docker group.
```
sudo groupadd docker
```

Add your user to the docker group.
```
sudo usermod -aG docker $USER
```
Log out and log back in so that your group membership is re-evaluated.

# Working with Docker

## Network issues
There are many issues reported, when the computer acts as a router for (e. g. https://forums.docker.com/t/docker-stops-internet-on-local-machine/141536)
* virtual machines
* docker instances
* hardware connected clients, that need access to internet

There is no simple solutions that solves all setups. In that cases an advanced knowledge about
* Network management (NetworkManager)
* iptables
* nftables

does not harm. Do not get frustrated even when some tools switch from one network tool to another 
and your solution gets worthless. We work on a system that gets forward and it is developing all
the time.

## [Run](https://docs.docker.com/reference/cli/docker/container/run/) an image
The instance needs an image, that can be [build](https://docs.docker.com/reference/cli/docker/buildx/build/)
or taken from somewhere. To **run** a **new** container and attach to a bash:
```
docker run --rm -it ubuntu bash
```
"t" allocate a tty, "i" connects to it, "rm" deletes the container after ending.
The container stops when the program exits. To start a container, that keeps alive:
```
docker run --rm -d _my.container_ tail -f /etc/hostname
docker run --rm -d _my.container_ sleep inf
```
To start an image automatically when docker starts use the 
[restart policy](https://docs.docker.com/engine/containers/start-containers-automatically/) 
```
docker run --restart always -d _my.container_ tail -f /etc/hostname
```
```
docker update --restart always _my.container_
```



To **attach** to a **running** container
```
docker attach _my.container_ 
```

To **exec**ute a new command (mostly bash) in a **running** container
```
docker exec -it _my.container_ sh -c "echo a && echo b"
```

List all containers running or stopped
```
docker container ls -a
docker ps -a
```

Remove no more needed containers
```
docker container rm _my.container_
docker container prune
```

