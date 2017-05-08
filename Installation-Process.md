This section describes what you need to install so you can have the project running on Baxter or the Gazebo simulator.

**Note:** This project assumes you are using ROS Indigo and Ubuntu 14.04 LTS.

1 Prerequisites
================

The project requires some libraries and software to be installed so that it can execute successfully. In this section you will find all those libraries that you need to install.

1.1 Basic Installation
------------------
- Install [ROS Indigo](http://wiki.ros.org/indigo/Installation)
- Install [Baxter SDK](http://sdk.rethinkrobotics.com/wiki/Workstation_Setup)
- Install Openni2
```
sudo apt-get install ros-indigo-openni2-launch
sudo apt-get install ros-indigo-openni2-camera
```

1.2 Installation of `cob_people_perception`
---------------------------------------
- Install [`cob_people_perception`](https://github.com/ipa-rmb/cob_people_perception) and [`cob_perception_common`](https://github.com/ipa-rmb/cob_perception_common) library:
```
cd ~/ros_ws/src

git clone git@github.com:ipa-rmb/cob_people_perception.git
cd cob_people_perception
rosdep install -r --from-paths .

cd ~/ros_ws/src

git clone git@github.com:ipa-rmb/cob_perception_common.git
cd cob_perception_common
rosdep install -r --from-paths .

cd ~/ros_ws
catkin_make
```

**Important `cob_people_perception` modification**  
`cob_people_perception` project provides a pacakage called `cob_openni2_tracker` which as the name implies, allows us to have a skeleton tracker. However, if we need to get `tf`s broadcasted we need to make an alteration to the `.yaml` file of the pacakge.

Edit the file `cob_people_perception/cob_openni2_tracker/launch/body_tracker_params.yaml` and find the line with the parameter named `drawFrames`. This parameter will be set to false by default but we need to set it to true. So go ahead and change it to `true`. This will allow the `cob_openni2_tracker` to publish the body parts as `tf`s.

**Error when running cob_openni2_tracker**   
If you get the error `Get data for NiTE failed` then something is wrong with the NiTE2.

To resolve do the following:  
`ls -all ~/.ros/`

If the link of NiTE2 is not similar to the following:    
`NiTE2 -> /home/your_username/ros_ws/src/cob_people_perception/libnite2/common/lib/NiTE2/`

Then delete this file by running `rm -r ~/.ros/NiTE2` and rerun `catkin_make` in ros_ws directory.

1.3 Installation of OpenCV
--------------------------
- Install [`cv_bridge`](http://wiki.ros.org/cv_bridge) and [`vision_opencv`](http://wiki.ros.org/vision_opencv) required for the perception part of the project:
```
sudo apt-get install ros-indigo-cv-bridge
sudo apt-get install ros-indigo-vision-opencv
```
- Install `imutils`
```
sudo pip install imutils
```

1.4 "MoveIt!" Installation
---------------------------------------
Follow the official guide by Rethink Robotics to install MoveIt! The page is available [here](http://sdk.rethinkrobotics.com/wiki/MoveIt_Tutorial#Installation.2FPrerequisites).

You just need to clone `moveit_robots` to your `ros_ws` directory and install the `ros-indigo-moveit-full`. All the instructions on how to install and having Moveit! running on Baxter is available [here](http://sdk.rethinkrobotics.com/wiki/MoveIt_Tutorial#Installation.2FPrerequisites)

1.5 ar_track_alvar Installation
---------------------------------------
Based on this [page](http://wiki.ros.org/ar_track_alvar), install the `ar_track_alvar` library:
```
sudo apt-get install ros-indigo-ar-track-alvar
```

2 Install the Project
=======================

Now that you have installed all required libraries you need to install the actual project.

2.1 Clone the project
---------------------
In `ros_ws/src` clone this project:
```
git clone git@github.com:papallas/baxter_cashier.git
```

2.2 Building the project
------------------------
In `ros_ws` run `catkin_make`. This is an important step to ensure that the service messages are compiled and prepared for the roslaunch.

3 Install modified last year project
====================================
It is necessary to clone and install last year's project using the forked repository created which includes also the integration code.

To do so, please open the repository by clicking [here](https://github.com/papallas/baxter_shopkeeper) and follow the installation instructions from this repository.