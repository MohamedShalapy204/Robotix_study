# Sheet 1: Fundamentals of Space Robotics

An Introduction to the Core Principles of Robotic Exploration

Advanced Robotics for Space Missions

Prof. Khaled Y. Youssef

# Table of Contents

Part I: Essay Questions

Part II: Problems

Part III: Game Questions

# Part I: Essay Questions

## Question 1: The Historical Context of Robotics

Drawing from the course material, trace the historical evolution of robotics from ancient concepts to the birth of programmable machines. Discuss at least three distinct historical examples (e.g., mythological, early mechanical, programmable) and explain the key conceptual leap made by the Jacquard Loom in 1801.

## Question 2: The Autonomy Imperative in Space Exploration

Explain why autonomy is considered a "survival requirement" for modern planetary exploration, particularly for missions to Mars. Discuss the role of communication delays, using specific time-delay figures mentioned in the slides. Contrast this with a mission where teleoperation would be feasible, such as operating a rover on the Moon.

<!-- image-->  
The significant one-way communication delay to Mars necessitates autonomous operation.

## Question 3: Designing for the Void

Describe the three primary environmental hazards of space discussed in the lectures: vacuum, thermal extremes, and radiation. For each hazard, explain its physical effects on a robotic system and provide at least one specific mitigation strategy that engineers employ to ensure mission survival.

## Question 4: The Mathematical Pillars of Robotics

Explain the distinct roles of Linear Algebra, Calculus, and Probability & Statistics in the field of space robotics. For each mathematical pillar, provide a specific example of how it is applied (e.g., what it is used to model, calculate, or solve).

## Question 5: Seeing in 3D

Compare and contrast LiDAR and Stereo Vision as technologies for depth perception in robotic systems. Describe the fundamental operating principle of each (Time-of-Flight vs. Triangulation) and discuss one advantage and one potential limitation for each technology in the context of planetary navigation.

# Part II: Problems

## Problem 1: 2D Coordinate Transformation

A Mars rover's body frame {B} is located at position $( \mathbf { x } { = } 5 , \mathbf { y } { = } 1 )$ in the world frame {W} and is rotated $4 5 ^ { \circ }$ counterclockwise (CCW) relative to {W}. The rover's camera frame {C} is located at (x=1, y=0) within the body frame {B}, with no relative rotation. A scientifically interesting rock is identified at coordinates (2, 1) in the camera frame {C}.

Using homogeneous transformation matrices, calculate the coordinates of the rock in the world frame {W}. Show all your steps, including the setup of individual transformation matrices and the final chained multiplication. (Note: sin(45°) ≈ 0.707, cos(45°) ≈ 0.707).

<!-- image-->  
A network of coordinate frames describing a rover's state.

## Problem 2: Quintic Polynomial Trajectory Planning

A joint on a robotic arm needs to move from an initial angle of $2 0 ^ { \circ }$ to a final angle of $8 0 ^ { \circ }$ in 5 seconds. To ensure smooth motion, the trajectory must start and end with zero velocity and zero acceleration. Determine the coefficients $( \mathsf { a } _ { 0 } , \mathsf { a } _ { 1 } , \mathsf { a } _ { 2 } , \mathsf { a } _ { 3 } ,$ $\mathtt { a } _ { 4 } , \mathtt { a } _ { 5 } )$ for the quintic polynomial $\theta ( \mathrm { t ) = a _ { 5 } t ^ { 5 } + a _ { 4 } t ^ { 4 } + a _ { 3 } t ^ { 3 } + a _ { 2 } t ^ { 2 } + a _ { 1 } t + a _ { 0 } }$ that describes this motion. Write down the final trajectory equation.

# Part II: Problems (Continued)

## Problem 3: Bayesian Rock Classification

A rover's geological assessment software is trying to classify a rock. Based on the surrounding terrain, the prior belief is that the probability of the rock being Basalt is 60%, i.e., P(IsBasalt) = 0.6. The rover uses a spectrometer to gather more evidence. The spectrometer has the following characteristics:

If the rock is truly Basalt, the sensor correctly reports "Basalt" with 90% probability. (P(Sensor="Basalt" | IsBasalt) = 0.9)

If the rock is NOT Basalt, the sensor incorrectly reports "Basalt" with 20% probability. (P(Sensor="Basalt" | NotBasalt) = 0.2)

