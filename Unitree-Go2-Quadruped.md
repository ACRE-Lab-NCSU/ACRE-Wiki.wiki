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
The Orin will prompt you to select a ros version. Hit the **ENTER** key to skip this.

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
- [Unitree ROS2](https://github.com/unitreerobotics/unitree_ros2)
- [Livox ROS2 Driver](https://prbonn.github.io/rko_lio/pages/ros.html)
- [Realsense ROS](https://github.com/realsenseai/realsense-ros)

The following resources are helpful for understanding the sensors and how they interact with the Unitree SDK:
- [LiDAR Service Interface](https://support.unitree.com/home/en/developer/LiDAR_service)
- [SLAM and Nav Services](https://support.unitree.com/home/en/developer/SLAM%20and%20Navigation_service) 

#### Installation
1. Install the [acre_slam]() package
2. Build and run the Docker container:
```shell
docker build -t acre_slam .
docker run -it --rm acre_slam
```

#### ROS2 Network Configuration
Ensure that you have already followed the steps in [Go2 Networking Configuration](go2-networking-configuration)
1. Run ```ifconfig``` in a terminal and copy the name of the **Network Interface** connected to the Go2
2. In ```unitree_setup.bash``` set ```NetworkInterface name="your_interface_name"```
3. Run ```source ./unitree_setup.bash```
4. Run ```ros2 topic list``` to test your installation

