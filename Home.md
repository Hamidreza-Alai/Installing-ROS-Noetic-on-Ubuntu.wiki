# Welcome to the Installing-ROS-Noetic-on-Ubuntu wiki!
## What is the purpose of this page?
This wiki is describing the steps required to install ROS Noetic on Ubuntu.

### Step 1: Install the ROS Noetic

See and follow the instructions in the link below to install the ROS Noetic:

http://wiki.ros.org/noetic/Installation/Ubuntu

### Step 2: Install Catkin (Branch Noetic)

1. Check if the CMake is installed or not:

   ```
   cmake --version
   ```

2. Check if the Python3 is installed or not:

   ```
   python3 --version
   ```

3. Install all other required dependencies:

   ```
   sudo apt-get install python3-catkin-pkg python3-empy python3-nose python3-setuptools libgtest-dev build-essential
   ```

4. Install the Catkin (default branch which is now Noetic):

   ```
   git clone https://github.com/ros/catkin.git
   ```

   or

   ```
   sudo apt-get install ros-noetic-catkin
   ```

### Step 3: Final Check:

Follow the steps below to check if the ROS is installed properly or not:

1. Check if ROS core works or not:

   ```
   roscore
   ```
   If it runs, press Ctrl+Shift+t to close the core.

2. Install the turtlebot3 simulation:

   ```
   sudo apt-get install ros-noetic-turtlebot*
   ```
   
   ```
   source ~/.bashrc
   ```
3. Choose a turtlebot model:

   ```
   export TURTLEBOT3_MODEL=burger
   ```

4. Run the turtlebot simulation in Gazebo and check if everything works well:

   ```
   roslaunch turtlebot3_gazebo turtlebot3_world.launch
   ```

### Final Notes: 

Do not forget to source ROS Noetic when you are running codes:
   
   ```
   source /opt/ros/noetic/setup.bash
   ```

To automatically source the ROS for every terminal windows, use the following commands:
   ```
   echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```

Or you can do the following steps:
   ```
   gedit ~/.bashrc
   ```
Write the following command at the end of the file that is opened:
   ```
   source /opt/ros/noetic/setup.bash
   ```

Note that ROS Noetic works only with python 3.

To create a catkin workspace, follow the steps mentioned in the following link:

http://wiki.ros.org/catkin/Tutorials/create_a_workspace