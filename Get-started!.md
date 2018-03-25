# Table of contents
**[[ROS Cartesian Server|Get-started!#ros-cartesian-server]]**
- [[Writing an IK problem for your robot|Get-started!#writing-an-ik-problem-for-your-robot]]
- [[ROS API explained|Get-started!#ros-api-explained]]


**[[Programmatic API|Get-started!#programmatic-api]]**

# ROS Cartesian Server
The *ROS Cartesian Server* is the core of the CartesianInterface ROS API. It is a ROS node that serves
two purposes:
1) Loading and executing an instance (i.e. one specific implementation) of the *CartesianInterface* class
2) Exposing a full ROS interface through topics, services, and actions
## Running the ROS Cartesian Server
The ROS Cartesian Server is run by simply writing on the command line `rosrun cartesian_interface ros_server_node`. However, the Cartesian Server needs some information in order to run properly.
At the current time, the most convenient way of using it is from within the *XBotCore* environment.
If you have already integrated your robot with the XbotCore framework, then it means that you did
set the path to your **Xbot config file** by calling `set_xbot_config  /path/to/config_file` (you can 
get the path by calling `get_xbot_config`). It is now easy to integrate the Cartesian Server by following 
these steps:
1) open the XBot config file with any text editor
2) add a YAML node with name `CartesianInterface`
3) add a subnode with key `solver`; provide as a value the name of the CartesianInterface implementation that you want to load. The default choice is `OpenSot`.
4) add a subnode `problem_description` that will host:
   - a subnode `stack` whose value is a list of vectors of tasks, one for each priority level
   - a subnode `constraints` whose value is a list of constraints
   - the description of each task/constraint that is listed above

Further information on how to write a problem description is provided in the [following section](Get-started!#writing-an-ik-problem-for-your-robot). The resulting structure should be as in the following example:
```yaml
CartesianInterface:
  solver: "OpenSot"
  problem_description:
    stack:
      - ["LeftFoot", "RightFoot", "ComXY"]
      - ["LeftHand", "RightHand"]
      - ["Postural"]
    constraints: ["JointLimits", "VelocityLimits"]

    LeftFoot:
      type: "Cartesian"
      distal_link: "l_sole"
    
    RightFoot:
      type: "Cartesian"
      distal_link: "r_sole"

    ComXY:
      type: "Com"
      indices: [0, 1]
      
    Postural:
      type: "Postural"
      lambda: 0.01
    
    LeftHand:
      type: "Cartesian"
      distal_link: "LWrMot3"
      lambda: 0.1
    
    RightHand:
      type: "Cartesian"
      distal_link: "RWrMot3"
      lambda: 0.1
```
## Writing an IK problem for your robot
## ROS API explained

# Programmatic API