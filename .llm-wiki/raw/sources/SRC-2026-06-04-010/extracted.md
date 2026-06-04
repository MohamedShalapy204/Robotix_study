# CHAPTER4:ROBOTICSFUNDAMENTALS

The Anatomy of Explorers: Building Bodies for Alien Worlds

<!-- image-->

## The Roboticist's Design Philosophy

A robot is an integrated system of structures,sorsndcuos

· Core Design Driver: Reliability above all else

No maintenance crews millions of miles away

· Failure is mission-ending

Mission success depends on flawlessintegration

<!-- image-->  
ACTUATION

# Robot Taxonomy and Classification

## The Family Tree of Mechanical Explorers

## Classification by Form & Function: Environment and mission dictate design

## 1. MANIPULATORS

Roboticarms-our'hands'in space

Function: Deploying satelies,repairs,assembly

## 2.ROVERS

Mobileplatforms-our‘feet'onotherworlds

Function:Surfaceexploration,samplecollection

## 3.FREE-FLYERS

Untethered robots-the'balletdancers'of space

Function:3Dnavigation,formationflying

## 4.HUMANOIDS

Robots in our image-assistants

Function: Human-centric tasks,tool operation

## Introduction to Robotic Manipulators

## The "Hands"of Space Missions

·Robotic arms typicall fixed to a base (lander, rover,station)

Functions: Deploying satellites,delicate repairs,assembling structures

## Serial Manipulators

## Parallel Manipulators

·Open chain of links and joints

·Like a human arm structure

Large workspace, intuitive motion

Closed-chain mechanism

End-effector supported by multiple linkages

High precision and rigidity

<!-- image-->

## Serial Manipulators: Form and Function

## Definition:

· Open chain of links connected by revolute/prismatic joints

## Key Characteristics:

· Large workspace relative to manipulator size

· Intuitive motion patterns

· Sequential joint actuation

## Space Applications:

· Deploying satellites

· Delicate repairs and maintenance

·Assembling space structures

