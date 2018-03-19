The Robotic Operating System (ROS) is not an actual operating system. It is technically middleware, which means it sits on top of a base operating system. This means that ROS can theoretically be installed on a range of systems running [ubuntu](http://wiki.ros.org/kinetic/Installation/Ubuntu), [debian](http://wiki.ros.org/kinetic/Installation/Debian),  [OSX](http://wiki.ros.org/kinetic/Installation/OSX/Homebrew/Source) or even [windows](http://wiki.ros.org/Installation/Windows). However, the latter two are rather experimental and not recommended. Best results are obtained with a full Linux install (which can run alongside another operating system on a dual boot. You will then be asked which operating system you want to start every time you start your computer). Alternatively, you can also make use of a virtual machine. This is a computer program that simulates a computer, and can run programs inside it. During this workshop, we will make use of such a virtual machine because this makes deployment over many computer a lot simpler. It is not optimal, but sufficient for our needs.

If you wish to use the materials on this repository after the training, you will need to install the required software yourself. Three main components are required:

1. A Linux-based operating system
2. ROS
3. jupyter for viewing the notebooks.


Finally, a few smaller dependencies need to be taken care of.


## Installing Ubuntu

If you are completely new to both Linux and ROS, we recommend that you install Ubuntu 16.04 with ROS kinetic alongside your usual operating system. These versions are the latest 'long term support' or LTS versions. Which means that they should be more stable than the most recent releases. 

To install Ubuntu:

1. First, download Ubuntu itself on the [official download page](https://www.ubuntu.com/download/desktop)
2. Next, follow along with the tutorial on the [Ubuntu website](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop#0)

## Installing ROS 

To install ROS, you have two main options:

1. For a manual installation, follow the instructions on the [ROS wiki](http://wiki.ros.org/kinetic/Installation/Ubuntu)

2. For an automatic installation, open a terminal (either by clicking the terminal icon in the launcher, or by using the keyboard shortcut ctrl-alt-T), copy the following commands on after the other and press enter between commands:

   1. `sudo apt-get update`

   2. `sudo apt-get upgrade`

   3. ```bash
      $ wget https://raw.githubusercontent.com/ROBOTIS-GIT/robotis_tools/master/install_ros_kinetic.sh && chmod 755 ./install_ros_kinetic.sh && bash ./install_ros_kinetic.sh
      ```

**NOTE: ** the word 'sudo' sometimes comes in front of other commands. This signifies that the command is to be run as 'superuser' (sometimes also referred to as 'root privileges'). This is somewhat comparable to administrator privileges on windows. However, prefacing a command with 'sudo' will allow you to do virtually everything, such as deleting all system files, thus rendering your operating system useless. So don't put just use it for everything!

## Installing jupyter

The tutorials are written in interactive documents called 'jupyter notebooks'. Jupyter can be installed on its own, but its highly recommended to install jupyter along with a number of commonly used python packages via a distribution such as [Anaconda](https://www.anaconda.com/), this will take care of a lot of dependencies later on. Because ROS is mostly built on python 2.7 rather than 3.6, make sure you install the older version. You can download Anaconda [here](https://www.anaconda.com/download).

## Additional dependencies

Anaconda contains most of the python packages that you might need. For ROS, however, a few additional packages are required. We will install these with 'pip', the package manager for python. Open a terminal and run the following commands:

`pip install rospkg`

`pip install catkin_pkg`

`pip install defusedxml`