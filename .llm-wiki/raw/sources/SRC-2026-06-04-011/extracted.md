## Chapter 5: Kinematics & Dynamics

The Mathematics of Robotic Motion From Poses to Forces in Space Missions

<!-- image-->

Advanced Robotics for Space Missions   
Prof.KhaledY.Youssef   
ProfessorofSaceCommunications,N,gyt   
For Undergraduate Students

<!-- image-->

## The Importance of Kinematics and Dynamics

·Mathematical Precision is Paramount

- Millimeter errors can be catastrophic in space

- No room for approximation in mission-critical tasks

·Remote Operation Requirements

-Accuratemodels needed for Earth-based control

- Communication delays demand predictive accuracy

· Safety and Collision Avoidance

- Protecting expensive equipment and astronauts

-Precise trajectory planning prevents disasters

·Power Resource Management

- Optimal motion planning conserves limited energy

-Efficient algorithms extend mission duration

<!-- image-->

# Distinguishing Kinematics from Dynamics

## KINEMATICS

The Geometry of Motion

·Focus:Poitiatiloity acceleration

· Ignores: Forces and torques

·Tools: Linear Algebra,Geometry Trigonometry

·Questions Answered: -Whereismyend-effector? -What joint anglesreach this target?

· Example: Forward & Inverse Kinematics

## DYNAMICS

The Physics of Motion

· Focus: Forces,torques,massntia

· Includes: All physical properties

·Tools: Calculus, Differential Equations, Physics

·Questions Answered: -What torquescreate thismotion? -Howmucheffort isrequired?

· Example: Motor torque calculations

## Forward Kinematics: Predicting End-Effector Pose

## Definition:

· Given joint variables $( \theta _ { 1 } , \theta _ { 2 } , \theta _ { 3 } . . . )$ ,calculate end-effector position and orientation

Key Characteristics:

·Direct calculation - no guesswork required

· Chain of geometric transformations

· Systematic approach using link geometry Why It's 'Easier':

·Forward direction follows natural flow

· Each transformation builds on the previous

·Deterministic outcome for any input

'If you have the ingredients and recipe, forward kinematics tells you the final dish'

<!-- image-->

## The Denavit-Hartenberg (DH) Convention

A systematic procedure to assign coordinate frames using four standardized parameters

The Four DH Parameters (for ink i relative to i-1):

1.ai (Link Length) Distance between $Z _ { i - 1 }$ and $Z _ { \mathrm { i } }$ axes, measured along $x _ { i }$

2.αi(Link Twist) Anglebetween $Z _ { i - 1 }$ and $Z _ { \mathrm { i } }$ axes, measured about $x _ { i }$

3. di(Joint Offset) Distance between $x _ { i - 1 }$ and $x _ { i }$ axes, measured along $Z _ { i - 1 }$ \*Variable for prismatic joints

4.0; (Joint Angle) Anglebetween $x _ { i - 1 }$ and $x _ { i }$ axes, measured about $Z _ { i - 1 }$ \*Variable for revolute joints

Universal Grammar

A standardized language for describing any robotic manipulator geometry

## Homogeneous DH Transformation Matrices

Matrix Structure: Combines 3x3 rotation matrix and 3x1 translation vector

$$
T _ { i } ^ { i - 1 } = \left[ \begin{array} { c c c c } { \cos ( \theta _ { i } ) } & { - \sin ( \theta _ { i } ) \cos ( \alpha _ { i } ) } & { \sin ( \theta _ { i } ) \sin ( \alpha _ { i } ) } & { a _ { i } \cos ( \theta _ { i } ) } \\ { \sin ( \theta _ { i } ) } & { \cos ( \theta _ { i } ) \cos ( \alpha _ { i } ) } & { - \cos ( \theta _ { i } ) \sin ( \alpha _ { i } ) } & { a _ { i } \sin ( \theta _ { i } ) } \\ { 0 } & { \sin ( \alpha _ { i } ) } & { \cos ( \alpha _ { i } ) } & { d _ { i } } \\ { 0 } & { 0 } & { 0 } & { 1 } \end{array} \right]
$$

·Each link creates one transformation matrix

·Matrix multiplication chains transformations

· Final result: $T _ { 0 } ^ { n } = T _ { 0 } ^ { 1 } \times T _ { 1 } ^ { 2 } \times T _ { 2 } ^ { 3 } \times . . . \times T _ { n - 1 } ^ { n }$

$$
[ M ] \times [ M ] \times [ M ]  \frac { [ \sin ( 1 + \cos ( 0 ) ) ] } { \cos ( 0 ) }
$$

## Solved Problem 5.1:3-Link Planar Arm

Problem: 3-link planar arm with revolute joints

· All Z-axes parallel $( a _ { \mathrm { i } } = 0 )$

· Link lengths: $L _ { 1 } , L _ { 2 } , L _ { 3 }$

· Find: End-effector position (x,y) and orientation

## Solution:

Final Position & Orientation:

