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

Now that you have four terminals running all the above you are a step to almost done. You need a further configuration and Baxter is ready to accept new clients.

**Align camera with robot**  
As already mentioned, you need to tune the position of the camera to be relative to Baxter's position so that Baxter can get relative transform from the camera to itself. This is straightforward.

As a result of running the above four launch files, you should have a window open that looks like this:  
![Camera Calibrator](https://cloud.githubusercontent.com/assets/6514550/23853509/df049c32-07e4-11e7-8606-1d8baddb8c22.png)

> **PRO TIP:** Sliders are tricky! You may not get acurracy by dragging the slider point back and forward. But here is the Pro Tip. If you don't "drag" the point but instead you do "mouse click" on the left of the point, you just to a decrement by 1 (i.e accuracy) and if you do "mouse click" on the right of the point, you get increment by 1. Mouse click on the slider line **not** on the slider point.

If you tune the sliders of this window, you should see, Rviz also changing. A good suggestion here is to have Rviz side by side with this camera calibrator window. Now, your goal is to align the Point Cloud image to be exactly above the Robot Model. 

Another suggestion is to manually move one of the Baxter's hands to touch the table so you have a sense of the height when adjusting the position.

![Point Cloud and Robot Model](https://cloud.githubusercontent.com/assets/6514550/23853838/5c5e1d2e-07e6-11e7-81a0-ad50e3de8323.png)

![Adjusting the PointCloud to Robot Model](https://cloud.githubusercontent.com/assets/6514550/23853839/5c6f3ba4-07e6-11e7-9e9e-c18c01700499.png)

As you can see from the above picture, the PointCloud is almost above the Robot's Model hand. PointCloud reveals Baxter's two hand. Placing Baxter's one hand on the table, makes easier to align the `z` axis since we know that Baxter's hand should "touch" the table.

> **PRO TIP:** Make the changes as you wish to align the camera with the robot, saving of your changes is done every time you do a change to a slider. So you have a "auto-save" mecahnism behind, and you don't have to worry about saving or writing down the configuration! You will be able to reload the exact configuration from file you have just done in the future. The only error you will get is the position of the camera's tripod, if you manage to have this fixed as well and not changing then loading your previous configuration from file will require no extra effort from your side!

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
