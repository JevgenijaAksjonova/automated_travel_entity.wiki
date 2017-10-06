Welcome to the robotics wiki!


# DESIGN

Height of the layers:
from 1 to 2 = 6
from 2 to 3 = front: 7.5, back: 8.5  

# TIPS AND TRICKS

## Build
if you have build problems try to remove the build folder

## Remote connection
To connect remotely to the robot, you need to tell your computer that you wanna use the roscore on the remote computer
```bash
export ROS_MASTER_URI=http://ip.to.robot:11311
```
To check the connection, run some ros stuff on the robot and type
```bash
rostopic list
```
on the computer you are connecting from.

### Trouble shooting
If you have problems with rviz crashing when viewing remotely, a reboot of the computer might help

### Rviz
Set decay time on lidar to something like 100 to get the "map" visualized in rviz!