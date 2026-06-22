# Arch Linux

As according to
[Docker - ArchWiki](https://wiki.archlinux.org/title/Docker)

Run

```
sudo pacman -S docker docker-compose docker-buildx
```

To allow ROS2 to function, multicast must be enabled. This is done as directed by the ROS2 Humble documentation [Installation troubleshotting](https://docs.ros.org/en/humble/How-To-Guides/Installation-Troubleshooting.html#enable-multicast)

Run

```
sudo ufw allow in proto udp to 224.0.0.0/4
sudo ufw allow in proto udp from 224.0.0.0/4
```