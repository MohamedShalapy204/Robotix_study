## Advanced Robotics for Space Missions Chapter 2: Mathematical Foundations & Space Environment

<!-- image-->

<!-- image-->

<!-- image-->

<!-- image-->

ProfessorofSpaceCommunications,NS,Egypt |FormerBellLabsSubjectMaterEprt

## Chapter 2 Overview: The Language of Space

An introduction to how mathematics provides the framework for robot motion while physics governs survival in extreme space environments

## Mathematical Foundations

·Linear Algebra: Geometry of Robotics

·Calculus & Diferential Equations: Mathematics of Motion

·Probability& Statistics: Robotics in an Uncertain World

## Physics and Mechanics

·Orbital Mechanics: The Celestial Dance

· The Hostile Void: Space Environment Effects

· Dynamics and Control: Making RobotsMove in Space

<!-- image-->

## Linear Algebra: The Geometry of Robotics

Foundation of Robot Kinematics: Tools to describe position and orientation in 3D space

## Coordinate Frames Network

- World Frame: Fixed reference system (e.g.,on Mars surface)

- Body Frame: Attached to the robot's center

- Camera Frame: Origin at the camera lens

- Tool Frame: Attached to the end-effector (e.g., drilltip)

## Kinematics Goal

- Transform coordinates between frames

- Example: rock position in camera frame→world frame

Robots operate within interconnected coordinate frame networks

<!-- image-->

## Rotation Matrices and Homogeneous Transformations

## Rotation Matrices (R)

· 3×3 matrix representing 3D rotation

·Properties: Orthogonal $( R ^ { T } R = I )$ ,determinant = +1

·Transforms point $p _ { B }$ from frame {B} to $\{ A \} : p _ { A } = R _ { B A } \times p _ { B }$

## Homogeneous Transformation Matrices (T)

· 4x4 matrix combining rotationand translation: $T = \left[ { \begin{array} { l l } { R } & { t } \\ { 0 } & { 1 } \end{array} } \right]$

·Transforms homogeneous vector: ${ \binom { p _ { A } } { 1 } } = T _ { B A } \times { \binom { p _ { B } } { 1 } }$

· Allows chaining: $T _ { T o o l } ^ { W o r l d } = T _ { B o d y } ^ { W o r l d } \times \hat { T _ { A r m B a s e } ^ { B o d y } } _ { A r o o l } ^ { B o d y } \times \hat { \cdots } \times T _ { T o o l } ^ { W r i s t }$

## Quaternions

· 4-element vector: $q = w + x i + y j + z k$

<!-- image-->

# Algebra and Geometry of Matrix ↑A-Transformations

A Step-by-Step Guide to Rotation, Translation,and Geometric Operations

Understanding howmatrixmathematics providesaunified framework for geometric transformations in 2D and 3D space

<!-- image-->

## Introduction to Geometric Transformations

## What Are Geometric Transformations?

· Mathematical operations that move, rotate,resize, or reflect objects in space

·Preserve essential geometric properties likeanglesand relative distances

·Form the mathematical foundation for modern digital systems

## Key Properties:

· Linearity- Operations can be combined and scaled predictably

·Reversibility-Most transformations can be undone using inverse operations

· Composition - Multiple transformations can be chained together seamlessly

<!-- image-->

## Why Matrix Math?

Matrices provide a unified language for all geometric operations.Instead of separate formulas for each transformation,we use one p framework that computers can process efficiently.

## Linear Transformationsand 2D Rotation

· Rotation matrices are derived by observing how standard basis vectors transform

· Start with basis vectors: $\mathbf { e } _ { 1 } = ( 1 , 0 )$ and $\mathbf { e } _ { 2 } = ( 0 , 1 )$

· Apply rotation by angle θ counterclockwise

· New positions become the matrix columns

$$
R ( \theta ) = { \tiny \left[ \begin{array} { c c } { \cos \theta } & { - \sin \theta } \\ { \sin \theta } & { \cos \theta } \end{array} \right] } \quad ^ { \mathrm { { \scriptscriptstyle m } } }
$$

The first column shows where $\pmb { e } _ { 1 }$ goes, the second column shows where $\pmb { e _ { 2 } }$ goes

<!-- image-->

## Scaling, Shearing,and Reflection Linear Transformations Beyond Rotation

## Scaling Transformation

·Stretches or compresses along coordinate axes

·Matrix form: S(a,b) with factors a and b

· Example: S(2,1) doubles x-coordinate, keeps y unchanged

· Preserves shape proportions when a = b (uniform scaling)

## Shearing Transformation

· Slants the plane while preserving area

Horizontal shear tilts vertical lines