The spectrometer takes a measurement and reports "Basalt". Using Bayes' theorem, calculate the updated (posterior) probability that the rock is Basalt given this new evidence, P(IsBasalt | Sensor="Basalt"). How has the confidence in the classification changed?

## Problem 4: Motor and Gearbox Selection

An engineer is designing the wheel actuator for a new 1000 kg lunar rover. To overcome the terrain and drive the wheel, a torque of 200 Nm is required at the wheel axle. The selected high-reliability brushless DC (BLDC) motor can provide a continuous torque of 0.8 Nm.

1. Calculate the gear ratio required for a gearbox to connect the motor to the wheel axle to provide the necessary torque.   
2. List and briefly explain two engineering trade-offs associated with using a high-ratio gearbox in this application.

# Part III: Game Questions

## Game 1: Generations of Autonomy

Match the Generation of Autonomy (Column A) with its correct Description (Column B) and a corresponding Example (Column C).

<table><tr><td>Column A: Generation</td><td>Column B: Description</td><td>Column C: Example</td></tr><tr><td>1. Teleoperation humans.</td><td>A. Robot plans its own path to high-level goals given by</td><td>i. Sojourmer Rover</td></tr><tr><td>2. Supervised Control</td><td>B.Direct, real-time human control, often with a joystick.</td><td>ii. Modern Mars Rovers (e.g., Perseverance)</td></tr><tr><td>3.Goal-Directed Autonomy</td><td>C. Human provides high-level commands (e.g. &quot;go forward 5 meters&quot;), robot executes.</td><td> iii. Canadarm</td></tr></table>

Your Answer (e.g., 1-B-iii):

2 -

3 -

## Game 2: Name the Hazard!

For each scenario described below, identify the specific space environment phenomenon at play and name one common mitigation strategy.

1. Scenario A: After months in orbit, the rover's main camera lens has become cloudy, reducing image quality. An analysis shows a thin film of condensed material has coated the lens.

Phenomenon:

Mitigation:

2. Scenario B: During a maintenance operation, an astronaut notices that two clean, uncoated aluminum brackets have become stuck together after being in contact in the vacuum of space. They cannot be separated without significant force.

Phenomenon:

Mitigation:

3. Scenario C: The rover's main computer suddenly reboots without command. Analysis of telemetry shows that a single memory bit in a critical register was flipped from a 0 to a 1, likely by a high-energy particle.

Phenomenon:

Mitigation:

## Sheet 1: Fundamentals of Space Robotics

Prof. Khaled Y. Youssef

## Part I: Essay Questions

## Answer 1: The Historical Context of Robotics

The concept of robotics has evolved significantly over centuries, from mythological dreams to tangible, programmable machines. This evolution can be traced through several key stages:

Mythological/Ancient Concepts: Early ideas of artificial life appear in myths and legends. An example is Talos from Greek mythology, a giant bronze automaton built to protect the island of Crete. Another is the Golem of Prague from Jewish folklore, a clay figure animated to defend a community. These stories represent humanity's earliest dreams of creating autonomous, man-made beings.

Early Mechanical Automata: The transition from myth to mechanics began with intricate clockwork devices. A prime example is Al-Jazari's castle clock (1206), which featured robotic musicians that could play different tunes, making it one of the first programmable analog computers. Similarly, Leonardo da Vinci's mechanical knight (c. 1495) was designed to sit up, wave its arms, and move its head, demonstrating a sophisticated understanding of mechanical linkages and pulleys to mimic human motion.

The Birth of Programmable Machines: The crucial conceptual leap occurred with the Jacquard Loom in 1801. Before this, automation was hard-coded into the mechanics of a device. The Jacquard Loom introduced the idea of using punched cards to store instructions for weaving complex patterns. This was revolutionary because it separated the machine from the program. By changing the cards, the same loom could produce entirely different patterns without being physically rebuilt. This established the fundamental principle of modern computing and robotics: a physical system whose actions are controlled by stored, easily modifiable instructions.

## Answer 2: The Autonomy Imperative in Space Exploration

Autonomy is a "survival requirement" for planetary exploration, especially for Mars, primarily due to the immense communication delays. The one-way signal time between Earth and Mars can range from 4 to 24 minutes, resulting in a round-trip communication lag of 8 to over 48 minutes.

