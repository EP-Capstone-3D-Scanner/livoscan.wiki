# Testing

## Testing the full system

Once you are connecting to the Jetson through SSH, open up 5 different terminals which will be used for running several processes.

### Terminal 1

```
docker compose up dev
```

### Terminal 2

```
docker compose exec dev bash
```

```
source install/setup.bash
ros2 launch foxglove_bridge foxglove_bridge_launch.xml
```

### Terminal 3

```
docker compose exec dev bash
```

```
source install/setup.bash
ros2 launch livoscan lidar.launch.py
```

### Terminal 4

```
docker compose exec dev bash
```

```
source install/setup.bash
ros2 launch livoscan camera.launch.py
```

### Terminal 5

```
docker compose exec dev bash
```

```
source install/setup.bash
ros2 launch livoscan livo.launch.py
```