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