If a Mars rover were controlled via direct teleoperation (like a remote-controlled car), an operator on Earth would see an obstacle 4-24 minutes after the rover encountered it. The corrective command sent back would take another 4-24 minutes to arrive. In that time, the rover could have easily driven off a cliff, gotten stuck in sand, or damaged its hardware. Therefore, the rover must have on-board intelligence—autonomy—to perceive its environment (e.g., using stereo vision to identify rocks and slopes), make decisions (e.g., using algorithms like A\* to plan a safe path), and act on them in real-time without human intervention.

In contrast, a mission on the Moon would make teleoperation feasible. The Moon's proximity to Earth results in a round-trip communication delay of only about 2.5 seconds. This is short enough for an operator to react to hazards and guide the rover directly, as was done with the Soviet Lunokhod rovers in the 1970s.

## Answer 3: Designing for the Void

Space robots must be designed to withstand three primary environmental hazards:

1. Vacuum: The ultra-low pressure of space (e.g., $1 0 ^ { - 6 }$ Pa in LEO) causes several problems.

Effect: Outgassing, where trapped gases and volatile compounds in materials (like plastics, adhesives, and lubricants) are released. These compounds can condense on sensitive surfaces like camera lenses or thermal radiators, degrading their performance. Another effect is Cold Welding, where two clean, uncoated metal surfaces can spontaneously fuse together in the absence of an oxidizing atmosphere.

Mitigation: To counter outgassing, engineers use materials that pass ASTM E595 testing for low outgassing properties. For cold welding, they use dissimilar metals, solid lubricants $( \boldsymbol { \mathrm { e } } . \boldsymbol { \mathrm { g } } . , \boldsymbol { \mathrm { M o S } } _ { 2 } )$ , or special coatings.

2. Thermal Extremes: Without an atmosphere for convection, heat is only transferred via conduction and radiation. This leads to brutal temperature swings.

Effect: A robot can experience extreme temperatures, from over +120°C in direct sunlight to below -150°C in shadow. These swings can cause materials to become brittle, electronics to fail, and batteries to lose capacity.

Mitigation: Thermal management is a critical design driver. Strategies include using Multi-Layer Insulation (MLI) blankets to insulate components, radiators to shed excess heat, electrical heaters to keep components warm, and Radioisotope Heater Units (RHUs) for constant warmth.

3. Radiation: Space is filled with high-energy particles from cosmic rays and the sun.

Effect: Radiation causes two main types of damage. Total Ionizing Dose (TID) is the cumulative damage that gradually degrades electronic components over the mission's lifetime. Single Event Effects (SEEs) are caused by a single particle strike, which can flip a bit in memory (upset), cause a temporary short-circuit (latch-up), or even destroy a component.

Mitigation: Engineers use radiation-hardened ("rad-hard") electronic components, add physical shielding (e.g., aluminum), and implement redundant systems. Software mitigation includes using Error Correcting Code (ECC) memory to detect and correct bitflips.

## Answer 4: The Mathematical Pillars of Robotics

Linear Algebra: This is the language of geometry and space in robotics. It provides the tools to describe the position and orientation (pose) of a robot and its parts.

Example Application: Homogeneous Transformation Matrices (4x4 matrices) are used to represent the relationship between different coordinate frames (e.g., World Frame, Body Frame, Camera Frame). By multiplying these matrices, a robot can calculate the position of an object seen by its camera relative to its own body or to a fixed point on the planet's surface. This is fundamental to kinematics and mapping.

Calculus & Differential Equations: This is the mathematics of motion and change. It is used to describe how a robot's state evolves over time.

Example Application: Calculus is used for trajectory generation. By defining a path as a function of time (e.g., a quintic polynomial), we can use its derivatives to precisely control the position, velocity, and acceleration of a robotic arm's joint, ensuring smooth, non-damaging motion. Differential equations, like the Euler-Lagrange equation, are used to model the robot's dynamics— how forces and torques ( τ ) relate to the robot's motion ( θ'' ).

Probability & Statistics: This is the framework for handling uncertainty. Space missions operate with imperfect information from noisy sensors and in unpredictable environments.

Example Application: Bayesian Inference is used to update the robot's belief about the world based on new sensor evidence. For example, a rover can update its belief about whether a rock is sedimentary or igneous after taking a spectrometer reading.

