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

# Move Base

just idea: [6WD](http://www.instructables.com/id/Six-wheeled-All-Terrain-Vehicle-6WD/)

# Arm
7DoF + Gripper

# Gripper

# Mechanical schema
[[Mechanical schema|mechanical_schema_v2]]

# Communication schema
[drive](https://docs.google.com/drawings/d/1kzqx3OpcewfZYQ0lbeeu2DbVPZVTyZ0T-08efl-D_QU/edit?usp=sharing)

# Electrical schema
Fetch and Freight both have two 12V Sealed Lead Acid (SLA) batteries located in the robot base. The batteries are connected in series, providing the nominal 24V power rail for the robot. These batteries are kept charged by the mainboard (see Charging).  