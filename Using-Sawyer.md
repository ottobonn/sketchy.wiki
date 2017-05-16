## First-time Setup

* Use the Dell desktop reserved for Sawyer (in the lab). Log in using the `cs225a` account.

* Open a terminal

* Clone the `sketchy` repo onto the system. Use HTTPS (password), *not* SSH (private key), to avoid giving write access to other users of the computer.

## Start Sawyer

* Power Sawyer on using the power button on the side of the server
* Hold or have someone hold the E-stop

## Start the drivers

* In the `Documents` directory, there is a directory called `ros_ws` (ROS workstation).  
  
      cd Documents/ros_ws
* Start intera
  
      ./intera
* Start the ROS-to-redis binding script
  
      ./ros_redis_torque_driver.py
* Start the controller *without* the simulator

      cd ~/Documents/sketchy/bin
      ./controller resources/controller/world.urdf resources/controller/sawyer.urdf sawyer ../sample-trajectories/squares.json