# ROTE: Radar and OpenStreetMap Aided Consistent Trajectory Estimation in Canopy-Occluded Environments

This repository contains the code and related resources of the paper Radar and OpenStreetMap Aided Consistent Trajectory Estimation in Canopy-Occluded Environments.

## System Structure
<div align="center">
  <p align="center"><img src=ROTE/resources/system_structure_hires.png alt="animated"  width="800"/></p>
</div>

## Result in KAIST 03 of MulRan dataset
<div align="center">
  <p align="center"><img src=ROTE/resources/kaist03_small.gif alt="animated"  width="800"/></p>
</div>

## Canopy-Occluded Environment and Result in campus
### sparse and dense canopy-occluded environments
<p align="center">
  <img src="ROTE/resources/starlake.png" alt="animated" width="400" style="margin-right:20px;"/>
  <img src="ROTE/resources/youyi_square.png" alt="animated" width="385"/>
</p>

### trajectory results with satellite map
<p align="center">
  <img src="ROTE/resources/starlake_traj.png" alt="animated" width="400" style="margin-right:20px;"/>
  <img src="ROTE/resources/youyi_square_traj.png" alt="animated" width="385"/>
</p>

## Dependencies
* `C++` >= 14, `OpenCV` >= 4.2.0, `OpenMP` >= 4.5, `CMake` >= 3.15.0, `Boost` >= 1.71
* [ROS](http://wiki.ros.org/ROS/Installation) (tested with Noetic)
  ```
  sudo apt-get install -y ros-noetic-navigation
  sudo apt-get install -y ros-noetic-robot-localization
  sudo apt-get install -y ros-noetic-robot-state-publisher
  ```
* [gtsam](https://gtsam.org/get_started/) (Georgia Tech Smoothing and Mapping library)
  ```
  sudo add-apt-repository ppa:borglab/gtsam-release-4.0
  sudo apt install libgtsam-dev libgtsam-unstable-dev
  ```
* eigen: ```sudo apt-get install libeigen3-dev```
* pcl: ```sudo apt-get install libpcl-dev```

## Compile

ROTE can be compiled by catkin_make. In Ubuntu 20.04, the compile step is relatively simple.
Clone this repository to your catkin workspace, e.g., ~/catkin_ws/src, then use the following commands to build ROTE:
```bin/bash
cd ~/catkin_ws/
catkin_make -j6
```

## Code
### The trajectory results, scripts and code will be made available 
