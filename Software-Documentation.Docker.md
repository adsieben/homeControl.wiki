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
## [Run](https://docs.docker.com/reference/cli/docker/container/run/) an image
The instance needs an image, that can be [build](https://docs.docker.com/reference/cli/docker/buildx/build/)
or taken from somewhere. To **run** a **new** container and attach to a bash:
```
docker run --rm -it ubuntu bash
```
"t" allocate a tty, "i" connects to it, "rm" deletes the container after ending.
The container stops when the program exits. To start a container, that keeps alive:
```
docker run --rm -d ubuntu tail -f /etc/hostname
docker run --rm -d ubuntu sleep inf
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

