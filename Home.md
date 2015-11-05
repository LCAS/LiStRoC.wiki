# Welcome to the LiStRoC wiki!

## Aim

We, [L-CAS](https://lcas.lincoln.ac.uk/wp/), initiated the __[Lincoln Students Robotics Club (LiStRoC)](https://www.facebook.com/groups/LiStRoC/)__ to offer our students an opportunity to engage with robotics research right from the start. In this club, you'll get the support, access to the hardware and software, and our team's expertise to bring about new concepts, ideas, and system implemented on real robots. This initiative is student-led, supported by the [research students and academics of L-CAS](https://lcas.lincoln.ac.uk/wp/people/). 

So, if you are a Lincoln student who was to engage more with robotics and AI research, here is your opportunity to do so and become part of the team.
 
## Join and Stay in touch 

* Join us on [Facebook](https://www.facebook.com/groups/LiStRoC/) 
* Join the development chat to get instant support. Members of L-CAS are on this chat to help you with your individual problems related to the robots, the software framework, and your ideas: [![Join the chat at https://gitter.im/LCAS/LiStRoC](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/LCAS/LiStRoC?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## Getting Started

Most of the research centre's software is based on [ROS](http://www.ros.org/), developed for the [Ubuntu](http://www.ubuntu.com/) operating system (currently, we all work with [Ubuntu 14.04 "Trusty" 64bit](http://releases.ubuntu.com/trusty/), which is installed on all machines in CompLab A,B and C, and can be installed alongside any other operating system on your own computer). Also, most of our software is released open source and as standard ubuntu packages that can be installed within minutes. In order to get going, you don't need access to the actual robot, as simulation environments for many robots are provided by us, given everybody the very same interface that the real robots provide. 

Here are some resources to get you started (either in the labs or your own PC). This is mostly based on a simulation of the "[turtlebot2](http://www.turtlebot.com/)" robot, which we have about 16 real robots of, available on request. A lot is based on the materials for the level 3 Autonomous Mobile Robots module.

1. If you are a Ubuntu Novice, you may find this [tutorial](https://help.ubuntu.com/community/UsingTheTerminal) useful to get you started with using the command line
1. [Basic installation (of Ubuntu, ROS, and relevant software)](https://github.com/LCAS/teaching/wiki/CMP3641M-Computer-Setup)
1. [First Steps with the simulated Turtlebot](https://github.com/LCAS/teaching/blob/indigo-devel/uol_turtlebot_simulator/tutorial.md)
1. Learning about ROS
  * get some very basic ROS commands going: the tutorials 1-6 form [the official ROS tutorials](http://wiki.ros.org/ROS/Tutorials) are a good starting point. You can engage in more tutorials. We recommend programming in Python, but C++ is another option.
1. When you've got the simulation running, try `rostopic pub` to make the robot move (copy the following in to your terminal): 

    ```
rostopic pub -r 1 /cmd_vel geometry_msgs/Twist "
linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.2"
    ```
    (You can stop this command by hitting `[Ctrl]-C` on your keyboard!)

## Some challenges

A few ideas what sort of applications and things you could try implementing in a team. These are ideas, obviously, students should bring in theirs. Here some ideas of probably roughly increasing complexity:

* develop a simple application where the robot just follows walls
* develop web apps that allow to tele-operate your robots (we can give you server access, if needed)
* develop a phone app that controls the robot, e.g. summon it to you, send it around in a map. 
* develop a nice simple application for open days, that are interesting to watch by visitors
* Robots playing football (inspired by [RoboCup WorldCup](http://www.robocup2015.org/) competetions
* program your robot to find a hidden treasure (e.g. a brightly coloured object)
* develop your own hardware platform, based on e.g. Raspberry Pi or Arduino boards
* the tasks at the [RoboCup@Home](http://www.robocupathome.org/) and [Rockin](http://rockinrobotchallenge.eu/) competitions
