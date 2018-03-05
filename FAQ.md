# Roscore does not start
Check the ROS_MASTER_URI and ROS_HOSTNAME configuration in the .bashrc file (located in the root directory):

1. Find your own IP adress with `ifconfig`: ![](http://emanual.robotis.com/assets/images/platform/turtlebot3/software/network_configuration2.png)

2. Next, edit the ~/.bashrc file:
    - If you do not need a connection to the Turtlebot then:

     ``` 
     ROS_MASTER_URI=http://localhost:11311
     ROS_HOSTNAME=localhost 
     ```
     
    - If you do require communication with the Turtlebot, then use the following configuration: ![](http://emanual.robotis.com/assets/images/platform/turtlebot3/software/network_configuration.png)

3. Make sure to source the .bashrc file after making any changes:
```bash
source ~/.bashrc
``` 