$$
\mathsf { x } = \mathsf { L } _ { 1 } \mathsf { c o s } ( \Theta _ { 1 } ) + \mathsf { L } _ { 2 } \mathsf { c o s } ( \Theta _ { 1 } + \Theta _ { 2 } ) + \mathsf { L } _ { 3 } \mathsf { c o s } ( \Theta _ { 1 } + \Theta _ { 2 } + \Theta _ { 3 } )
$$

$$
y = L _ { 1 } \sin ( \theta _ { 1 } ) + L _ { 2 } \sin ( \theta _ { 1 } + \theta _ { 2 } ) + L _ { 3 } \sin ( \theta _ { 1 } + \theta _ { 2 } + \theta _ { 3 } )
$$

Orientation $= \theta _ { 1 } + \theta _ { 2 } + \theta _ { 3 }$

Key Insight: End-effector position is the vector sum of individual link contributions

<!-- image-->

## Inverse Kinematics: Determining Joint Requirements

## Definition:Given a desired end-effector position and orientation,findthesetofjointanglesrequiredto achieve it.

Key Challenges:

·Non-linearity

-Forward kinematics involves sines/cosines

-Makes inversion mathematically complex

·Multiple Solutions

- Several joint configurations can reach same target

-Example:'elbowup'vs'elbow down'

· No Solution Cases

-Target might be outside reachable workspace

<!-- image-->

## Why IK Matters:

·Task-Oriented Control

-Essential forcommands like'pick up thatrock'

-Enablesautonomousmission operations

· Real-Time Decision Making

- Robots must solve IK continuously

-Critical for space mission success

Analogy: You know the final dish; IK helps you figure out the ingredients and recipe to make it.

## Analytical Solutions and Pieper's Criterion

## Analytical IK Solutions

·Advantages:

-Extremely fast computation

-Precise,closed-form equations

-Preferred for real-time control

· Limitations:

- Only exist for specific geometries

-Complex derivation process

## Pieper's Criterion (1968)

· A 6-DOF arm has analytical solution when:

-Three consecutive revolute joint axes intersect at one point

- Creates a'spherical wrist’ configuration

·Solution Strategy:

-First 3 joints: Position the wrist center

- Last 3 joints: Orient the end-effector

<!-- image-->

## Solved Problem 5.2: 2-DOF Planar Arm

## Problem Setup:

·2-link planar arm: $L _ { 1 } = 1 . 0 \mathrm { m } , L _ { 2 } = 0 . 8 \mathrm { m }$

· Target position: $( x , y ) = ( 1 . 2 , 0 . 9 )$

·Find: Joint angles $\theta _ { 1 }$ and $\theta _ { 2 }$

## Solution Method: Law of Cosines

1. Calculate distance: $r = { \sqrt { ( x ^ { 2 } + y ^ { 2 } } } = { \sqrt { ( 1 . 4 4 + 0 . 8 1 ) } } = 1 . 5 \mathrm { { m } }$

2.Find $\theta _ { 2 }$ using Law of Cosines (two solutions)

3. Calculate $\theta _ { 1 }$ using geometry and atan2 function

## Results-Two Configurations:

·Elbow Up: $( \theta _ { 1 } , \theta _ { 2 } ) \approx ( 7 . 3 3 ^ { \circ } , 6 7 . 6 ^ { \circ } )$

·Elbow Down: $( \theta _ { 1 } , \theta _ { 2 } ) \approx ( 6 6 . 4 1 ^ { \circ } , - 6 7 . 6 ^ { \circ } )$

<!-- image-->

Key Insight: Multiple IK solutions exist-control systems must choose based on criterialike obstacle avoidance

## Numerical IK and the Jacobian Matrix

$$
\dot { x } = J ( \theta ) * \dot { \theta }
$$

End-effector velocity = Jacobian × Joint velocities

## When to Use:

· When analytical solutions don't exist

·For redundant manipulators (>6 DOF)

· Complex robot geometries

· Real-time control applications

## Iterative Process:

1. Calculate end-effector error (△x)

2. Compute current Jacobian J(0)

3. Estimate joint velocities: $\dot { \theta } = J ^ { - 1 } * \dot { x }$

4. Update joint angles: $\theta _ { n e w } = \theta _ { o l d } + \dot { \theta } * \Delta t$

5. Repeat until error < threshold

The Jacobian matrix contains partial derivatives showing how each joint contributes to end-effector motion

## Workspace Analysis: Reachable and Dexterous

Definition: The volume of space the robot's end-effector can reach

Types of Workspace:

## ·Reachable Workspace

-All points the end-effector can touch withat least one orientation

- Represents the largest possible reach

## · Dexterous Workspace

- All points reachable with any possible orientation

-More restrictive but task-oriented

## Key Factors:

·Link lengths and joint types

· Joint angle limitations

· Robot configuration constraints

## Mission Planning Importance:

· Can Canadarm2 reach this module?

·Can rover arm access this rock sample?

<!-- image-->

## Identifying and Avoiding Singularities

## Mathematical Definition:

· Jacobian matrix J(0) loses rank

·Determinant becomes $z e r o  J ^ { - 1 }$ undefined

·Robot loses degrees of freedom

## Critical Consequences:

·Numerical IK algorithms break down

· Infinite joint velocities required

·Robotbecomes unpredictable or'stuck'

·Mission-critical failure risk

## Common Singularity Types:

## Workspace Boundary:

· Arm fully extended or folded

·Reaching workspace limits

## Wrist Singularity (Gimbal Lock):

· Two joint axes become aligned

·Loss of rotational freedom

## Avoidance Strategies:

·Advanced trajectory planning

· Singularity detection algorithms

· Alternative path generation

## Fundamentals of Robotic Dynamics

$$
M ( \theta ) \ddot { \theta } + C ( \theta , \dot { \theta } ) \dot { \theta } + G ( \theta ) = \tau
$$

Key Components:

· M(0): Mass/lnertia Matrix

- Depends on robot configuration

- Accounts for link masses and inertias

· C(0,0)0: Velocity-Dependent Forces

- Centrifugal and Coriolis effects

- Arise from robot motion

· G(0): Gravity Forces

- Configuration-dependent

- Zero for orbital robots

· T: Joint Torques/Forces

- Actuator inputs (motors)

- Control system outputs

Goal: Predict robot response to forces and calculate required torques for desired motion

<!-- image-->

## The Euler-Lagrange Energy Formulation

The Energy Perspective on Dynamics ·Developed by Joseph-Louis Lagrange(1788) Focuses onkinetic(T)and potential(V) energy ·Systematic approach using energy principles

Lagrangian: $L = T - V$

Euler-Lagrange Equation:

$$
{ \frac { d } { d t } } ( { \frac { \partial L } { \partial { \dot { \theta } } _ { i } } } ) - { \frac { \partial L } { \partial \theta _ { i } } } ) = \tau _ { i }
$$