Algorithms like the Kalman Filter use probabilistic principles to fuse data from multiple noisy sensors (e.g., wheel odometry, IMU, visual odometry) to produce a single, optimal estimate of the robot's position and velocity.

## Answer 5: Seeing in 3D

LiDAR and Stereo Vision are two primary technologies for 3D perception in robotics.

LiDAR (Light Detection and Ranging):

Principle: It operates on the Time-of-Flight (ToF) principle. It emits a pulse of laser light and measures the time ( Δt ) it takes for the light to travel to an object, reflect, and return. The distance (d) is calculated using the formula ${ \sf d } = ( { \sf c } \star \Delta { \sf t } ) / 2$ , where 'c' is the speed of light. By scanning the laser, it builds a precise 3D point cloud of the environment.

Advantage: It provides highly accurate, direct depth measurements and works well in various lighting conditions, including darkness.

Limitation: Mechanical scanning LiDARs can be complex, expensive, and have moving parts that can be a failure point. They can also be susceptible to atmospheric interference (dust) and may struggle with highly reflective or absorptive surfaces.

Stereo Vision:

Principle: It mimics human binocular vision using two cameras separated by a known distance (the baseline, B). It identifies corresponding features in the images from both cameras and measures the difference in their horizontal positions (the disparity, d). The depth (Z) is then calculated through Triangulation using the formula $Z ~ = ~ \left( { \textsf { f } } ^ { \star } ~ { \mathsf { B } } \right) ~ / ~ { \mathsf { d } }$ , where 'f' is the camera's focal length.