<!-- image-->  
{2

## Case Study: The Canadarm2

## Space Station Remote Manipulator System (SSRMS)

## Technical Specifications:

·Length: 17.6 meters (fully extended)

·Degrees of Freedom:7 DOF

- 3 shoulder joints

- 1 elbow joint

- 3 wrist joints

·Payload Capacity:16,000 kg

·Configuration: Serial manipulator

Unique Capability:

'Walking'hand-over-hand   
using identical   
end-effectors

Allows relocation around the ISS structure

Redundant DOF enables obstacle avoidance

Engineering Achievement: Combines massive payload capacity with precisioncontrol in the harsh space environment

## Solved Problem 4.1: Workspace Analysis

Problem:Asimple 2-link planar robotic arm has a first link $( L _ { 1 } )$ of 2 meters and a second link $( L _ { 2 } )$ of 1.5 meters.Describe its reachable workspace.

## Solution:

· Workspace Shape: Annulus (ring-shaped region)

·Maximum Reach: $R _ { \mathrm { m a x } } = L _ { 1 } + L _ { 2 }$ $\mathsf { R } _ { \mathsf { m a x } } = 2 . 0 ~ \mathsf { m } + 1 . 5 ~ \mathsf { m } = 3 . 5 ~ \mathsf { m }$

·Minimum Reach: $R _ { \operatorname* { m i n } } = | L _ { 1 } - L _ { 2 } |$ Rmin =|2.0 m-1.5 ml = 0.5 m²

<!-- image-->

Conclusion: The arm can reach any point between 0.5 m and 3.5 m from its base

## Parallel Manipulators: Precision Machines

## Structure: Closed-chain mechanism, end-effector connected by several independent linkages

· High rigidity and immense precision

· High payload-to-weight ratio

· Load distributed among multiple linkages

· Errors averaged acrosslinkages

Contrast: Serial manipulators use open-chain structure

## Historical Origin:

Delta Robot (1985) Prof. Reymond Clavel

High-speed pick-and-place applications

## Case Study: JWST Mirror Alignment

## Stewart Platform Configuration

· 18 mirror segments,each with 6 highprecision linearactuators

· Closed-chain parallel manipulator design

· 6 degrees of freedom adjustment capability

## Precision Achievement

·Nanometer-scale precision

· High rigidity and stability

· Load distributed among multiple linkages

## Each mirror segment forms an independent Stewart Platform,enabling precise optical alignment critical for deep space observations

## Comparative Analysis: Serial vs. Parallel

<table><tr><td rowspan=1 colspan=1></td><td rowspan=1 colspan=1>Serial Manipulator (e.g.,Canadarm2)</td><td rowspan=1 colspan=1>Parallel Manipulator (e.g.,JWActuators)</td></tr><tr><td rowspan=1 colspan=1>Workspace</td><td rowspan=1 colspan=1>Large,expansive relative tosize</td><td rowspan=1 colspan=1>Small, often complex andconstrained</td></tr><tr><td rowspan=1 colspan=1> Stiffness &amp;Precision</td><td rowspan=1 colspan=1>Lower stiffness; errorsaccumulate</td><td rowspan=1 colspan=1>Very high stiffness and precision;errors averaged</td></tr><tr><td rowspan=1 colspan=1>Payload-to-WeightRatio</td><td rowspan=1 colspan=1>Lower;arm supports its ownand subsequent link weight</td><td rowspan=1 colspan=1>Higher; load distributed amonglinkages</td></tr><tr><td rowspan=1 colspan=1>Kinematics</td><td rowspan=1 colspan=1>Forward kinematics simple;inverse kinematicscomplex</td><td rowspan=1 colspan=1> Inverse kinematics often simple;forward kinematics extremely dificult</td></tr><tr><td rowspan=1 colspan=1>Singularities</td><td rowspan=1 colspan=1>Occur at workspace boundariesand when joints align</td><td rowspan=1 colspan=1>Can occur inside the workspace,making control more complex</td></tr></table>

## Planetary Rovers: Mobile Explorers

Purpose: Mobile platforms carrying scientificinstrumentsacrossalien landscapes

Pioneer: Lunokhod 1 (1970) - First roveronanothercelestial body

Proved long-duration surface mobility was possible

Evolution: From microwave-sized Sojourner to car-sized Perseverance

Key Design Battles: Mobility vs.Stability Massvs.Powerconstraints - Extreme temperature survival

<!-- image-->

Years of Evolution

<!-- image-->

## The Rocker-Bogie Suspension System

· Passive mechanical system - no springs or shockabsorbers

Prevents failure points in extreme Martian cold

Rocker: Large links connecting front wheel and bogie

Bogie: Smaller pivoting links connecting middle and rear wheels

· Differential Bar: Connects rockers for stability

· Keeps all six wheels in ground contact

· Can tolerate \~45-degree tilt without tipping

<!-- image-->

## Solved Problem 4.2: Rover Stability

## Problem:

The Curiosity rover has:

·Mass: 899 kg

·Wheelbase: 2.1 m

· Track width: 2.2 m

Center of mass: 1.1 m above ground

What isthe theoretical maximum slope it can stand on sideways before tipping?

## Solution:

Tipping condition: Vertical line through CoMfallsoutside support base

Half track width $( b ) = 2 . 2 m \div$ 2= 1.1 m

· CoM height (h) = 1.1 m

· tan(0max) = b/h = 1.1/1.1 = 1.0

· $\theta _ { \operatorname* { m a x } } = \arctan ( 1 . 0 ) = 4 5 ^ { \circ }$

Answer: $4 5 ^ { \circ }$ theoretical maximum

Practical limit: $\textcircled { < } 3 0 ^ { \circ }$ due to soil traction on Mars

<!-- image-->

## Free-Flyers: Microgravity Navigation

· Definition: Untethered robots navigating in 3D within space stations

· Environment: Dominated by Newton's first law - no friction

·Challenge: Precise control without traditional reference points

## SPHERES (2006)

· Volleyball-sized satellites on ISS

·Tested formation flying and autonomous docking

·Multi-robot behavior experiments

## Astrobee

·Cube-shaped with electric fan propulsion

·Camera-based navigation system

·Mobile sensor platforms and inventory trackers

## Space Humanoids: Robonaut 2

· First humanoid robot in space (ISS, 2011)

·Mission: Astronaut's assistant for hazardous tasks

·Highly dexterous five-fingered hands ·12 degrees of freedom each

·Tactile sensors for precise manipulation

·Vision: Helmet with four cameras (stereo, depth)

·Designed to use standard human tools

·Mechanical appearance reinforces tool role

<!-- image-->

## Sensors:The Robot's Senses

·Definition: Bridges between the robot's internal model andexternal reality

·Requirements for Space Sensors: 1sors - Precision and extreme robustness - Withstand vacuum, thermal extremes,radiation

## · Key Sensor Types:

- LiDAR: Light Detection and Ranging (3D point clouds)

- Stereo Vision: Two cameras for depth perception

-Inertial Measurement Units (IMUs): Motion sensing

-Specialized Science Sensors:Spectrometers, radiation sensors

<!-- image-->

## LiDAR: 3D Mapping Principles

Principle: Emits laser pulses, measurestime-of-flight

· Formula: d =(c × △t)/2

· Where C = speed of light, △t = time difference

· Output: Precise 3D point clouds

<!-- image-->

## SuperCam LiDAR (Perseverance Rover)

· Range: Up to 7 kilometers

· Applications: Atmospheric dust analysis, topographical mapping

· Heritage: First used on Apollo 15/16/17 missions

## Solved Problem 4.3: Asteroid Mapping

Problem: Anorbital mission mapsasteroid Bennu (500m diameter) with LiDAR (10cm accuracy).Howmanypointsareneededfora1-meter spatial resolution3Dmodel?If LiDARacquires 20ooo points/second,how long would this take?

## Solution:

·1. Surface Area (A) of a sphere: $A = 4 \times \pi \times r ^ { 2 }$ Radius (r) = 250 m A\~785,398m2

· 2. Number of Points Required:

·3. Time Required for Scan:

## Stereo Vision and IMU Systems

## Stereo Vision-Two Eyes Are Better Than One

· Mimics binocular vision using two cameras

·Depth via triangulation and disparity

· Formula: Depth (Z) =(f × B)/d

·f=focal length,Bbseline d = disparity

·Larger baseline = more accurate depth

·Challenge: Correspondence problem

<!-- image-->

## Inertial Measurement Units (IMUs)

·Therobot's inner ear for balance

·Accelerometers:measure linear motion

·Gyroscopes: measure angular velocity

·Problem: Drift accumulates over time

·Solution: Sensor fusion with cameras

·Critical for Mars rover navigation

## Actuators and System Integration

## Actuators:The Robot's Muscles

·Brushless DC (BLDC) Motors: 85-95% efficiency

·High reliability-no brushes to wear out in vacuum

·Space-grade gearboxes with ${ \mathsf { M o S } } _ { 2 }$ solid lubricants

## End-Effectors:The Robot's Hands

·Grippers for grasping operations

·Drills and samplers for geological missions

·Multi-tool turrets for versatility

## System Integration

·Beyond individual components

·Tightly integrated mission-ready systems

·Example: Perseverance rover's complete integration

<!-- image-->

Chapter 4 Complete: Building Blocks for Space Exploration