## Advantages:

· Deep physical insight

· Systematic derivation

·Elegant theoretical foundation

## Disadvantages:

· Complex symbolic equations

· Computationally expensive

· Impractical for real-time control

Essential for understanding but superseded by RNEA for practical applications

## Recursive Newton-Euler Algorithm (RNEA)

The Computational Miracle for Real-Time Control

·Problem Solved: Euler-Lagrange too slow for complex robots

· Computational Efficiency: Linear scaling O(n) with robot links

·Real-Time Capable: Suitable for modern robotic systems

<!-- image-->  
Two-Pass Recursive Process:

1. Forward Pass: Propagate motion down the chain

2. Backward Pass: Calculate required joint torques

## Actuator Selection: Motor and Gearbox

## Mars Rover Example

Problem: Mars rover wheel needs 80 Nm torque Motoravailable:0.5NmBLDCmotor

Solution:

·Gear Ratio =80 Nm ÷ 0.5 Nm= 160:1

· Motor Speed = 10 RPM× 160 = 1,600 RPM

Result: High-ratio gearbox required

<!-- image-->

## Engineering Trade-offs

·Speed vs. Torque -High ratios multiply torquebut reduce speed

·Mechanical Complexity -More gears =more failure points

·Precision Impact - backlash reduces positioning accuracy

·Thermal Management - Power losses generate heat in space

·Reliability Requirements - Space-grade components essential

# Spacecraft Attitude Control Principles

## The Challenge: Reorienting Without External Surfaces

## Reaction Wheels

·Internal flywheels spin up or down

·To turn spacecraft clockwise →spin wheel counter-clockwise

·Changes in wheel angular momentum cause opposite spacecraft rotation

·Drawback: Saturation at maximum wheel speed

·Requires periodic desaturation with thrusters

## Control Moment Gyroscopes (CMGs)

·Constantly spinning flywheels on gimbals

·Tilting gimbal changes angular momentum direction

·Produces powerful gyroscopic torque on spacecraft

·Much larger torques than reaction wheels

·Suitable for large structures (e.g., ISS)

<!-- image-->  
Reaction Wheel

<!-- image-->  
Control MomentGyroscope(CMG)

## Conclusion: Foundations for Autonomy

Key Takeaways from Chapter 5:

· Kinematics: The geometry of robot motion described by DH parameters and transformations

· Inverse Kinematics: Critical for task-oriented control with analytical vs. numerical solutions

· Workspace & Singularities: Understanding limitations and avoiding dangerous configurations

· Dynamics: The physics relating forces/torques to motion using mathematical models

· Space Applications: These foundations enable precise,autonomous operation in harsh environments

"The dance of a robot arm is mathematicsmade visible-every graceful curvea solution toequations,every precise stopavictory over uncertainty. Inspace,wherea millimeter error canmeandisaster，thismathematics isn't abstract theory;it's the difference between successand catastrophe."

<!-- image-->

Next: Chapter 6- Navigation & Autonomy: Building on these mathematical foundations for intelligent decision-making