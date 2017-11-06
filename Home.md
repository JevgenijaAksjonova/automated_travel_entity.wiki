Welcome to the robotics wiki!

# Installation

## Keras
These instructions are for the ubuntu 14.04.
It assumes that you have run the setup script provided by the ras course

1. Check Numpy install dir.
```bash
python
```
```python
import numpy as np
np.__file__
```
if it says anything else than `'/usr/local/lib/python2.7/dist-packages/numpy/__init__.pyc'` you will need to remove that numpy directory ie
```bash
sudo rm -rf /some/other/dir/python.2.7/dist-packages/numpy
```
When that's done update numpy
```bash
sudo -H pip install numpy --upgrade
```
2. install six library
```bash
sudo -H pip install six --upgrade --target="/usr/lib/python2.7/dist-packages/"
```
3. install tensorflow
```bash
sudo -H pip install --upgrade https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-1.4.0-cp27-none-linux_x86_64.whl
```
4. install keras
```bash
sudo -H pip install keras
```

5. install h5py
To be able to load models from file
```bash
sudo apt install pyhon-h5py
```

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

## Rviz
Set decay time on lidar to something like 100 to get the "map" visualized in rviz!