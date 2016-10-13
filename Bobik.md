# Motivation
Along with progress on building and improving Robik's functions, sometimes it pops up that earlier design lacks certain capabilities. Design issues that can be fixed in the existing setup are fixed but there are also issues that requires significant changes. This document targets to gather requirements on new complete rebuild - a major version: 2

# Intended usage
* indoor & clean environment (yes, I also mean our house), capable of passing door-threshold, stairs will not be climbed
* single arm, both floor and desk surfaces to be reachable for manipulation
* telescopic torso
* weight 10-20Kg plus payload
* Informational screen (tablet) embedded in chest
* RGB-D sensor (Kinect) tiltable to see manipulation area
* Computational capability >2x of Jetson TK1
* Low positioned center of gravity, in the middle of the base
* Omnidirectional base

#Requirements
###Maintenance
* can be easily put on trestle to avoid physical movement
* can be turn up side down
* main parts can be dismounted easily

###Security
* panic button
* soft bar around base to ease collisions

# PR2
[PR2 blog  ](http://www.willowgarage.com/blog?page=29)  
[DynaMaid](http://www.ais.uni-bonn.de/nimbro/images/robots/@home/NimbRo@Home_2009_Dynamaid_Grasping.jpg)
# Move Base

### PR2 pictures
[holonomic wheels](https://www.willowgarage.com/sites/default/files/blog/200904/proxemics-640.jpg)
[from back](http://people.csail.mit.edu/liuhuan/pr2/072110-calibration-results/gripper_cam_r_072110_liuhuan_1.png)
[battery detail](https://raw.githubusercontent.com/hcrlab/wiki/master/pr2/img/battery_1.jpg)

*_wheel  
[Plastic wheel 100mm, 40Kc](http://stavebni-kolecka.heureka.cz/kolecka-plastovy-disk-100mm/)  

Motor
8x MG995 servo Working Torque: 13kg/cm; Rotate Speed : 53-62R/M  
Original Robik's motor:  
80RPM 12V DC geared motor, Current: 0.05A, Torque:  3kg/cm

# Arm
7DoF + Gripper

# Joints
Caster prefixes fr_, fl_, br_, bl_  
Arm prefixes r_, l_  
Joint is fixed or movable joint. Each joint has to be actuated by commands and each movable joint must provide readings.  

Name                  |From Link              |To Link               |Type             |Actuator         |Sensor
----------------------|-----------------------|----------------------|-----------------|-----------------|--------
*_wheel_joint         |base_link              |*_caster_rotation_link|?                |motor LM293      |direct hall
*_caster_rotation_joint|*_caster_rotation_link|                      |?                |?                |abs/rel encoder
torso_lift_joint      |base_link              |torso_lift_link       |?                |motor LM293      |
head_pan_joint        |torso_lift_link        |head_pan_link         |?                |servo 13kg       |
head_tilt_joint       |head_pan_link          |head_tilt_link        |?                |servo 13kg       |
*_shoulder_pan_joint  |torso_lift_link        |*_shoulder_pan_link   |?                |motor LM293      |direct hall
*_shoulder_lift_joint |*_shoulder_pan_link    |*_shoulder_lift_link  |?                |motor LM293      |direct hall
*_upper_arm_roll_joint|*_shoulder_lift_link   |*_upper_arm_roll_link |?                |motor LM293      |direct hall
*_elbow_flex_joint    |*_upper_arm_roll_link  |*_elbow_flex_link     |?                |motor LM293      |direct hall
*_forearm_roll_joint  |*_elbow_flex_link      |*_forearm_roll_link   |?                |motor LM293      |direct hall
*_wrist_flex_joint    |*_forearm_roll_link    |*_wrist_flex_link     |?                |servo 13kg       |inner pot?
*_wrist_roll_joint    |*_wrist_flex_link      |*_wrist_roll_link     |?                |?                |inner pot
*_gripper_joint       |*_wrist_roll_link      |*_fingers             |?                |servo 13kg+transm|

# Sensors
Sensors complement joints  

Sensor Name       |module|connected to|conn. type|command freq|read freq|data size|
------------------|------|------------|----------|------------|---------|---------|
base_laser        |base  |base MCU    |serTTL>USB|            |5Hz      |1980B|
dock_camera       |base  |base MCU    |i2c       |            |100Hz    |324B|
finger_front_touch|r_arm |r_arm MCU   |TTL       |            |>10ms    |byte|
finger_rear_touch |r_arm |r_arm MCU   |TTL       |            |>10ms    |byte|
head_light        |head  |base MCU    |TTL       |>200ms      |         |byte|
motion_front      |head  |base MCU    |TTL       |            |>200ms   |byte|
camera_oko        |r_arm |main computr|USB       |            |20Hz     |0.7Mbps|
  
# Mechanical schema
[[Mechanical schema|mechanical_schema_v2]]

# Communication schema
[drive](https://docs.google.com/drawings/d/1kzqx3OpcewfZYQ0lbeeu2DbVPZVTyZ0T-08efl-D_QU/edit?usp=sharing)

### Main computer to MCU communication
1. Own frame protocol over SPI
1. Rosserial arduino over SPI
con--: not supported, need to extend rosserial, SPI bidirectional style is not very compatible
1. Rosserial over USB
adv: serialization
con: slow USB, max 30mps
1. Ros Arduino Bridge (http://wiki.ros.org/ros_arduino_bridge)
con: no header, no checksum
1. Rosserial client
pro: nice interface
con: need to implement SPI layer
?? check if there are checksum

Is ros node at arduino needed?  

# Electrical schema
Fetch and Freight both have two 12V Sealed Lead Acid (SLA) batteries located in the robot base. The batteries are connected in series, providing the nominal 24V power rail for the robot. These batteries are kept charged by the mainboard (see Charging).  
![Electrical schema](https://raw.githubusercontent.com/slesinger/robik/master/docs/images-wiki/bobik-electrical-schema.png)  
[Edit this is image](https://sketchboard.me/Tz9HDHNlnLGF#/)

# PLM requirements
- browsable/editable online
- electrical schema, mechanical schema
- database storage
- graph visualisation
- reports on parts, price,..
- link handdrawings, freecad models
- part template

Data model  
- unique id within system, i.e. tor01-servo014
- human label, i.e. head pitch servo
- status (identified, being designed, designed, order material, waiting for material, ready to produce, finished, postponed, cancelled, needs revisit)
- type (also linked to template based on), i.e. servo, motor, printed part, wooden part, wheel, buck, connector
- joints array
  -- id (unique within inputs, will connect to wire or joint)
  -- type (input wire, output wire, fixed screw, bearing)

