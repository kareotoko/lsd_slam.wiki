# LSD-SLAM on docker (Host:Mac)
--------------------
Contents:
1. Dockerfile
2. Host terminal
3. Container
--------------------
### Note: The problem that we are still encounter is forwarding GUI from docker container to the Mac Host. The reason perhaps is on OpenGL, everytime we run `glxgears` the FPS has strange number. 
--------------------

## Dockerfile

    ## Install main operating system
    FROM ubuntu:16.04
    
    ## Add the four main repositories
    RUN add-apt-repository main
    RUN add-apt-repository universe
    RUN add-apt-repository restricted
    RUN add-apt-repository multiverse
    
    ## Setup your sources.list
    RUN sh -c 'echo "deb http://packages.ros.org/ros/ubuntu xenial main" > /etc/apt/sources.list.d/ros-latest.list'
    
    ## Set up your keys
    RUN apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
    
    ## Update the system
    RUN apt-get update
    
    ## Install ROS Kinetic  Desktop-Full : (Recommended)
    RUN apt-get install -y ros-kinetic-desktop-full
    
    ## Install dependencies to building ROS
    RUN apt-get install -y apt-utils python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
    
    ## Initialize Rosdep
    RUN apt-get install -y python-rosdep
    RUN rosdep init ### Please run following command as a normal user : $ rosdep update
    
    ## Install prerequirement package for x11 / x- display server (Host: MacOS)
    RUN apt-get install -y x11-apps 
    
    ## Add username (example: Cellid)
    RUN useradd -md /home/cellid -s /bin/sh cellid
    RUN passwd -u -d cellid
    RUN usermod -aG sudo cellid
    
    ## Install dependencies for LSD-SLAM
    RUN apt install -y libsuitesparse-dev libqglviewer-dev-qt4 ros-kinetic-libg2o ros-kinetic-opencv3
    RUN ln -s /usr/lib/x86_64-linux-gnu/libQGLViewer-qt4.so /usr/lib/x86_64-linux-gnu/libQGLViewer.so
    
    ## Install additional packages including your favorit editor (ex: emacs)
    RUN apt-get install -y xauth xorg mesa-utils git sudo gnupg gnupg2 gnupg-utils xserver-xorg-video-all dbus-x11 x11-xserver-utils emacs curl
    
#### Copy above code and paste it on a new file named `Dockerfile`

## Host terminal (Mac)
 1. Build an image from `Dockerfile`
    * $`docker build -t lsd-slam-image`

 2. Install XQuartz
    * $`brew cask install xquartz`

 3. update PATH 
    * $`export PATH=$PATH:/opt/X11/bin:/usr/X11/bin`

 4. Setting up XQuartz
    - Launch XQuartz
    - Go to __Preferences__ > __Security__ > "__Allow connections from network clients__" is checked
    - Restart XQuartz, keep it alive.
      - NB: After restarting XQuartz, you can run `netstat -an | grep -F 6000` to find out that XQuartz has opened port 6000. This is actually how your docker container will be communicating with XQuartz on the host. 

## Usage
### Host
##### Everytime we want to run x11
 1. Make sure X11 is accepting connections from  host with $```xhost +localhost && export HOSTNAME=`hostname` ```
 2. Test it from your host (Mac) terminal with $`xeyes` $`glxgears`
 3. Test it from your container $`docker run -it --rm -e DISPLAY=host.docker.internal:0 --net host lsd-slam-image xeyes`, change `xeyes` to `glxgears` for second test.
 4. Run a container from built image $`docker run -it -e DISPLAY=host.docker.internal:0 --net host --name lsd-slam lsd-slam-image`
 5. Open three new terminal after step 7 of the following `Container` and run $`docker exec -it -e DISPLAY=host.docker.internal:0 lsd-slam bash`, keep it open and back to main terminal
### Container
 1. Sign in as a cellid username $`su - cellid`
 2. Open bash shell $`bash`
 3. Update rosdep $`rosdep update`
 4. Create ROS folder on ~ $`mkdir -p ros_kinetic_ws/src`
 5. Set up ROS environment 
    * $`echo “source /opt/ros/kinetic/setup.bash” >> ~/.bashrc`
    * $`source ~/.bashrc`
 6. Clone LSD-SLAM git $`git clone --recursive https://github.com/kareotoko/lsd_slam.git ~/ros_kinetic_ws/src`
 7. Do Cmake LSD-SLAM on folder ros_kinetic_ws $`cd ~/ros_kinetic_ws && catkin_make` 
    * Note: Up to this step had been uploaded on docker hub, pull it by : $`docker pull nurulcellid/lsd_slam:cmake`
 8. For Dataset ex. LSD_room.bag.zip, download and unzip $`curl http://vmcremers8.informatik.tu-muenchen.de/lsd/LSD_room.bag.zip -O -J -L && unzip LSD_room.bag.zip`
 9. Set up LSD-SLAM environment $`source ~/ros_kinetic_ws/devel/setup.bash`
10. Run roscore $`roscore`
11. On each of the three new terminal (step 5 of `Host` above) run :
    * $`rosrun lsd_slam_viewer viewer`
    * $`rosrun lsd_slam_core live_slam image:=/image_raw camera_info:=/camera_info`
    * $`rosbag play ~/LSD_room.bag`