·Matrix keeps one axis fixed,shifts the other

· Creates parallelogram from rectangle

## Reflection Transformation

· Flips geometry across a line through origin

· Common reflections: over x-axis, y-axis, or y = x line

·Changes orientation (clockwise becomes counterclockwise)

·Preserves distances and angles

<!-- image-->

<!-- image-->

<!-- image-->

## The Need for Homogeneous Coordinates

## Problem Statement:

Linear transformations always fix the origin - they cannot perform translations

· Matrix multiplication $T ( \mathbf { x } ) = A x$ always maps origin to origin $T ( \mathbf { x } ) = A x$

· Rotation and scaling work perfectly around (0,0).

· Translation requires adding a constant vector - not matrix multiplication.

· Need a unified framework for ALL transformations.

## Solution - The Breakthrough: Embed 2D points into 3D space!

The Magic Formula: Point $( x , y )$ becomes vector $( x , y , 1 )$

<!-- image-->

Why This Works:

· 2D plane embedded as w= 1 slice in 3D space.

·Translation becomes linear in higher dimension.

· All transformations unified under matrix multiplication.

· Enables composition of complex operations.

<!-- image-->

<!-- image-->

## Matrix Math for Translation

Translation moves points without rotating or scaling them. In homogeneous coordinates, we embed 2D points into 3D space to make translation a linear operation.

## The Translation Matrix:

$$
T = { \left[ \begin{array} { l l l } { 1 } & { 0 } & { t _ { x } } \\ { 0 } & { 1 } & { t _ { y } } \\ { 0 } & { 0 } & { 1 } \end{array} \right] }
$$

· Convert 2D point $( x , y )$ to homogeneous form $( x , y , 1 )$

· Multiply by translation matrix

·Result: translated point $( x + t _ { x } , y + t _ { y } , 1 )$

## Practical Example:

Translate point (2,3)

$$
{ \left[ \begin{array} { l l l } { 1 } & { 0 } & { 4 } \\ { 0 } & { 1 } & { - 1 } \\ { 0 } & { 0 } & { 1 } \end{array} \right] } { \left[ \begin{array} { l } { 2 } \\ { 3 } \\ { 1 } \end{array} \right] } = { \left[ \begin{array} { l } { 6 } \\ { 2 } \\ { 1 } \end{array} \right] }
$$

New position: (6,2)

<!-- image-->

## Composition and Transformation Order Why Sequence Matters in Matrix Operations

Matrix multiplication is NOT commutative: $\mathbf { A } \times \mathbf { B } \neq \mathbf { B } \times \mathbf { A }$ This means transformation order directly affects the final result

## RotateThen Translate

· Step 1: Rotate shape around origin

Step2:Moverotated shape to new position

Result: Shape ends up in Position A

<!-- image-->

## Translate Then Rotate

Step1:Move shape to new position first

Step 2: Rotate around origin from new position

Result: Shape ends up in Position B(different!)

$$
\mathbf { T } \times \mathbf { R } \neq \mathbb { R } \times \mathbf { T }
$$

The order of matrix multiplication determines the final transformation

## Rotating About an Arbitrary Point

## The Three-Step Transformation Sequence

## Step 1: Translate to Origin

·Move the object so rotation point aligns with origin

·Apply translation matrix

$$
\mathbf { T } _ { 1 } = \mathbf { T } ( - p _ { x } , - p _ { y } )
$$

· This centers the rotation point at (0,0)

<!-- image-->

## Step 2: Perform Rotation

·Apply standard rotation matrix $\mathbf { R } ( \theta )$ about origin

· Object rotates around the desired point

· Use familiar rotation rathematics

<!-- image-->

## Step 3: Translate Back

· Return object to original coordinate system

·Apply translation matrix $\bar { \mathbf { T } _ { 2 } } = \mathbf { T } ( p _ { x } , p _ { y } )$

· Restores proper positioning

<!-- image-->

Key Insight: Complex rotations become simple through decomposition: $\mathbf { M } = \mathbf { T } _ { 2 } \cdot \mathbf { R } ( \theta ) \cdot \mathbf { T } _ { 1 }$

## Extending Transformations to 3D Space

## 4×4 Homogeneous Matrices

·3D points represented as $( x , y , z , 1 )$

·4×4 matrices enable translation in 3D

Bottom row preserves affine properties

Combines rotation and translation seamlessly

The 4x4 matrix structure:

$$
\begin{array} { r } { \left[ \left[ \begin{array} { l l l } { 1 } & { 1 } & { 2 } \\ { 2 } & { 3 } & { 3 } \\ { 0 \cdots } & { 0 } & { 0 } \\ { 0 } & { 0 } & { 0 } \end{array} \right] \right] ^ { - 1 } } \end{array}
$$

