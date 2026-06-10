For general information about the Unitree Go2, please view these resources
- **[Go2 SDK Development Guide](https://support.unitree.com/home/en/developer)**
- **[Unitree Github](https://github.com/unitreerobotics)**

## SLAM Stack
#### Installation
1. Install [Unitree Ros2](https://github.com/unitreerobotics/unitree_ros2)
2. Run the dev container in VS Code ```> Dev Containers: Reopen in Container```
3. Build and source Cyclone packages:
```shell
cd cyclonedds_ws
colcon build
source install/setup.bash
cd ..
``` 
4. Build and source Livox packages:
```shell
cd ws_livox
colcon build
source install/setup.bash
cd ..
```
5. Source and Build Unitree packages:
```shell
source /opt/ros/humble/setup.bash
colcon build
source install/setup.bsah
```