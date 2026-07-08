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