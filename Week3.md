# MDK: Advanced Features

### Quick Links
* [Introduction](#introduction)
  * [Gazebo and ROS Bridge](#gazebo-and-ros-bridge)
  * [Roslaunch file structure in MDK](#roslaunch-file-structure-in-MDK)

## Introduction

Here you will learn some of the more advanced features of the MDK that will help you in development of your biomimetic project.
You can use treat page as an updating **FAQ**, as not every team will need to learn every topic on this page.

### Gazebo and ROS bridge
So far, we have covered how to control MiRo in the simulation using the MDK interface.
You might also remember from COM1005 and COM2009 how to manipulate other objects via the Gazebo GUI.
However, in some scenarios it may be required to control other objects in the environment programmatically, for example in order to implement dynamic objects.
In such cases, it is useful to launch Gazebo with a running **ROS Bridge**. The ROS Bridge in Gazebo is part of the API that lets the user control the simulator directly through ROS topics, as seen on the screenshot below.

<p align="center">
  <img src="figures/adv/gz_ros_bridge.png" >
</p>

There are two methods to start Gazebo with an exposed ROS bridge:

1. By modifying `./launch_sim.sh`  
  The default way to start the simulator in the MDK is to use the `./launch_sim.sh` command (or its short-hand version `miro_sim`). If you open BASH for it  script in a text editor, the last line should look like this:
  ```bash
    gazebo worlds/$WORLD.world $@
  ```
  Here, Gazebo is called as a stand-alone application and it loads one of the worlds in the `mdk/sim/worlds` folder.
  In order to enable ROS Bridge, that lines needs to be modified to start with `rosrun` like so:
  ```bash
  rosrun gazebo_ros gazebo --verbose worlds/$WORLD.world $@
  ```
  Here, `--verbose` is an optional flag that tells Gazebo to output more information, which can be useful for debugging. A you can download the modified version of the file [here](https://gist.github.com/AlexandrLucas/703831843f9b46edc2e2032bcd08651f). It is useful to keep both versions of the file, and run ROS Bridge only when required, as it does incur some overhead.
2. By using `roslaunch`  
  The `COM3528_examples` code repo contains an example launch file, called `sim_move_ball.launch`, that launches Gazebo with ROS bridge enabled and runs a sample script, called `ball_mover.py` that moves the blue ball in the arena in an oscillating motion.
  You can update your examples repo by doing a `git pull` to have all the latest codes, and doing a `catkin build` afterwards. Then, you can launch all the required processes with a one-liner:
  ```bash
  roslaunch com3528_examples sim_move_ball.launch
  ```
  (no more `roscore` and `miro_sim`, yay!)

### Roslaunch file structure in MDK
It is useful to have a look at a typical launch file in more detail, as there are some parameters that haven't been covered in COM2009.
The following are snippets from `sim_move_ball.launch`.
1. Since some of the assets in MDK live in their own dedicated folder, it is necessary to inform ROS where those assets are. One of the easiest ways of doing this is to set up the paths as environment variables inside the launch file:
```xml
<!-- Add custom Gazebo paths -->
<env name="GAZEBO_MODEL_PATH"
    value="$(find com3528_examples)/models:$(optenv MIRO_DIR_MDK)/sim/models:$(optenv GAZEBO_MODEL_PATH)" />
<env name="GAZEBO_RESOURCE_PATH"
    value="$(optenv MIRO_DIR_MDK)/sim:$(optenv GAZEBO_RESOURCE_PATH)" />
<env name="GAZEBO_PLUGIN_PATH"
    value="$(optenv MIRO_DIR_MDK)/bin/${MIRO_SYSTEM}:$(optenv GAZEBO_PLUGIN_PATH)" />
```
2. In order to tell Gazebo which world to load, a special argument needs to be set that would find the world file by its name in the dedicated `worlds` folder:
```xml
<!-- Specify which .world file to load -->
<arg name="world" default="$(optenv MIRO_DIR_MDK)/sim/worlds/miro.world"/>
```
3. The rest should be familiar, but it is important to note that here the Gazebo server and the Gazebo GUI client are loaded separately; such setup provides more flexibility and robustness.
>**Note:** *All the Gazebo topics in such setup are prefixed with a _namespace_ that can be set manually.*

```xml
<!-- Set the name for Gazebo -->
<arg name="gazebo_ns" default="gazebo_server" doc="Gazebo namespace, typically 'gazebo' or 'gazebo_server'" />
<!-- start Gazebo server with exposed ROS interface-->
<node name="$(arg gazebo_ns)"
    pkg="gazebo_ros"
    type="gzserver"
    respawn="false"
    required="true"
    args="--physics ode --verbose $(arg world)"
/>
<!-- Start Gazebo client -->
<node name="gazebo_gui"
    pkg="gazebo_ros"
    type="gzclient"
    respawn="true"
/>
```

=====

<p align="center">
  <strong>Navigating This Wiki:</strong><br />
  <a href="Week2">← Week 2: Working with the Real MiRos </a> |
</p>