- Upper 3x3: rotation/scaling

- Last column: translation vector

- Bottom row: [0 00 1]

## Three Fundamental Rotations

·X-axis (Roll): Affects yand z coordinates

· Y-axis (Pitch): Affects x and z coordinates

·Z-axis (Yaw):Affects xand y coordinates

<!-- image-->

<!-- image-->

Any 3D rotation can be composed from these threeelementary rotations using Euler angles

## Real-World Applications and Conclusion

## ·Computer Graphics Pipeline

·Model-View-Projection (MVP)transforms objects from local space to screen

·Millions of vertices processed through matrix operations every frame

·Powers modern video games,films,and virtual reality experiences

## ·Robotics and Animation

·Joint rotations modeled as transformation matrices around pivot points

·Forward and inverse kinematicssolved throughmatrix composition

·Enables precise robotic control and lifelike character animation

## ·The Power of Matrix Mathematics

· Unified framework for allgeometric operations

·Unified framework for all geometric operations

· Efficient computation through matrix multiplication

·Foundation for simulating our dynamic,three-dimensional world

<!-- image-->

From rendering virtual worlds to controlling robotic arms,transformation matricesare the mathematical foundation thatbrings digitalmotion tolife

## Rotation Matrices and Homogeneous Transformations

## Rotation Matrices (R)

· 3×3 matrix representing 3D rotation

·Properties: Orthogonal $( R ^ { T } R = I )$ ,determinant = +1

· Transforms point $p _ { B }$ from frame $\{ B \} \tan \{ A \} : p _ { A } = R _ { B A } \times p _ { B }$

## Homogeneous Transformation Matrices (T)

国

· 4×4 matrix combining rotation and translation: $T = \left[ { \begin{array} { l l } { R } & { t } \\ { 0 } & { 1 } \end{array} } \right]$

·Transform,homogeneous vector: ${ \left[ \begin{array} { l } { p _ { A } } \\ { 1 } \end{array} \right] } = T _ { B A } \times { \left[ \begin{array} { l } { p _ { B } } \\ { 1 } \end{array} \right] }$

· Allows chaining: $T _ { T o o l } ^ { W o r l d } = T _ { B o d y } ^ { W o r l d } \times \hat { T _ { A r m B a s e } ^ { B o d y } } _ { A s e m } ^ { B o d y } \times \hat { \cdots } \times T _ { T o o l } ^ { W r i s t }$

<!-- image-->

## Quaternions

· 4-element vector: $q = w + x i + y j + z k$

·Represent 3D orientation without “gimbal lock"singularities

· Computationally efficient and robust for spacecraft attitude control

<!-- image-->

## Solved Problem 2.1: 2D Coordinate Transformation

Problem:Arover'sbodyframe{B}isat (x=2，y=3)inworldframe{W}，oated $3 0 ^ { \circ }$ CCW.Its cameraframe{C}sat（0.5，0）in{B}norotation).Arocisat(1.5)in{C.Fo's position in {W}.

## 1. Define Transformations:

$p _ { \mathtt { C } } = [ 1 , 0 . 5 , 1 ] ^ { \mathtt { T } }$ (homogeneous rock in camera frame)

. $\boldsymbol { \mathsf { T } } _ { \mathtt { C B } }$ (Camera to Body - pure translation)

· $T _ { B W }$ (Body to World - rotation and translation)

2. Chain Transformations:

· $T _ { C W } = T _ { B W } + T _ { C B }$

3. Apply Transformation:

$p _ { W } = T c w ^ { \star } p _ { \mathsf { C } }$

<!-- image-->

Answer: The rock is located at approximately (3.05, 4.18) in the world frame.

This demonstrates how linear algebra translates local sensor readings into a global map.

## Calculus and Differential Equations: Motion

Using derivatives to describe the evolution of robot pose, focusing on velocity, acceleration,and the importance of minimizing jerk for smooth motion

## Derivatives for Kinematics

· Position (p): Robot's location

· Velocity (v): Rate of change of position, v = dp/dt

· Acceleration (a): Rate of change of velocity, $\mathsf { a } = \mathsf { d v } / \mathsf { d t } = \mathsf { d } ^ { 2 } \mathsf { p } / \mathsf { d t } ^ { 2 }$

· Jerk (i): Rate of change of acceleration,j = da/dt

## Key Insight

·Minimizing jerk ensures smooth, non-damaging motions

Trajectory Generation: Quintic polynomials allow specification of position,velocityandaccelerationatstartandendpoints

<!-- image-->