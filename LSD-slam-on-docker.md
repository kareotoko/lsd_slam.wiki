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

`#RUN rosdep init`
`#RUN rosdep update`
`RUN mkdir -p ros_kinetic_ws/src`
`#RUN echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc`
`#RUN source ~/.bashrc`