# 1. Dockerfile
`FROM ubuntu:16.04`

`RUN apt-get update`

`RUN sh -c 'echo "deb http://packages.ros.org/ros/ubuntu xenial -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

`RUN apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`

`RUN apt-get update && apt-get install -y ros-kinetic-desktop-full`

`RUN apt-get install -y apt-utils python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential`

`RUN apt-get update && apt-get install -y x11-apps`

`RUN useradd -md /home/cellid -s /bin/sh cellid`

`RUN passwd -u -d cellid`

`RUN usermod -aG sudo cellid`

# 2. Build an image
`docker build -t lsdslam-tes`

# 3. Run a container
`docker run -it -e DISPLAY=host.docker.internal:0 --net host -v /tmp/.X11-unix:/tmp/.X11-unix:rw --privileged -v /Users/higgs/.Xauthority:/home/cellid/.Xauthority lsdslam-tes`

# 4. Install lsd slam
`sudo rosdep init`

`rosdep update`

`sudo chown -R cellid:cellid /home/cellid`

`echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`

- Install and setup dependencies

`sudo apt install -y libsuitesparse-dev libqglviewer-dev-qt4 ros-kinetic-libg2o ros-kinetic-opencv3`

`sudo ln -s /usr/lib/x86_64-linux-gnu/libQGLViewer-qt4.so /usr/lib/x86_64-linux-gnu/libQGLViewer.so`

- Create directory, clone and build LSD-SLAM

`mkdir -p ros_kinetic_ws/src`

`cd ros_kinetic_ws/src`

`git clone https://github.com/kareotoko/lsd_slam.git lsd_slam`

`cd ..`

`catkin_make`

- Download sample dataset `LSD_room.bag`

`curl http://vmcremers8.informatik.tu-muenchen.de/lsd/LSD_room.bag.zip  -O -J -L`

- Unzip 

`unzip LSD_room.bag.zip`

- install mesa and xserver

`apt-get install -y mesa-utils xserver-xorg-video-all`

- start Xquartz

- run command: 

xhost + ${hostname} && export HOSTNAME=`hostname`

# 5. Usage on Dataset LSD-SLAM
### Prepare three additional terminal, on each:
`docker exec -it -e DISPLAY=host.docker.internal:0 <container> bash`

`su - cellid`

`bash`

`cd ros_kinetic_ws`

- Setup environment
> `source ~/ros_kinetic_ws/devel/setup.bash`

- Four separated terminals:
> $ `roscore`

> $ `rosrun lsd_slam_viewer viewer`

> $ `rosrun lsd_slam_core live_slam image:=/image_raw camera_info:=/camera_info`

> $ `rosbag play LSD_room.bag`