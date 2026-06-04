Navigation & Autonomy: Teaching Robots to Find Their Way in Space

Chapter6

<!-- image-->

AComprehensive Guide for Undergraduate Students

Professor Khaled Y. Youssef Professor Khaled Y. Youssef

<!-- image-->

Professorofpace Commuications,gt Former BellLabs SubjectMatter Expert (Alcatel-Lucent)

Inspired by"Advanced Robotics for Space Missions'

## The Core Challenge of Space Navigation

Sojourner:The Pioneer That Changed Everything(1997)

·First rover to face the ultimate navigation challenge

·No GPS signals reach Mars

· No road signs or pre-existing maps

·No real-time human guidance due to communication delays

The Fundamental Shift:

·From remote-controlled vehicles...

·Toautonomous explorers that must think for themselves

·Necessity became the mother of planetary navigationinnovation

<!-- image-->

## Three Fundamental Questions of Navigation

<!-- image-->

Where am I?

(Localization) ArialRegular,20pt

Determining therobot'sexact positionand orientation inspace

2

What does the world   
aroundme look like?   
(Mapping)   
ArialRegular,20pt

Buildinganunderstanding of thesurrounding environment

3

How do l get from   
here to there?   
(Path Planning)   
ArialRegular,20pt

Finding safeand efficient routes toreach goals

These three pillars form the foundation of autonomous robotic navigation

## Earth vs. Space Navigation Environments

## Earth Navigation

√GPS satellites provide precise positioning

√Pre-existing detailed maps available

√Road signsand landmarks everywhere

√Real-time navigation assistance

√Infrastructure supports easy navigation EASY

## Space Navigation

× No GPS signals in deep space

× No pre-existing maps of alien worlds

× Must create maps while navigating

×Communication delays prevent real-time help

×The‘chicken-and-egg'problem

X CHALLENGING

Key Challenge: Robots must build maps and locatethemselves simultaneously

# Dead Reckoning: Internal Motion Tracking

<!-- image-->

## Definition:Starting ataknown location and tracking movementusing internal sensors

## Two Primary Methods:

## 1.Wheel Odometry

·Estimates distance traveled by countingwheel rotations

·Formula:Distance=r×θ (radius×angle)

·Tracks cumulative wheel turns to calculate position

## 2. Inertial Navigation

·Usesaccelerometersand gyroscopes (IMU)

·Integratesaccelerationdata twice to estimateposition change

·Provides orientationand movement information

## The Critical Flaw: Accumulating Drift

Why Dead Reckoning Fails Over Long Distances:

·Wheel Slip:Wheels slip on loose Martian terrain →Incorrect distance readings fromwheel rotations

·Imperceptible Slopes:Subtle terrain angles cause veering →Gradual deviation from intended path

·IMUSensorBiases:Accelerometererrorsaccumulate →Position errors growrapidly when integrated twice

<!-- image-->  
IntendedPath

Mission-Critical Problem:   
A rover on Mars might drift 5-10 meters over just 100 meters of travel   
=UNACCEPTABLE for mission success

# Visual Odometry: Navigation Through Vision

## Definition:

Estimatesrobotmotionbytrackingapparentmovementof featuresincameraimagesequences

## The Three-Step Process:

1.Feature Detection-Find distinctive points (corners, textures)

2.FeatureTracking-Locate same features innextimage

3.Motion Estimation-Analyze optical flow for 3D movement

## KeyAdvantages:

·Much more accurate than wheel odometry

·Reduces drifto 1-2%of distance traveled

·Uses visual cues fromenvironment

## Limitations:

·Still subject to gradual drift over time

·Can fail in dust storms or bland terrain

<!-- image-->

# The Process of Motion Estimation

## Three Technical Steps of Visual Odometry:

## 1.Feature Detection

·ldentifies distinctive points (corners,textures)

·Usesalgorithms:SIFT,SURF,ORB

·Creates trackable landmarksin images

## 2.Feature Tracking

·Findssame features in subsequent frames

·Tracks movement across image sequence

·Analyzes feature displacement patterns

## 3.Motion Estimation

·Analyzes collective feature motion (optical flow)

·Solves forcamera's3Dtranslationand rotation

·Often involves Essential Matrix calculations

