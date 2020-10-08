# LSD-SLAM: ROS Kinetic - Ubuntu Xenial
We are implementing **LSD-SLAM** using **ROS Kinetic** and **Ubuntu 16.04** (xenial). It has been tested on original Ubuntu xenial or on Docker with Ubuntu xenial image.

#### More Information: 
- Laboratory: [http://vision.in.tum.de/lsdslam](http://vision.in.tum.de/lsdslam).
- Original code: [LSD-SLAM](https://github.com/tum-vision/lsd_slam)

## Pre-Request
1. [Ubuntu Xenial](http://releases.ubuntu.com/16.04/)
2. [ROS Kinetic](http://wiki.ros.org/kinetic)

## How to Setup
#### 1. ROS Kinetic Installation and Setup

Setup your computer to accept software from packages.ros.org
> $ `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

- When install on Docker of Ubuntu 16.04, use below and without "sudo" for all following steps
> $ `sh -c 'echo "deb http://packages.ros.org/ros/ubuntu xenial main" > /etc/apt/sources.list.d/ros-latest.list'`

Setup your keys
> $ `sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`

Update your debian package
> $ `sudo apt-get update`

Install ros-library package (full)
> $ `sudo apt-get install ros-kinetic-desktop-full`

Install rosdep and other dependencies
> $ `sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential`

Initialize rosdep and update
> $ `sudo rosdep init`

> $ `rosdep update`

Setup environment
> $ `echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`

> $ `source ~/.bashrc`

#### 2. LSD-SLAM
Install and setup dependencies
> $ `sudo apt install libsuitesparse-dev libqglviewer-dev-qt4 ros-kinetic-libg2o  ros-kinetic-opencv3`

> $ `sudo ln -s /usr/lib/x86_64-linux-gnu/libQGLViewer-qt4.so /usr/lib/x86_64-linux-gnu/libQGLViewer.so`

Create directory, clone and build LSD-SLAM
> $ `mkdir -p ros_kinetic_ws/src`

> $ `cd ros_kinetic_ws/src`

> $ `git clone https://github.com/kareotoko/lsd_slam.git lsd_slam`

> $ `cd ..`

> $ `catkin_make`

#### 3. Usage on Dataset LSD-SLAM
Setup environment
> `source ~/ros_kinetic_ws/devel/setup.bash`

Open in four separated terminals:
> $ `roscore`

> $ `rosrun lsd_slam_viewer viewer`

> $ `rosrun lsd_slam_core live_slam image:=/image_raw camera_info:=/camera_info`

> $ `rosbag play LSD_room.bag`
