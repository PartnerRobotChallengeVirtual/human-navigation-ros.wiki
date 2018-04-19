# Launch Files

## sample.launch

In this sample, the robot generates example guidance messages according to received task_info from the moderator.  

```
$ roslaunch human_navigation sample.launch
```
You can control and move the robot with a keyboard by starting this tool instead of the robot controller.  
Basic key commands for controlling the robot are as follows:

<table>
<tr><th></th>                  <th> Key </th><th> Description </th></tr>
<tr><td rowspan=3>Move</td>    <td> Arrow Keys </td><td> Move HSR </td></tr>
<tr>                           <td> s </td><td> Stop HSR </td></tr>
<tr>                           <td> q/z </td><td> Increase/Decrease Moving Speed </td></tr>
<tr><td rowspan=8>Move Arm</td><td> y </td><td> Move Arm Up </td></tr>
<tr>                           <td> h </td><td> Stop Arm </td></tr>
<tr>                           <td> n </td><td> Move Arm Down </td></tr>
<tr>                           <td> a </td><td> Rotate Arm - Vertical </td></tr>
<tr>                           <td> b </td><td> Rotate Arm - Upward </td></tr>
<tr>                           <td> c </td><td> Rotate Arm - Horizontal </td></tr>
<tr>                           <td> d </td><td> Rotate Arm - Downward </td></tr>
<tr>                           <td> g </td><td> Grasp/Open hand </td></tr>
<tr><td rowspan=1>Message</td> <td> 9 </td><td> Send Message "Give_up" </td></tr>
</table>


### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- human_navigation_sample


## sample_with_rviz.launch

In this launch, rviz is run in addition to the ROS nodes in sample.launch.
You can use this launch file to visualize internal information of the robot.

```
$ roslaunch human_navigation sample_with_rviz.launch  
```

### ROS Node List

The launch file include following ROS nodes.

- rosbridge_server
- sigverse_ros_bridge
- human_navigation_sample
- rviz
