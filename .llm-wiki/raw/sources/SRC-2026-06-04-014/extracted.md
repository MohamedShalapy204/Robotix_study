## Pages 1-20

Building Mindsfor Machines

## The Evolution of Robotic Software

## Before ROS

<!-- image-->

ROS Revolution

·Fragmented software development

·Lack of reusabilityacross projects

·Higheffortfor integrating hardware/software

·"Gluecode"nightmare for everycomponent

## After ROS

<!-- image-->

·Standardized,open-source platform

·Flexible framework of toolsand conventions

·Streamlined development process

·Focuson intelligence,not low-level plumbing

Key Insight:ROS transformed robotics from isolated custom systems into a collaborative,modular ecosystem

## Defining ROS: A Meta-Operating System

<!-- image-->

## ROS is NOT

·Atraditional Operating System

·Like Windows or Linux

·Hardware management software

<!-- image-->

## ROS IS

·A meta-operating system

·Software frameworks collection

·Tools and libraries suite

·Communication infrastructure

## Purpose: Standardized communication platform enabling modularity and reusability across robotic systems

Impact:Accelerated robotics research by providing a common languageand toolset worldwide

## The Genesis and Vision of ROS

<!-- image-->  
Mission:Createa standardized platform similar to how operating systems interface with computer hardware

## ROS/ROS2 Fundamentals

## Core Philosophy

“Breakdowncomplexroboticsystemsinto small,simple,independentprograms”

## Modularity

·Easier development and debugging

## Reusability

·Components can be swapped independently

## Parallel Processing

· Multiple tasks run concurrently

## Nodes:The Specialized Workers

Definition:The fundamental executableunit ina ROS system Function:Each node performsaspecific,well-defined task

/camera_driver Captures images from camera

/slam Builds map and localizesrobot

/visual_odometry Estimates robot motion from images

/path_planner Computes routes to goal

/lidar_driver Processes LiDAR sensor data

/motor_controller Sends commands to wheel motors

System Resilience:If one node crashes, others continue functioning or activate fallbackmechanisms

Key Concept: Arobot's software isa distributed system of specialized workers,nota singleprogram

## Topics: Information Highways

<!-- image-->

<!-- image-->

Analogy:Like radio stations (publishers) broadcasting on specific frequencies (topics),with listeners (subscribers) tuning in

Definition: Anamed bus for messages enabling anonymousasynchronous communication between odes

Benefits of Topics:

·Decoupling: Publishers& subscribers independent

·Scalability: Easy toadd new participants

·Asynchronous: Continuous data flow

·Anonymous: No direct nodeto-node knowledge required

<!-- image-->

## Topics in Action: Navigation Flow

2

slam

lidar_driver

/scan topic

sensor_msgs/LaserScan

obstacle_av oidance

/cmd_veltopic

5

geometry_msgs/Twist

motor_ controller

Scenario: Arobot navigating its environment

ROS Computation Graph

1. LiDAR driver publishes scan data to /scan topic

2. SLAM node subscribes to /scan to update map

3. Obstacle avoidance also subscribes to /scan

4. If obstacle detected,publishes velocity commands to /cmd_vel

<!-- image-->

5. Motor controller subscribes to /cmd_vel and moves robot

## Services: Request-Response Communication

Client Node

1. Request

BLOCKING

## 2.Response

Server Node

## Purpose

·Single,blocking tasks

·Direct response required

## 9 Mechanism

·Client sends specific request

·Server processes and responds

· Synchronous (client waits)

## Use Cases

·Atomic operations

·Configuration changes

·Querying information

Example:/move_arm_to_pose service call→sends desired pose→returns'success'or'failure' afterarm movement completion

## Actions: Handling Long-Running Tasks

## Client Node

Sends Goal

<!-- image-->

Action Server

·Executes long-duration task

·Providescontinuous feedback

·Canbe cancelled anytime

## Feedback & Result

Progress Updates+ Final Result

## Example: Navigation Mission

Action:/navigate_to_goal

Feedback: 'Distance to goal is 5.2 meters'

Result:SUCCESS or FAILURE

KeyFeature:Asynchronous communication-clientdoesn't waitcanmonitor progressandcancel if needed

## TF2: The Spatial Memory System

<!-- image-->

## The Challenge

·Robots have many coordinate systems

·Camera,LidAR,robotbase,arm links,world map

·Howdo theyall relate toeach other?

## TF2 Solution

·Manages dynamic tree of coordinate frames

·Tracks relationships (transforms)over time

·Enables spatial queries betweenany frames

Essential for:   
Object manipulation,   
Sensor fusion,   
Navigation

## TF2 Example: The Rover Transform Tree

## Hierarchical Frame Structure

·map frame-Global,fixed reference on planet

·odom frame-Local,drifting positionestimate

·base_link-Centerof robot's body

·camera_frame-Camera sensor coordinate system

·lidar_frame- LiDAR sensor coordinate system

·arm_link_N_frame-Individual arm joint frames

end_effector_frame-Tool/grippercoordinate system

<!-- image-->

## Dynamic Capability: TF2 calculates transformation (rotation + translation) between any two frames on demand

Example Query:“Where is therock detectedby thecamera located relative tothe robot's base?”

## The ROS Navigation Stack

## INPUTS

