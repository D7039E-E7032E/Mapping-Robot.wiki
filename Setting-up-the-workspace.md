This page contains details for setting up the necessary environment for the PC workstation that will be used during the project development.

# Setting up the PC

## Setting up ROS for the PC
[Follow these steps](http://emanual.robotis.com/docs/en/platform/turtlebot3/pc_setup/#pc-setup)

**NOTE:** Change all syntax with `kinetic` to `melodic`.\
**NOTE:** When you reach the step "6.1.3. Install Dependent ROS Packages" remember to install with `$ sudo apt-get install ros-melodic-catkin` and then source with `source /opt/ros/melodic/setup.bash`.

## Setting up Visual Studio Code

1. [Follow these steps](https://linuxize.com/post/how-to-install-visual-studio-code-on-ubuntu-18-04/) or get Visual Studio Code (VSCode) at [VSCode site](https://code.visualstudio.com/).

2. `sudo apt install git-all` to get git for Ubuntu and run `git --version` to make sure it was installed correctly.

3. Search for the extension `GitLens` in the extensions tab of VSCode and install it.

4. Press `Ctrl+Shift+P` to bring up the command palette and write `Git: Clone`. Paste the URL of the mapping robot repository.

# Setting up Gazebo for simulation
[Follow these steps](http://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/#simulation)


# Useful ROS commands

Load the default workspace\
`> source /opt/ros/melodic/setup.bash` 

Build the package `PACKAGE_NAME`\
Remember [catkin](https://industrial-training-master.readthedocs.io/en/melodic/_source/session1/Create-Catkin-Workspace.html) is the ROS build system/workspace. It generates executables, libraries and interfaces.\
Info about [Catkin Command Line Tools](https://catkin-tools.readthedocs.io/en/latest/)\
If it does not work make sure you've removed the build with catkin_make first. [build packages](https://catkin-tools.readthedocs.io/en/latest/verbs/catkin_build.html)\
HIGHLY recommend to switch from catkin_make to use catkin build. [information](https://catkin-tools.readthedocs.io/en/latest/migration.html)\
`> sudo apt-get install ros-melodic-catkin python-catkin-tools` then\
`> catkin build PACKAGE_NAME`  

Else might be okay to use\
`> catkin_make_isolated PACKAGE_NAME`

_Use this often!_ Everytime building a new package we should update the enviroment\
`> source devel/setup.bash`

For Cartographer this one was used instead\
`>source install_isolated/setup.bash`

Clean the entire build and devel, useful if you are in trouble and want to rebuild from scratch
It will not remove anything from the src folder which is the folder you only want to work in \
`> catkin clean`

Searches after a package name `PACKAGE_NAME` with the file `PACKAGE_OPTION.launch` and then executes/launches it.\
`roslaunch PACKAGE_NAME PACKAGE_OPTION.launch`

Starts the ROS master, manages the communication between nodes\
`> roscore` or `> roslaunch`

Run a node from a package, executable program\
`> rosrun PACKAGE_NAME NODE_NAME`

List active nodes or topics\
`> rosnode list` or `> rostopic topic`

Detailed information from a node or a topic\
`> rosnode info /name_node` or `> rostopic /name_topic`

Output the published data of that topic\
`> rostopic echo /name_topic`

Sends a messege/common format on a topic\
`> rostopic pub /name_topic msg/MessageType "data:value"`

Symlink a new package from a cloned git repository folder to your catkin workspace\
`> ln -s ~/git/ros_package/ ~/catkin_ws/src/`

Create your own package with dependencies\
Suggest to also create your own launch folder in `~/catkin_ws/src/name_of_package/launch`\
And also a launch file `name_of_launch.launch` \
`catkin_create_pkg name_of_package <dependency1> <dependency2> ... `


## Creating, record and playback your own bag?
