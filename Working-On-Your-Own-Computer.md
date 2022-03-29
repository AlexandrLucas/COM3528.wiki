We have set up the WSL-ROS environment specifically for this COM3528 lab course to ensure that you have all the right packages and tools available to you.
Of course, this requires you to work on a University Managed Computer and - naturally - you may want to be able to work through this course material (and explore further) on your own device instead.
>**Note:** *Please be aware that you won't be able to connect to physical MiRos from your own computer due to network restrictions!*

### **[Update]** You can use the installer script available [here](https://github.com/tom-howard/tuos_robotics/tree/main/students), to automate the installation process that is described below (except VS Code).

## Quick Links

* [Native installation on Ubuntu 20.04](#native-installation-on-Ubuntu-20.04)
    * [Installing ROS and MDK on Ubuntu 20.04](#installing-ROS-and-MDK-on-Ubuntu-2004)
        * [Installing ROS](#installing-ROS)
        * [Installing MDK](#installing-MDK)
        * [Extras](#extras)
* [Installing on Windows using WSL](#installing-on-windows-using-wsl)
    * [Running Graphical Applications in WSL on Windows 10](#running-graphical-applications-in-wsl-on-windows-10)

## Native installation on Ubuntu 20.04
The first option you can go for is to install all the required packages natively on Ubuntu.
Detailed guidance on how to install Ubuntu 20.04 are out of scope of this guide, but some pointers are given below:
  * You can download the latest Ubuntu 20.04 image from the [official website](https://ubuntu.com/download/desktop).
  * You'll need to write that image on a 4GB+ USB flash drive, in order to convert it into a bootable installation drive. We recommend using the [Rufus](https://rufus.ie/en/) software for this purpose.
  * Boot from the USB flash drive and follow the installation instructions. Detailed explanations of all the options can be found on the web.
  * If you have an existing Windows installation, it is possible to preserve it by setting up a dual boot configuration. We recommend using **a separate hard drive** for this purpose, rather than trying to fiddle with partitions on a single hard drive.

### Installing ROS and MDK on Ubuntu 20.04
#### Installing ROS
Further steps below assume you are on Ubuntu 20.04 and are logged in into an account with *sudo* (super-user) privileges.  
Open the terminal and install the prerequisites
```bash
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install chrony ntpdate curl build-essential git
$ sudo ntpdate ntp.ubuntu.com
```
Add **ROS** repo and keys, and install **ROS** packages (make note of the long list - that is all one line):
```bash
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
$ curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
$ sudo apt update

$ sudo apt install ros-noetic-desktop-full ros-noetic-rqt-* ros-noetic-gazebo-* ros-noetic-joy ros-noetic-teleop-twist-joy ros-noetic-teleop-twist-keyboard ros-noetic-laser-proc ros-noetic-rgbd-launch ros-noetic-rosserial-arduino ros-noetic-amcl ros-noetic-map-server ros-noetic-move-base ros-noetic-rqt* ros-noetic-gmapping ros-noetic-navigation python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
```
Deploy, clean-up and reboot
```bash
$ sudo rosdep init
$ rosdep update
$ sudo apt upgrade
$ sudo apt autoremove
$ sudo apt autoclean
$ sudo reboot
```
Install catkin_tools and other MDK dependencies
```bash
$ sudo apt install python3-pip
Verify:
$ pip3 --version
pip 20.0.2 from /usr/lib/python3/dist-packages/pip (python 3.8)
$ sudo apt install python3-catkin-tools ffmpeg
$ sudo pip3 install apriltag
```
Now you should have the necessary packages in the ROS framework to install MDK.

#### Installing MDK
1. You can download the latest version of the MDK from CQR's official website via [this link](http://labs.consequentialrobotics.com/download.php?file=mdk_2-210921.tgz).
1. Move the archive from the Downloads folder to a location of your choice, e.g. `~/src` or `~/pkgs`. You can use the File Explorer (or *Files*, as it is properly called) to move files and create folders.
  >**Note:** *This will be the actual MDK location, since the `~/mdk` path you probably got used to by now is only a soft link to this folder created during installation. Be careful not to accidently delete this folder!*

1. Open a terminal window *inside the folder* with the MDK archive and run the following commands:
  ```bash
  $ tar -xvzf mdk_2-210921.tgz
  $ cd mdk-210921/bin/script
  $ ./install_mdk.sh
  ```
1. Close and re-open any terminal windows and compile the catkin workspace that you will be using for code development, as part of the MDK:
  ```bash
  $ cd ~/mdk/catkin_ws/
  $ catkin build
  ```
Now you can test your installation by launching Gazebo and Client GUI as described in [Week 1](#https://github.com/AlexandrLucas/COM3528/wiki/Week1).

#### Extras
##### VS Code
Based on the instructions from [here](https://linuxize.com/post/how-to-install-visual-studio-code-on-ubuntu-20-04/).

Update package index and install dependencies
```bash
$ sudo apt update
$ sudo apt install software-properties-common apt-transport-https wget
```
Import the Microsoft GPG key:
```bash
$ wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
```
Enable the Visual Studio Code repository:
```bash
$ sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
```
Install Visual Studio Code:
```bash
$ sudo apt install code
```
Once done, launch VS Code, trust the workspace and install the following extensions:
1. Python
1. Remote-SSH


## Installing on Windows using WSL

Refer to [the Windows Subsystem for Linux Documentation](https://docs.microsoft.com/en-us/windows/wsl/install) for instructions on how to install and use WSL on Windows 10 or 11.

Ubuntu 20.04 should be installed by default when you install WSL but if not, or if you want to create an additional WSL distribution then [see here](https://docs.microsoft.com/en-us/windows/wsl/install#change-the-default-linux-distribution-installed).

We'd also recommend installing [the Windows Terminal App](https://docs.microsoft.com/en-us/windows/terminal/install).

Launch your Ubuntu 20.04 distro and then follow [the steps outlined above](#installing-ROS-and-MDK-on-Ubuntu-2004) above.

Graphical Applications are only supported natively in WSL when running on Windows 11 so if you're running Windows 10, then you will need to follow the additional steps below to get GUI apps (such as Gazebo and RViz) working...

### Running Graphical Applications in WSL on Windows 10

First, you'll need to install the [VcXsrv Windows X Server](https://sourceforge.net/projects/vcxsrv/). You'll need to make sure you have this running before trying to launch any GUI applications from WSL (Gazebo simulations etc.) To make this easier, we've created [a configuration file](https://drive.google.com/file/d/19_ScBc8rVHwXTR2CRogwHArYqCc0ZAbD/view?usp=sharing). Download this file, save it on your desktop and double click it to launch an X Server on your machine with the appropriate configurations. Once launched, an icon should be visible in your notification tray in the bottom right-hand corner of the Windows Desktop:

<p align="center">
  <img src="figures/common/xlaunch_icon.png">
</p>

In Ubuntu, you'll need to then add the following lines to your `~/.bashrc`:

```bash
export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0
export LIBGL_ALWAYS_INDIRECT=1
export GAZEBO_IP=127.0.0.1
