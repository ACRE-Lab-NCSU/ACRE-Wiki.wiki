For general information about the Unitree Go2, please view these resources
- **[Go2 SDK Development Guide](https://support.unitree.com/home/en/developer)**
- **[Unitree Github](https://github.com/unitreerobotics)**

## SLAM Stack
#### Installation
1. Install the [acre_slam]() package
2. Build and run the Docker container:
```shell
docker build -t acre_slam .
docker run -it --rm acre_slam
```

#### Unitree Ros2 Network Configuration
1. Connect to the Go2 via Ethernet.
2. Run ```ifconfig``` in a terminal and copy the name of your **Network Interface**
3. In ```unitree_setup.bash``` set ```NetworkInterface name="your_interface_name"```
4. Run ```source ./unitree_setup.bash```

