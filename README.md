# Velma Robot Manipulation Projects

This repository contains two manipulation tasks implemented for the **Velma robot** using **ROS and Gazebo**.
The projects were developed as part of the **STERO (Robot Control Systems)** course.

The goal of the projects was to design control programs that allow the robot to interact with objects in its environment using motion planning and manipulation algorithms.


# Projects

## 1. Pick and Place

The robot grasps an object (jar) from one table and places it on another table.

### Features

* motion planning using a trajectory planner
* grasping using the robot gripper
* object position obtained from Gazebo
* collision avoidance using **Octomap**
* implemented as a **finite state machine**

### Main files

```
pickup_laydown.py
my_pickup_laydown.py
create_octomap.py
new_octmap.bt
```

`pickup_laydown.py`
Final working implementation.

`my_pickup_laydown.py`
Experimental version attempting to include inverse kinematics.


## 2. Cabinet Door Opening

The robot opens a cabinet door in simulation.

The cabinet handle is fragile, so the motion must be carefully planned to avoid breaking it.

### Features

* grasping the cabinet handle
* partial and full door opening
* motion planning with planner
* simulation in Gazebo

### Main files

```
open_door.py
open_door2.py
cabinet.world
cabinet_octomap.bt
```

`open_door.py`
Reliable implementation.

`open_door2.py`
Experimental version allowing more flexible cabinet placement.


# Technologies

* ROS
* Gazebo
* Velma robot platform
* Octomap
* motion planning
* inverse kinematics


# Running the Simulation

Start required ROS components:

```
rosrun velma_common reset_shm_comm.py
roslaunch manipulation velma_system.launch
roslaunch velma_ros_plugin velma_planner.launch
rosrun rcprg_ros_utils run_rviz.sh
roslaunch rcprg_gazebo_utils gazebo_client.launch
```

Start Octomap server:

```
roslaunch velma_common octomap_offline_server.launch \
octomap_file:=manipulation/data/new_octmap.bt
```

Initialize the robot:

```
rosrun velma_task_cs_ros_interface initialize_robot.py
```

Run the manipulation script:

```
cd manipulation/scripts
python pickup_laydown.py
```
