# ROS Messages

## Operate HSR
Operate a robot by subscribing and publishing several ROS topics.  
For details please see the following wiki.  
https://github.com/PartnerRobotChallengeVirtual/common-unity/wiki/RosTopics


## Messages from/to the moderator
Sending and receiving of event messages between the moderator and the robot are performed using original ROS messages (human_navigation/HumanNaviMsg).

```
[human_navigation/HumanNaviMsg]
string message
string detail
```

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/to_robot     | SIGVerse ⇒ | human_navigation/<br>HumanNaviMsg | Event message from<br> Robot to Avatar |
| 2 | /human_navigation/<br>message/to_moderator | ROS ⇒      | human_navigation/<br>HumanNaviMsg | Event message from<br> Avatar to Robot |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse

For details of event messages please see the following table.

|No | Event                | Direction   | message         | detail|
|:-:| ------------------- |:------:| --------------- | -------|
| 1 | Send Are_you_ready? | Moderator ⇒ | Are_you_ready? | (blank) |
| 2 | Send I_am_ready | Robot ⇒ | I_am_ready | (blank) |
| 3 | Request of guidance message | Moderator ⇒ | Guidance_request | (blank) |
| 4 | End of trial | Robot ⇒ | Task_finished | (blank) |
| 5 | Go to next trial | Moderator ⇒ | Go_to_next_trial | (blank) |
| 6 | Send Give_up | Robot ⇒ | Give_up | (blank) |
| 7 | Give up | Moderator ⇒ | Task_failed  | Give_up |
| 8 | Time is up | Moderator ⇒ | Task_failed | Time_is_up |
| 9 | Succeeded the task | Moderator ⇒ | Task_succeeded | (blank) |
| 10 | All tasks finished | Moderator ⇒ | Mission_complete | (blank) |

**Note:** Moderator ⇒: Moderator to Robot, Robot ⇒: Robot to Moderator

## Task information

The task information is sent from the moderator. The environment, objects to manipulate, and the destination to place the target object are included in the task information.

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/task_info     | SIGVerse ⇒ | human_navigation/<br>HumanNaviTaskInfo | Information needed to perform the task  |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse


```
[human_navigation/HumanNaviTaskInfo]
string environment_id
HumanNaviObjectInfo[] objects_info
HumanNaviObjectInfo target_object
geometry_msgs/Point destination
```
|No | Name       | Description |
|:-:| ---------- | ------------|
| 1 | environment_id | Environment ID (same as the environment name in Unity file) |
| 2 | target_object | Label and position of the target object |
| 3 | objects_info | Labels and positions of objects excepting the target object |
| 4 | destination | Center position of designated area to place the target object |

```
[human_navigation/HumanNaviObjectInfo]
string name
geometry_msgs/Point position
```

|No | Name                               | Description |
|:-:| ---------------------------------- | ------------|
| 1 | name | Label name of the object |
| 2 | destination | Position of the object in the ROS coordinate system |


## Guidance message

The natural language instructions are provided to the test subject by sending
The number of characters used in the instruction should not exceed 400.  
Although the size of characters in message board effect in Unity is automatically adjusted according the number of characters, please be careful the size of a text area in the message board effect if you send long sentences with a lot of large characters (i.e., capital letters).  
The robot can give instructions at any time.

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/guidance_message     | Robot ⇒ | human_navigation/<br>HumanNaviGuidanceMsg | Instruction statement and display target |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse

```
[human_navigation/HumanNaviGuidanceMsg]
string message
string display_type
```
|No | Name                               | Description |
|:-:| ---------------------------------- | ------------|
| 1 | message | Instruction statement by natural language |
| 2 | display_type | Target message boards to show the instruction statement for the test subject <br> **"All"** : instruction is shown above the robot and in the HMD of the test subject <br> **"RobotOnly"** : instruction is shown only above the robot <br> **"AvatarOnly"** : instruction is shown only in the HMD <br> **"None"** : instructions are provided to the test subject only verbally|

## Avatar pose

The robot can receive the pose of avatar.

```
[human_navigation/HumanNaviAvatarPose]
geometry_msgs/Pose head
geometry_msgs/Pose left_hand
geometry_msgs/Pose right_hand
```

|No | Name       | Description |
|:-:| ---------- | ------------|
| 1 | head | Environment ID (same as the environment name in Unity file) |
| 2 | target_object | Position and orientation of Avatar's head |
| 3 | left_hand | Position and orientation of Avatar's left hand |
| 4 | right_hand | Position and orientation of Avatar's right hand |
