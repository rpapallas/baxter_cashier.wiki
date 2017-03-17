Image calibration is a very important step of the project. The problem we are trying to solve here is the following:

> Baxter and the RGB-D camera are not close to each other, this because RGB-D camera needs to be placed away from Baxter to have full view of the human so it can do the skeleton tracking. Since Baxter has a table in front of him, we can't place the camera or mount the camera on Baxter. Therefore the camera will be mounted on a tripod and placed somewhere so that it can have full view of the scene.
> The Skeleton Tracker however, will publish tf from the positioning of the camera, and hence Baxter will not be able to use those poses to do the manipulation since there will not be relative to Baxter position. With this tool developed, we are trying to align or if you wish calibrate the two.

Here I would like to acknowledge [Muhannad](https://github.com/OMARI1988) from University of Leeds. The core idea behind this solution was introduced by Muhannad, I forked his solution and I have changed it to meet the requirements of the project, added an auto-save and load from file functionality and converted the code into a class.

If you run `rosrun baxter_cashier_perception camera_calibrator` you will see the following window:

![Camera Calibrator](https://cloud.githubusercontent.com/assets/6514550/23853509/df049c32-07e4-11e7-8606-1d8baddb8c22.png)

Having RVIZ running will also be helpful. You need to change the fix frame from the RVIZ window to `base` if not already set and add a PointCloud2 that has its topic set to `camera_depth_optical_frame`.

> **PRO TIP:** Sliders are tricky! You may not get acurracy by dragging the slider point back and forward. But here is the Pro Tip. If you don't "drag" the point but instead you do "mouse click" on the left of the point, you just to a decrement by 1 (i.e accuracy) and if you do "mouse click" on the right of the point, you get increment by 1. Mouse click on the slider line **not** on the slider point.

If you tune the sliders of this window now, you should see, Rviz also changing. A good suggestion here is to have Rviz side by side with this camera calibrator window. Now, your goal is to align the Point Cloud image to be exactly above the Robot Model. 

Another suggestion is to manually move one of the Baxter's hands to touch the table so you have a sense of the height of the table when adjusting the position.

![Point Cloud and Robot Model](https://cloud.githubusercontent.com/assets/6514550/23853838/5c5e1d2e-07e6-11e7-81a0-ad50e3de8323.png)

![Adjusting the PointCloud to Robot Model](https://cloud.githubusercontent.com/assets/6514550/23853839/5c6f3ba4-07e6-11e7-9e9e-c18c01700499.png)

As you can see from the above picture, the PointCloud is almost above the Robot's Model hand. PointCloud reveals Baxter's two hand. Placing Baxter's one hand on the table, makes easier to align the `z` axis since we know that Baxter's hand should "touch" the table.

> **PRO TIP:** Make the changes as you wish to align the camera with the robot, saving of your changes is done every time you do a change to a slider. So you have a "auto-save" mechanism behind, and you don't have to worry about saving or writing down the configuration! You will be able to reload the exact configuration from file you have just done in the future. The only error you will get is the position of the camera's tripod, if you manage to have this fixed as well and not changing then loading your previous configuration from file will require no extra effort from your side!

Now, what happens is that this script will publish a tf that links the tf published by the camera to Baxter's base. Hence asking for tf from Baxter's base will give you the pose of the camera but relative to Baxter's base which is the goal target.

The skeleton tracker I use in this project, is called `cob_openni2_tracker`, and the tf structure looks like this:  
Parent: `/camera_depth_optical_frame`  
Childs: `/cob_body_tracker/user_1/left_hand`  

Therefore now with this script we can also have:  
Parent: `/base`  
Childs: `/cob_body_tracker/user_1/left_hand`  