<!-- image-->

MotionEstimation&Trajectory Calculation

GreenDots:Tracked Features

BlueArrow:Estimated Motion

## SLAM: Simultaneous Localization and Mapping

## The Holy Grail of Autonomous Navigation

## Core Challenge:The Chicken-and-Egg Problem

·Need accuratemap toknow location

·Need to know location to build accurate map

·SLAM solves both simultaneously

## How SLAMWorks:

·Uses sensordata to identify landmarks

·Createsspatial constraints:“lam10metersfrom thatbigrock"

·Re-observation enableserrorcorrection

·Loop closure eliminatesaccumulated drift

## The Power of Constraints:

·Initial:“lam10meters fromlandmark”

·Later:“Nowlam12metersfromsame landmark”

·SLAMadjusts entire path history for global consistency

<!-- image-->

# The Power of Loop Closure

When RobotsRecognize:“l've Been Here Before”

The Critical Moment:

·Robot re-observesa previously seen landmark

·Creates apowerful constraint in the navigation system

·Enables correction of accumulated drift errors

## Example Scenario:

·Initial observation:“lam10 meters from that big rock"

·Afterexploration:“Nowlam12meters from thatsame rock"

·Dead reckoning estimate:15 meters (ERROR!)

## SLAM's Response:

·Detects the inconsistency

·Adjusts entire path history and landmark positions

·Achieves globally consistent solution

## Loop Closure Constraint

<!-- image-->

# Graph-SLAM:Modern Optimization

The Modern Revolution:

·Shiftfrom filtering problem tograph optimization

·Represents entire trajectory and mapasa connected graph

## Graph Structure:

·Nodes (Vertices):Robot poses+ landmark positions

·Edges (Constraints):Spatial relationships between nodes

·Each edge has error function and uncertainty

Global Optimization:

·Minimizes total error across entire graph

·Uses non-linear least-squares techniques

·Loopclosure corrections propagate backward

Result:Centimeter-levelaccuracyover kilometers

<!-- image-->  
Chapter6:Navigation&Autonomy

## Planetary Navigation Without GPS

## The Challenge:SLAMcorrectsdrift,but needsabsolute references forglobal coordinates

Three Techniques for Absolute Positioning:

## 1.Sun Sensing

·Takes image of sun at precise time

·Uses onboard ephemerismodel tocompare predictedvs.observed position

·Determinesabsolute heading (direction relative to true north)

## 2.Star Tracking

·At night,images the Martian sky

·ldentifies constellations using star catalog

·Determinesabsolute 3D orientation in space

## 3.Orbital Map Matching (Terrain Relative Navigation)

·Takes panoramic images of distant landscape

·Compares to high-resolution orbital maps

·Determines absolute (x,y) position with meter-level accuracy

·Example:Perseverance'ssafe landing in Jezero Crater

<!-- image-->

<!-- image-->  
Star Catalog Match3D Orientation

<!-- image-->

<!-- image-->  
（x，y) Position-→Map Matching

# Terrain Relative Navigation (TRN)

## Orbital Map Matching for Absolute Position

## The Process:

·Rover captures panoramic images of distant landscape -Mountains,craterrims,distinctive terrain features

·Onboard computercompares images to orbital maps -High-resolution satellitedata (e.g.,MarsReconnaissance Orbiter) -Patternmatchingalgorithms identify landmarks

·Systemdeterminesabsolute(x,y) position -Achievesmeter-levelaccuracyonplanetarysurface -Provides global coordinates for mission planning

## Real-World Success:

·Perseverance'scritical safe landing in Jezero Crater

·Enables precise navigation to scientific targets

<!-- image-->  
OrbitalMap View

## Path Planning: Strategy for Safe Travel

Goal:Findasafe,feasible,and efficient route fromstart point to goal point

Key Factors to Consider:

·Distance: Minimize travel time and path length

·Terrain Traversability:Avoid obstacles,steep slopes,and hazards

·Energy Consumption: Optimize power usage for mission longevity

·Mission Risk:Balance exploration goals with safety requirements

The Challenge:

·Multi-objective optimization problem

·Real-time decision making in unknown environments

·Balancing competing priorities for mission success

<!-- image-->