Inputs:

·Sensor data (LiDAR, cameras)

·Desired goal position

NAVIGATION STACK

Costmaps(Global&Local2Dgrids)

AMCL (Position estimation)

<!-- image-->

Global Planner   
(A\*,Dijkstra   
algorithms)   
Local Planner   
(Obstacle   
avoidance)

<!-- image-->

<!-- image-->

## OUTPUTS

Outputs:

·Safe velocity commands

·Real-time path adjustments

Purpose: Complete autonomous navigation solution transforming sensor data data into safe robot movement commands

## Space-Specific Navigation Customization

<!-- image-->

## Custom Costmap Layers

·Slope information from stereocameras

·Radiation hotspot mapping

·Terrain traversability analysis

Environmental hazard zones

## Custom Global Planners

·Maximize solar panel sun exposure

·Avoid geological features

·Optimize for mission objectives

·Energy-efficientpath planning

## Specialized Sensor Integration

·Space-specific instrumentdrivers

·Specialized sensor processing

·Multi-modal data fusion

·Real-time environmental monitoring

MarsRover Example: Custom costmap layers represent soft regolithareas, assigning higher traversal‘cost'forsafernavigationplanning

## Simulation:Testing in Digital Twins

## Real-World Testing Challenges

·Testing in extreme environments is expensive

·Physical testing on Mars is impractical

·High risk of hardware damage

·Limited testing scenarios possible

<!-- image-->

## Digital Twin Solution

·Virtualmodel of robot and environment

·Comprehensive hardware/software testing

·Cost-effective and safe approach

·Test thousands of scenarios before launch

## Key Principle: Simulate everything possible to minimize risks in real missions

## Gazebo: The Universe in a Box

## A powerful3D robotics simulator tightly integrated with ROS

## Realistic World

·Martian gravity simulation

·Thin ${ \mathsf { C O } } _ { 2 }$ atmosphere modeling

·Thin ${ \mathsf { C O } } _ { 2 }$ atmosphere modeling

·Accurate lighting conditions

·Terrainfromorbital data

## High-Fidelity RobotModel

·Accurate mass&inertia

·Friction models

·Motorlimitssimulation

·Realistic sensor output

## Physics Engine

·Dynamics simulation

·Collision detection

·Collision detection

·Wheel-soil interaction

·Environmental effects

## Specialized Simulators for Orbit

## MORSE (Modular OpenRobots Simulation Engine)

Focus: Orbital Robotics

·High-fidelityorbital mechanics(two-body,n-body)

·Microgravity physics simulation

·Vacuum environment modeling

·On-orbit servicingand rendezvous operations

·Space station manipulator motion

## ASTOS (Aerospace Trajectory Optimization Software)

Focus:Mission Analysis&Trajectory Optimization

·Fuel-efficient trajectory design (Earth toJupiter)

·Engine burn optimization for planetary landings

·Mission analysis and planning

·Constraint-based optimization (fuel/time minimization)

Beyond Gazebo: Specialized tools for unique space chalenges requiring orbital mechanics and mission optimization

## Gazebo: The Universe in a Box

## A powerful 3D robotics simulator tightly integrated with ROS

## Realistic World

·Martian gravity simulation

·Thin ${ \mathsf { C O } } _ { 2 }$ atmosphere modeling

·Thin ${ \mathsf { C O } } _ { 2 }$ atmosphere modeling

·Accurate lighting conditions

·Terrain fromorbital data

## High-Fidelity RobotModel

·Accuratemass&inertia

·Friction models

·Motor limits simulation

·Realistic sensor output

## Physics Engine

·Dynamics simulation

·Collision detection

·Collision detection

·Wheel-soil interaction

·Environmental effects

## Flight Software Frameworks

## The Challenge

ROS excels indevelopment,butdeep-space missions demand extremereliability for inaccessible hardware

F Prime (F')

<!-- image-->

## NASA's Solution

Open-source flight software frameworksformission-critical systems

## Core Flight System (cFS)

## Componentization

Systems broken into   
small,verifiable   
modules

Asynchronous Messaging

Components communicatevia message passing

## Fault Management

Built-in detection, isolation,andrecovery mechanisms

## Verifiability

Architecture   
designedforformal   
verification

## The Symbiosis of ROS and FSW

## Flight Software (F'/cFS)

Controlled Software Bridge

·Power management

·Thermal control

·Basic motor commands

·Mission-critical functions

## ROS System

·Navigation planning

·Complex perception

·High-level autonomy

.（ Computationally intensive tasks

Real-World Examples:Perseverance and ViPER rovers use this hybrid architecture

Modern Approach: Combining ultra-reliability with advanced autonomy

## Pages 21-21

# Chapter 7 Summary and Conclusion

## Key Takeaways from Chapter 7:

·ROS provides foundational software infrastructure formodernrobotics

·Modulararchitectureenhances flexibilityand reusability

·Simulation is indispensable for testing space robotic systems

·Mission-critical tasks rely on ultrareliableflightsoftwareframeworks

## Looking Forward:

·Comprehensive understanding of space robotics fundamentals

·Ready to tackle future challenges inspace exploration

·From lunar resource extractionto Martian life detection

Software: The Invisible Force Enabling Robots to Explore and Operate Autonomously in the Cosmos