Advantage: It is a passive sensor (it doesn't emit energy), is generally less expensive and complex than LiDAR, and provides rich color and texture information along with depth.

Limitation: Its performance is highly dependent on good lighting and the presence of texture in the scene (it struggles with uniform surfaces like a white wall). The accuracy of depth measurement decreases significantly for objects that are far away.

## Part II: Problems

## Answer 1: 2D Coordinate Transformation

The goal is to find the rock's position in the world frame, p_W , by chaining transformations: p_W = T_BW \* T_CB \* p_C .

Step 1: Define the initial point in its own frame.

p_C = [2, 1, 1] T

Step 2: Define the transformation from Camera {C} to Body {B}, TCB.

```python
T_CB = [[1, 0, 1], [0, 1, 0], [0, 0, 1]]
```

Step 3: Define the transformation from Body {B} to World {W}, TBW.

This involves a rotation of +45° and a translation of (5, 1).

The rotation matrix RBW is: [[cos(45), -sin(45)], [sin(45), cos(45)]] = [[0.707, -0.707],   
[0.707, 0.707]] .

The translation vector tBW is [5, 1] T .

Combining into a homogeneous matrix:

```python
T_BW = [[0.707, -0.707, 5], [0.707, 0.707, 1], [0, 0, 1]]
```

Step 4: Chain the transformations and calculate the final position.

First, find the rock's position in the body frame: p_B = T_CB \* p_C

```python
p_B = [[1, 0, 1], [0, 1, 0], [0, 0, 1]] * [2, 1, 1] T = [(1*2 + 0*1 + 1*1), (0*2 +
1*1 + 0*1), 1] T = [3, 1, 1] T
```

Next, transform this point to the world frame: p_W = T_BW \* p_B

```python
p_W = [[0.707, -0.707, 5], [0.707, 0.707, 1], [0, 0, 1]] * [3, 1, 1] T
x_W = (0.707 * 3) + (-0.707 * 1) + (5 * 1) = 2.121 - 0.707 + 5 = 6.414
y_W = (0.707 * 3) + (0.707 * 1) + (1 * 1) = 2.121 + 0.707 + 1 = 3.828
```

The coordinates of the rock in the world frame {W} are approximately (6.41, 3.83).

## Answer 2: Quintic Polynomial Trajectory Planning

We need to solve for the coefficients of θ(t) given six boundary conditions.

Step 1: Define boundary conditions.

```awk
Initial conditions $( \mathrm { t } = 0 ) \colon \theta ( 0 ) { = } 2 0 ^ { \circ } , \theta ^ { \prime } ( 0 ) { = } 0 , \theta ^ { \prime \prime } ( 0 ) { = } 0 .$
```

Final conditions (t=5): θ(5)=80°, θ'(5)=0, θ''(5)=0.

Step 2: Apply initial conditions to find $\mathbf { a } _ { \mathbf { 0 } } , \mathbf { a } _ { \mathbf { 1 } } , \mathbf { a } _ { 2 } .$

$$
\theta ( \mathrm { t ) = a _ { 5 } t ^ { 5 } + a _ { 4 } t ^ { 4 } + a _ { 3 } t ^ { 3 } + a _ { 2 } t ^ { 2 } + a _ { 1 } t + a _ { 0 } }
$$

$$
\theta ^ { \prime } ( \mathrm { t } ) = 5 \mathsf { a } _ { 5 } \mathrm { t } ^ { 4 } + 4 \mathsf { a } _ { 4 } \mathrm { t } ^ { 3 } + 3 \mathsf { a } _ { 3 } \mathrm { t } ^ { 2 } + 2 \mathsf { a } _ { 2 } \mathrm { t } + \mathsf { a } _ { 1 }
$$

```javascript
θ''(t) = 20a5t 3  + 12a4t 2  + 6a3t + 2a2
```

At t=0:

θ(0) = a0 = 20

$$
\mathbf { \partial } \bullet \mathbf { \partial } \Theta ( 0 ) = \mathbf { a } _ { 1 } = 0
$$

$$
\bullet \enspace \theta " ( 0 ) = 2 \mathtt { a } _ { 2 } = 0 \Rightarrow \mathtt { a } _ { 2 } = 0
$$

Step 3: Set up system of equations for ${ \bf a } _ { 3 } , { \bf a } _ { 4 } , { \bf a } _ { 5 }$ using final conditions.

We have Δθ = 80 - 20 = 60 and T = 5. The simplified equations are:

$$
1 . \ 0 ( 5 ) = { \tt a } _ { 5 } ( 5 ) ^ { 5 } + { \tt a } _ { 4 } ( 5 ) ^ { 4 } + { \tt a } _ { 3 } ( 5 ) ^ { 3 } + 2 0 = 8 0 \Rightarrow 3 1 2 5 { \tt a } _ { 5 } + 6 2 5 { \tt a } _ { 4 } + 1 2 5 { \tt a } _ { 3 } = 6 0
$$

$$
2 . \ \theta ^ { \prime } ( 5 ) = 5 \mathsf { a } _ { 5 } ( 5 ) ^ { 4 } + 4 \mathsf { a } _ { 4 } ( 5 ) ^ { 3 } + 3 \mathsf { a } _ { 3 } ( 5 ) ^ { 2 } = 0 \Rightarrow 3 1 2 5 \mathsf { a } _ { 5 } + 5 0 0 \mathsf { a } _ { 4 } + 7 5 \mathsf { a } _ { 3 } = 0
$$

$$
3 . \ \Theta ^ { \ " } ( 5 ) = 2 0 \mathsf { a } _ { 5 } ( 5 ) ^ { 3 } + 1 2 \mathsf { a } _ { 4 } ( 5 ) ^ { 2 } + 6 \mathsf { a } _ { 3 } ( 5 ) = 0 \Rightarrow 2 5 0 0 \mathsf { a } _ { 5 } + 3 0 0 \mathsf { a } _ { 4 } + 3 0 \mathsf { a } _ { 3 } = 0
$$

Step 4: Solve the system of equations.

Solving this system yields:

$$
\mathfrak { a } _ { 3 } = 1 0 ^ { * } \left( 8 0 \mathrm { - } 2 0 \right) / 5 ^ { 3 } = 6 0 0 / 1 2 5 = 4 . 8
$$

$$
\mathsf { a } _ { 4 } = - 1 5 * ( 8 0 - 2 0 ) / 5 ^ { 4 } = - 9 0 0 / 6 2 5 = - 1 . 4 4
$$

$$
\mathsf { a } _ { 5 } = 6 \ast ( 8 0 - 2 0 ) / 5 ^ { 5 } = 3 6 0 / 3 1 2 5 = 0 . 1 1 5 2
$$

The coefficients are: $\mathbf { a } _ { 0 } \mathrm { = } 2 0 , \mathbf { a } _ { 1 } \mathrm { = } 0 , \mathbf { a } _ { 2 } \mathrm { = } 0 , \mathbf { a } _ { 3 } \mathrm { = } 4 . 8 , \mathbf { a } _ { 4 } \mathrm { = - } 1 . 4 4 , \mathbf { a } _ { 5 } \mathrm { = } 0 . 1 1 5 2 .$

The final trajectory equation is: $\mathbf { \theta } \mathbf { \theta } \mathbf { ( t ) } = \mathbf { 0 . 1 1 5 2 t } ^ { 5 } - 1 . 4 4 \mathrm { t } ^ { 4 } + 4 . 8 \mathrm { t } ^ { 3 } + 2 \mathbf { 0 } .$

## Answer 3: Bayesian Rock Classification

We use Bayes' theorem: P(H|E) = [P(E|H) \* P(H)] / P(E), where H is the hypothesis "IsBasalt" and E is the evidence "Sensor=Basalt".

Step 1: List the known probabilities.   
Prior probability: P(H) = P(IsBasalt) = 0.6   
Therefore, P(¬H) = P(NotBasalt) = 1 - 0.6 = 0.4   
Likelihoods (sensor characteristics):   
P(E|H) = P(Sensor="Basalt" | IsBasalt) = 0.9   
P(E|¬H) = P(Sensor="Basalt" | NotBasalt) = 0.2   
Step 2: Calculate the total probability of the evidence, P(E).   
Using the Law of Total Probability: P(E) = P(E|H)P(H) + P(E|¬H)P(¬H)   
P(E) = (0.9 \* 0.6) + (0.2 \* 0.4)   
P(E) = 0.54 + 0.08 = 0.62   
Step 3: Apply Bayes' theorem to find the posterior probability, P(H|E).   
P(H|E) = [P(E|H) \* P(H)] / P(E)   
P(H|E) = (0.9 \* 0.6) / 0.62   
P(H|E) = 0.54 / 0.62 ≈ 0.87097

The updated (posterior) probability that the rock is Basalt is approximately 87.1%. The confidence has increased significantly from the prior belief of 60% to a much more certain 87.1% after considering the sensor evidence.

## Answer 4: Motor and Gearbox Selection

1. Calculate the gear ratio.

The gear ratio is the ratio of the output torque to the input torque.

Gear Ratio = Required Wheel Torque / Motor Torque

Gear Ratio = 200 Nm / 0.8 Nm = 250

A gear ratio of 250:1 is required.

2. Engineering trade-offs.

Two major trade-offs for a high-ratio gearbox are:

Speed vs. Torque: Gearboxes trade speed for torque. A high 250:1 ratio means the output speed of the wheel will be 250 times slower than the motor's speed. This limits the rover's maximum velocity but is necessary to generate the required driving force.

Complexity and Reliability: A high gear ratio often requires multiple gear stages (a gear train). This increases the number of moving parts, overall mass, and complexity of the system. Each additional component is a potential failure point, which is a critical concern for space missions where repairs are impossible. This drives the need for extremely robust, custom-designed, and rigorously tested gearboxes.

(Other valid answers include Backlash, which is the "slop" or "play" in the gear train that can affect precise control, and Efficiency Loss, as some power (10-20% or more) is lost as heat due to friction in the gearbox.)

## Part III: Game Questions

## Answer 1: Generations of Autonomy

1 - B - iii

2 - C - i

3 - A - ii

Teleoperation is direct human control (B), exemplified by the original Canadarm (iii).

Supervised Control involves the robot executing high-level human commands (C), a technique used by the Sojourner Rover (i).

Goal-Directed Autonomy is when the robot plans its own path to achieve goals (A), which is characteristic of Modern Mars Rovers like Perseverance (ii).

## Answer 2: Name the Hazard!

1. Scenario A:

Phenomenon: Outgassing

Mitigation: Using low-outgassing materials qualified by ASTM E595 testing; including heaters to "bake out" and clear contaminants from sensitive surfaces.

2. Scenario B:

Phenomenon: Cold Welding

Mitigation: Using dissimilar metals for contact surfaces; applying solid lubricants (e.g., Molybdenum Disulfide - MoS2) or specialized coatings.

## 3. Scenario C:

Phenomenon: Single Event Effect (SEE), specifically a Single Event Upset (SEU).

Mitigation: Using radiation-hardened processors; implementing Error Correcting Code (ECC) memory; using redundant computer systems (e.g., three computers that vote on the correct result).