## The A\* Search Algorithm

## The Workhorse of Intelligent Navigation

Historical Context:

· Invented in1968 forShakey the Robot

·Graph traversal algorithm for grid-based worlds

·Finds the lowest-cost path intelligently

## Core Principle:

Cost Function: f(n) = g(n) + h(n)

· g(n): Actual cost from start to node n

· h(n): Heuristic (estimated) cost to goal

·Always expands node with lowest f(n) value

## MarsRover CostFactors:

·Terrain traversability (slopes,rocks,sand)

·Energy consumption (uphill driving)

·Risk assessment (cliffs,hards)

<!-- image-->

Benefit: Inteligently explores promising paths,avoiding brute-force search

## Solved Problem:A\*for Rover Traverse

Problem:Navigate 4x4 grid from   
Start (0,0) to Goal (3,3)   
Grid Cost Values:   
[1,1,5,1]   
[1，1,5,1]   
[1,9,9,1]   
[1，1,1,1]

Legend:

·1= Low cost (safe terrain)

·5=Moderate cost

·9= High cost (hazard zone)

<!-- image-->

OptimalPath:(0,0）→(0,1)→（0,2)→0,3)→(1,3)→(2,3）→(33) Total Cost:1+1+1+1+1+1=6

KeyInsight:A\*avoids high-cost hazards(9s) byfinding alternativeroutesthatminimizetotal traversal cost.

# Sampling-Based Planners:RRT and PRM

Overcoming the“Curse of Dimensionality”

·Challenge: Grid-based $\mathsf { A } ^ { \star }$ too expensive forhigh-dimensional problems

·Example:7-DOF robotic arm in 3D space

Rapidly-exploring Random Tree (RRT):

·Grows tree of valid configurations from start point

·Quickly explores large,open spaces

·Biased to grow towards unexplored areas

·Efficentlyfindsapath to goal

Probabilistic Roadmap (PRM):

·Scatters thousands of random points in valid space

·Connects nearby nodes to create roadmap graph

·Searches graph for shortest path

Applications:

·Standard for Canadarm2 maneuvering

Perseverancearm movement planning

<!-- image-->

# Hazard Detection and AutoNav

## The "Think-then-Drive"Philosophy

LessonLearned:Spiritrover'snear-disasterin "Tartarus"sand

## AutoNav Process:

·Use stereo camerasto build local 3D terrain maps

·Analyzemapsto identifythree critical hazards: -Obstacles:Rocks too large to drive over -Slopes:Terrain toosteep forsafe traverse -Drop-ofs:Crateredgesand clifffaces

Iterative SafetyProtocol:

·Drive short distances (1-2 meters)

·Stopand capture new stereo images

·Re-analyze hazardsand plan next segment

·Repeat process forcontinuous safe navigation

Result: Perseverance drives upto 200 meters per day withminimal humansupervision

<!-- image-->  
Chapter6:Navigation&Autonomy

## Visual Servoing for Manipulation

## Eye-Hand Coordination for Robots

## Definition:

·Using camera feedback to directly control robotic armmotion

·Camera onend-effector observes visual target onobject

## The Process:

·Algorithmcalculates“error”betweentarget's currentanddesiredappearance

Commandsarmtomove toreduce thiserrorto zeroinimageplane

·Creates highly robust closed-loop control

## Critical Space Applications:

·Capturing free-floating cargo vehicles inorbit

Spacecraftdocking operations

·On-orbit refueling and repair missions

·Delicate ISS robotic arm operations

<!-- image-->

# Conclusion: The Mind of the Explorer

## The Cognitive Revolution in Space Robotics

·Localization& Mapping:Building understanding of unknown worlds

·Path Planning: Intelligent decision-making for safe navigation

·Computer Vision:The eyes that enable perceptionand interaction

·SLAM:The foundation that makesautonomous exploration possible

## From Remote Control to True Autonomy:

·Robots now actas independent field geologists

·Making critical decisions millionsof kilometers from Earth

·Perseverance exemplifies this transformation in action

## The Future:Connecting Sensors to Intelligence

·These algorithms form the‘nervous system'of space robots

·Linking perception to planning to action

·Enabling humanity's reach into the cosmos

<!-- image-->