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


# Useful ROS commands, etc..
_roslaunch PACKAGE_NAME PACKAGE_OPTION.launch_ = Searches after a package name _PACKAGE_NAME_ with the file _PACKAGE_OPTION.launch_ and then executes/launches it. 

_roscore_ = 


