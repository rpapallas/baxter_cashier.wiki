To run the project requires multiple services and external nodes to be running. Here you will find exactly what services and nodes you need to run. Please node that the order is important.

Prerequisites
-------------
* You are on a computer that is connected physically with Baxter Robot.
* You have ASUS Xtion Pro Live camera connected to a USB2 port on this computer and mounted on a tripod looking to the customers and at least one of the Baxter's hand.

How to run
-----------
**Starting the terminals required**  
Start five terminal windows or tabs. For each terminal window, navigate to `~/ros_ws` and run `. baxter.sh` to enter to Baxter's environment. Verify the success of this step by inspecting the terminal username and should now have `[baxter - http://xx.x.x.xxx]` or something similar.

Now for each bullet point below, run the command in one of the five terminals you have launched already.

1. `roslaunch baxter_cashier_perception camera_driver.launch`  
This will launch the camera's driver in ROS.
2. `roslaunch baxter_cashier_perception body_tracker.launch`  
This will launch the project's service that tracks the skeleton of customers and respond to requests for the pose of the user in scene.
3. `roslaunch baxter_cashier_manipulation moveit.launch`  
This is to launch the joint trajectory action server as well as to load Rviz with MoveIt plugin and PointCloud2 added to it. 
4. `rosrun baxter_cashier_perception camera_calibration.py -l`  
This will run the camera calibrator note that will pop up a window for you to align the position of the camera relative to the robot. Don't worry about this for now, just run it.   
**Note: ** the `-l` stands for "loading from file" and is for loading settings/configuration from a file you have already saved if this is your first time running the script you can run the script without the `-l` flag. You will be prompt to enter a file name though to save this new session's configuration. Give a nice name that describes an environment you wish to identify next time (e.g "Robotics Lab" or "Long Room") this will make easier for you to load configuration in the future and you should not have to do all the hard work again and again.
5. `roslaunch baxter_cashier_manipulation cashier.launch`
This will launch rviz and will run the basic script to start the demo on Baxter. Rviz starts for you preloaded with PointCloud2 and default fixed frame so that you can align the camera with the Baxter position. (More information see below)

To run the cashier demo only, use: `rosrun baxter_cashier_manipulation cashier.py` and to run the entire demo including last year's project, ensure that you have cloned the modified version of last year's project from [here](https://github.com/papallas/baxter_shopkeeper) in `~/ros_ws` and then run `roslaunch manipulation shopkeeper_nk.launch` (Instructions on how to run this specific shopkeeper demo is included in the forked repository).

Now that you have four terminals running all the above you are a step to almost done. You need a further configuration and Baxter is ready to accept new clients.

**Camera Calibration:**  
You need to align the camera with the robot now. This will allow Baxter to get relative tf poses of the human skeleton from the RGB-D camera. The camera may be placed far away from Baxter, and hence we have to align these two to allow Baxter getting relative poses from the camera. Instructions on how to do this, are available [[here|Camera Calibration]]

Optional tasks (not part of the demo)
=====================================
Here are some useful run tasks you may want to run if you are debugging. Is not part of the demo above and you don't need them if you just want to run the demo.

(Optional) Run just the Skeleton Tracker
--------------------------------------------
To run the skeleton tracker individually, here are the steps required (in separate terminal windows):
```
roslaunch openni2_launch openni2.launch depth_registration:=true
roslaunch cob_openni2_tracker body_tracker_nodelet.launch
rosrun rviz rviz
```
In Rviz now, set the `fixed_frame` to `camera_link`. Now add a `tf`. If you move in front of the camera sensor you should be able to see tf shown in space for each skeleton part.

Note how the `tf` are published: 
- Parent: `/camera_depth_optical_frame`
- Child: `cob_body_tracker/user_1/left_hand`
- Child: `cob_body_tracker/user_1/head`
- etc
