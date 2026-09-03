## Jetson Agx Orin

These were the steps taken for a Jetson that was flashed using NVIDIA SDK Manager with only the Jetson Linux image and nothing else. The Jetpack version used was Jetpack 6.2.3.

### Initial Docker Setup

According to [Jetson AGX Orin Docker Setup Guide](https://docs.nvidia.com/jetson/agx-orin-devkit/user-guide/latest/setup_docker.html), run the following:

```
sudo apt-get update
sudo apt install -y nvidia-container curl
```

```
curl https://get.docker.com | sh && sudo systemctl --now enable docker
sudo nvidia-ctk runtime configure --runtime=docker
```

```
sudo systemctl daemon-reload && sudo systemctl restart docker
```

## Livox Avia Setup

```
sudo nmcli connection add type ethernet con-name "Livox_Static" ifname eno1 ip4 192.168.1.50/24 gw4 192.168.1.1
sudo nmcli connection up "Livox_Static"
```

### Finish

Now the Jetson is ready to run LIVOscan. Next, follow the steps outlines in ...

## Jetson Orin Nano



## Arch Linux

### Docker Setup

As according to
[Docker - ArchWiki: Installation](https://wiki.archlinux.org/title/Docker#Installation)

Run

```
sudo pacman -S docker docker-compose docker-buildx
systemctl enable docker.socket
systemctl start docker.socket
```

docker.socket starts the docker service when docker is first used. This is useful in a desktop environment.

Alternatively docker.service can be enabled so that docker service starts upon booting the computer, but this causes boot up times to increase. This is useful in a desktop-less environment.

To manage Docker as a non-root user without using `sudo`, the user must be added to a docker group as directed by the Docker Docs [Linux post-installation steps for Docker Engine](https://docs.docker.com/engine/install/linux-postinstall/)

```
sudo groupadd docker
sudo usermod -aG docker $USER
```

Then log out and log back in so that the change is applied to all new terminal sessions.

Docker containers are given access to run graphical programs by following instructions in the ArchWiki [Docker - ArchWiki: Run graphical programs inside a container](https://wiki.archlinux.org/title/Docker#Run_graphical_programs_inside_a_container)

```
mkdir -p ~/.config/autostart
touch ~/.config/autostart/xhost-docker.desktop
printf "[Desktop Entry]\nType=Application\nName=Docker Xhost Permission\nExec=xhost +local:docker\nTerminal=false\nNoDisplay=true" > ~/.config/autostart/xhost-docker.desktop
```

This runs the equivalent of

```
xhost +local:docker
```

upon startup of the computer.

### ROS2 Setup

To allow ROS2 to function, multicast must be enabled. This is done as directed by the ROS2 Humble documentation [Installation troubleshotting](https://docs.ros.org/en/humble/How-To-Guides/Installation-Troubleshooting.html#enable-multicast)

Run

```
sudo ufw allow in proto udp to 224.0.0.0/4
sudo ufw allow in proto udp from 224.0.0.0/4
```

### NVIDIA GPU Setup

[Graphics processing unit - ArchWiki](https://wiki.archlinux.org/title/Graphics_processing_unit)

```
sudo pacman -S nvidia-utils nvidia-open
```

[NVIDIA](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

```
sudo pacman -S nvidia-container-toolkit
```

```
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### Xephyr Setup

Xephyr is used to allow rviz2 to run smoothly on Arch Linux by creating a sandbox display for the application to run its window in. Without this, rviz2 may cause the display server to freeze.

```
sudo pacman -S xorg-server-xephyr
```

Next Openbox will be used as a window manager to run within Xephyr. This allows rviz2 to properly operate.

```
sudo pacman -S openbox
```

```
Xephyr -br -ac -noreset -resizeable -screen 1280x720 :1 & sleep 1 && DISPLAY=:1 openbox
```

### QEMU Setup

```
sudo pacman -S qemu-user-static qemu-user-static-binfmt
```

```
sudo systemctl restart systemd-binfmt.service
```