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
ros2 launch livoscan lidar.py
```

### Terminal 4

```
docker compose exec dev bash
```

```
source install/setup.bash
ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zed2i
```

### Terminal 5

```
docker compose exec dev bash
```

```
source install/setup.bash

```