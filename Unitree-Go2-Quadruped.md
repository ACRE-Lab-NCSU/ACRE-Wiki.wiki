For general information about the Unitree Go2, please view these resources
- **[Go2 SDK Development Guide](https://support.unitree.com/home/en/developer)**
- **[Unitree Github](https://github.com/unitreerobotics)**

## Connecting to the Go2
#### Overview
For more details visit the following sections of the Unitree Docs:
- [Quick start Guide](https://support.unitree.com/home/en/developer/Quick_start)
- [Expansion Doc Config](https://support.unitree.com/home/en/developer/module_update)

#### Go2 Networking Configuration
1. Connect to the Go2 via an Ethernet cable
2. Change the **IPv4** address of your Ethernet port to ```192.168.123.99```
3. Test your connection to the Go2 using ping:
```shell
ping 192.168.123.161  # For the the Go2's onboard computer
ping 192.168.123.18   # For the Go2's NVIDIA Jetson Orin
ping 192.168.123.20   # For the Livox mid 360 LiDAR
```
#### Connecting via ssh
Once connection is established run the following command to ssh into the Go2:
```shell
ssh unitree@192.168.123.161 # For the the Go2's onboard computer (password = 123)
ssh unitree@192.168.123.18 # For the Go2's NVIDIA Jetson Orin (password = 123)
```

#### Connecting a Display
1. Connect the Go2 to a monitor using a USB-c to HDMI adampter
2. Use the following credentials to sign into the Go2's NVIDIA Jetson Orin
```shell
user name: unitree
password: 123
```

## SLAM Stack
#### Overview
Our SLAM stack uses the following libraries:
- [GLIM](https://github.com/koide3/glim)
- [Unitree ROS2](https://github.com/unitreerobotics/unitree_ros2)
- [Livox ROS2 Driver](https://prbonn.github.io/rko_lio/pages/ros.html)
- [Realsense ROS](https://github.com/realsenseai/realsense-ros)

The following resources are helpful for understanding the sensors and how they interact with the Unitree SDK:
- [LiDAR Service Interface](https://support.unitree.com/home/en/developer/LiDAR_service)
- [SLAM and Nav Services](https://support.unitree.com/home/en/developer/SLAM%20and%20Navigation_service)

#### Go2 Mid360 LiDAR Config
Using the Mid360 LiDAR requires configuration before it can be used.
1. Connect to the Go2 via Ethernet and disable obstacle avoidance using the controller
2. Follow the steps in [Go2 Networking Configuration](go2-networking-configuration) and connect to the NVIDIA Orin using ssh
> [!WARNING]
> When connecting to the NVIDIA Orin, you will be prompted to select a ROS2 version. Sourcing a ROS2 version will conflict with the SLAM packages used by the Go2. Hit the **ENTER** key to skip this.
3. Check that the data reception and transmission buffer sizes are set correctly:
```shell
cat /etc/sysctl.conf | grep -E "rmem_max|wmem_max"
# The values should be set to
# net.core.rmem_max=52428800
# net.core.wmem_max=52428800
```
If these values are not set run the following commands:
```shell
sudo su
echo "net.core.rmem_max=52428800" >> /etc/sysctl.conf
echo "net.core.wmem_max=52428800" >> /etc/sysctl.conf
sysctl -p
```

4. Give permission to execute the needed binaries
```shell
sudo chmod 777 -R /unitree/module/unitree_slam
```
5. Check the SLAM configuration files
```shell
cat /unitree/module/unitree_slam/config/slam_interfaces_server_config/param.yaml
```
The settings under the Go2 section should match our Go2's configuration. The most important settings to check are:
```yaml
lidar_type: "mid360"
lidar_ysn: "..." # This value can be found by scanning the left QR code on the LiDAR
lidar_ip: "192.168.123.20"
```

```shell
cat /unitree/module/unitree_slam/config/gridmap_config/config.yaml
```
check that ```T_Dog2lidar``` is set to the following value
```yaml
T_Dog2lidar: [0.0, 0.0, 0.0, 0.0, 0.226, 0.0]
```
6. To activate the Mid360 LiDAR driver, run:
```shell
cd /unitree/module/unitree_slam/bin
./mid360_driver # & to run it in the background
# If you encounter a segfault, try running:
# LD_LIBRARY_PATH=/opt/unitree_robotics/lib:$LD_LIBRARY_PATH ./mid360_driver
``` 
7. To activate the SLAM service, run:
```shell
cd /unitree/module/unitree_slam/bin
./unitree_slam # & to run it in the background
# If you encounter a segfault, try running:
# LD_LIBRARY_PATH=/opt/unitree_robotics/lib:$LD_LIBRARY_PATH ./unitree_slam
```

#### Installation
1. Install the [acre_slam]() package
2. Build and run the Docker container:
```shell
docker build --build-arg CUDA=true -t acre_slam . # Use CUDA=false if you don't want to use the gpu
./run.bash
```

#### ROS2 Network Configuration
Ensure that you have already followed the steps in [Go2 Networking Configuration](go2-networking-configuration)
1. Run ```ifconfig``` in a terminal and copy the name of the **Network Interface** connected to the Go2
2. In ```unitree_setup.bash``` set ```NetworkInterface name="your_interface_name"```
3. Run ```source ./unitree_setup.bash```
4. Run ```ros2 topic list``` to test your installation
5. You can turn off the Go2s onboard LiDAR with the following commands:
```shell
# Turn the LiDAR off
ros2 topic pub /utlidar/switch std_msgs/msg/String "data: 'OFF'" --once

# Turn it back on
ros2 topic pub /utlidar/switch std_msgs/msg/String "data: 'ON'" --once
```

#### Running GLIM SLAM
- Run the following command:
```shell
ros2 run glim_ros glim_rosnode --ros-args -p config_path:=/workspace/src/acre_slam/config/glim
```

