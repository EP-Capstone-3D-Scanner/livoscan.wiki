## Ubuntu



## Arch Linux

### Docker Setup

As according to
[Docker - ArchWiki: Installation](https://wiki.archlinux.org/title/Docker#Installation)

Run

```
sudo pacman -S docker docker-compose docker-buildx
```

To manage Docker as a non-root user without using `sudo`, the user must be added to a docker group as directed by the Docker Docs [Linux post-installation steps for Docker Engine](https://docs.docker.com/engine/install/linux-postinstall/)

```
sudo groupadd docker
sudo usermod -aG docker $USER
```

Then log out and log back in so that the change is applied to all new terminal sessions.

Docker containers are given access to run graphical programs by following instructions in the ArchWiki [Docker - ArchWiki: Run graphical programs inside a container](https://wiki.archlinux.org/title/Docker#Run_graphical_programs_inside_a_container)

Run

```
xhost +local:docker
```

The command has been modified from the ArchWiki to only give access to users in the docker group that was added previously.

### ROS2 Setup

To allow ROS2 to function, multicast must be enabled. This is done as directed by the ROS2 Humble documentation [Installation troubleshotting](https://docs.ros.org/en/humble/How-To-Guides/Installation-Troubleshooting.html#enable-multicast)

Run

```
sudo ufw allow in proto udp to 224.0.0.0/4
sudo ufw allow in proto udp from 224.0.0.0/4
```
