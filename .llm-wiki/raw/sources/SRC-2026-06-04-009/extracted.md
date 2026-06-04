## PHYSICS AND MECHANICS FOR SPACE ROBOTICS

Chapter 3

Foundations for Undergraduate Students

$$
\angle 2 = \frac { ( 9 0 ^ { \circ } ) } { \angle 2 }
$$

# Chapter Overview & Learning Objectives

## Introduction: The Rules of the Cosmic Game

A robot in space plays by a fundamentally different set of rules than one on Earth.The extreme conditions profoundly influenceevery design choice.

## Learning Objectives:

· Understand the principles of orbital mechanics and spacecraft trajectory

·Identify the major hazards of the space environment (vacuum, thermal extremes,radiation)

·Learn how these hazards impact robotic design and material selection

· Grasp the basics of dynamics and controlfor motion in microgravity

·Recognize the specialized materials and actuators required for space applications

<!-- image-->

## Part 1: Orbital Mechanics - The Celestial Dance

## Orbital Mechanics: Getting Around in Space

The study of motion under the influence of gravity. Essential for geting satellites into orbit, traveling between planets,and performing rendezvous maneuvers.

## Key Concepts:

·Gravity's Influence: All objects in space are constantly affected by gravitational forces

· Orbital Trajectories: Understanding eliptical and circular paths is crucial

Fuel Efficiency: Minimizing fuel consumption is paramount for mission longevity

<!-- image-->

# The Hohmann Transfer: The Efficient Path

## Hohmann Transfer:The Most Fuel-Efficient Orbital Transfer

Conceivedby Walter Hohmann in1925,this is themost energy-efficient waytomovea spacecraft between two circular,coplanar orbits.

## How it Works:

1.Burn1(PeriapsisBurn):At the initial,lower orbit,a prograde burn (in direction of motion) pushes the spacecraft intoanelliptical transferorbit.

2. Transfer Orbit: The eliptical path takes the spacecraft fromthe initial orbittothedesired final orbit.

3. Burn 2(Apoapsis Burn): At the highest point of the transfer orbit (apoapsis),another prograde burn circularizes the orbit at the new,higher altitude.

<!-- image-->

# Solved Problem 3.1: Hohmann Transfer from Low Earth Orbit (LEO) to Geosynchronous Orbit (GEO)

## Calculating the energy required for a significant orbital change

## Problem Statement

·Howmuch velocity change (△v) is needed to transfer a satellite fromLEO (altitude\~300km) to GEO (altitude\~35,786 km)？

·Earth Radius (Re)≈6,371 km

·Gravitational Parameter (u)398,600 km³/s²

## Solution Steps

1. Calculate radi of initial (r1) and final (r2) orbits

2. Determine semi-major axis (a) of the transfer ellipse

3. Calculate velocities at periapsisand apoapsis for both orbits

4.Compute △v for Burn 1 and Burn 2

5. Sum the △v values

## Result

A total velocity change of 3.89 km/s (or 3890 m/s) is required

<!-- image-->

## Rendezvous and Docking Precision

## The Delicate Dance

Counter-Intuitive Orbital Mechanics:

· To Catch Up: You DON'T speed up directly. A prograde burn raises your orbit, increasing orbital period and making you slower relative to the target

· The Trick: Perform a retrograde burn to lower your orbit.This shortens your orbital period,allowing you to approach the target from behind and below

·Final Approach: Once close, precise thruster firings (or roboticarm maneuvers) match relative velocitiesand positions for docking

<!-- image-->

More than just matching orbits,it's about matching position and velocity with another object

# Part 2: The Hostile Void - Space Environment Effects

## The Hostile Void: Relentless and Unforgiving Hazards

Space is not empty; it's filled with extreme conditions that robotic systems must endure.

## Major Hazards:

1. Vacuum Effects: The near-perfect absence of atmosphere

2. Thermal Extremes: Drastic temperature swings between sun and shadow

3. Radiation: Constant bombardment by highenergyparticles

## Design Philosophy:

Robotic systems must be designed from the grioind up to survive decades of exposure to these conditions.Failure is often mission-ending.

<!-- image-->

# Vacuum Effects: Outgassing & Cold Welding

## Vacuum Effects:The Absence of Air

The near-perfect vacuum (10-6 Pa in LEO, 10-13 Pa in deep space) creates unique challenges.

## Key Phenomena:

## Outgassing:

·Materials (plastics,adhesives,lubricants) slowly release trapped volatilecompounds

·Problem: These compounds can condense on sensitive surfaces (lenses,radiators),degrading performance

·Mitigation: Use low-outgassing materials (ASTM E595 standards)

## Cold Welding:

·Clean,smooth metal surfaces can spontaneously fuse in vacuum if brought into contact

·Problem: Critical for mechanisms like latches and bearings

·Mitigation: Use dissimilar metals, solid lubricants, special coatings

## Heat Transfer:

·No convection; heat only transfers via conduction and radiation

·Problem:Makes thermal management a primary design driver

<!-- image-->

# Thermal Extremes and Management Battling Temperature Swings

## Examples:

· Lunar Surface: $+ 1 2 7 ^ { \circ } C$ (day) to -173C (night)-a $3 0 0 ^ { \circ } \mathsf { C }$ swing!

· Mars: $+ 2 0 \%$ (day) to -125C (night)

## Thermal Control Solutions:

·Multi-Layer Insulation (MLl): High-tech “space blankets"for passive thermal isolation

Radiators: Surfaces with high emissivity (e.g., white paint) to shed waste heat into space

·Heaters:Electrical resistance heaters or Radioisotope Heater Units (RHUs) to keep components above minimum survival temperatures during cold periods

<!-- image-->  
Satellitewith MLI Thermal Protection

# Radiation: The Silent Killer

Space is permeated by energetic particles from the Sun,Earth's magnetic field,and cosmic rays.

## Types of Radiation Damage:

1. Total lonizing Dose (TID):

· Cumulative damage over time, leading to gradual degradation and eventual failure of electronics

· Measured in rads or Grays

## 2. Single Event Effects (SEEs):

· Damage from a single high-energy particle strike

· Damage from a single high-energy particle strike

·Single Event Upset (SEU): "Bit-flip" in memory (recoverable)

·Single Event Latch-up (SEL): Destructive short-circuit (can permanentlydamage component)

<!-- image-->

Mitigation: Radiation hardening (specialized processors), redundant systems, error-correcting memory

## Solved Problem: Radiation Dose Calculation

Problem: A commercial camera sensor rated for 5 krad(Si) TID is proposed fora 3-year Jupiter mission,where the average dose is 0.1 rad(Si)/hour.Is it suitable?

## Solution Steps:

1. Calculate Total Mission Duration: 3years×365days/year×24hours/day=26,280hours

2. Calculate Total Expected Dose: 0.1 rad(Si)/hour×26,280 hours=2628rad(Si)

3. Apply Safety Margin: Forcritical hardware,safetyfactorof2is typical. Required rating=2×2,628 rad(Si) =5,256 rad(Si)

<!-- image-->

Conclusion:The component is NOT suitable.While the expected dose (2,628 rad(Si))is below itsrating (5,oo0 rad(Si)),itfails to meet the requiredsafety margin (5,256 rad(Si)).Amore radiation-hardened component isneeded.

Engineering lesson:Safetymarginsarecriticalfor mission-criticalcomponents in harsh radiation environments.

# Part 3: Dynamics and Control Principles The Physics of Motion

Understanding the relationship between forces, torques,and the resulting movement in space.

Key Areas:

·Equations of Motion: Mathematical models describing how robots move

·Robot Control Loop: How desired motion is translated into actuator commands

·Attitude Control: Reorienting spacecraft without external forces

Context: These principles are applied in microgravity or low-gravityenvironments,where traditional Earth-based dynamics don’t fully apply.

<!-- image-->

# Equations of Motion for Manipulators

## Formulations of Robot Dynamics

Mathematical frameworks to derive a robot's equations of motion, crucial for simulation and control.

General Equation of Motion:

$$
M ( \theta ) \theta ^ { \prime \prime } + C ( \theta , \theta ^ { \prime } ) \theta ^ { \prime } + G ( \theta ) = \tau
$$

· t (tau): Vector of joint torques/forces from actuators

· M(0): Mass (inertia) matrix, dependent on robot configuration

$C ( \theta , \theta ^ { \prime } ) \theta ^ { \prime } ;$ ：Centrifugaland Coriolis forces (velocity-dependent)

· G(0): Gravity forces (zero for orbital robots)

## Methods for Derivation:

1.Newton-Euler Formulation:

·Recursive,force-based

· Computationally efficient for real-time control

<!-- image-->

2.Euler-Lagrange Formulation:

·Elegant,energy-based

· Provides deep physical insight

## AttAttitude Control: Reorienting in Free Fall

e

## Methods:

## 1.Reaction Wheels:

·Mechanism: Heavy flywheels spun inside the spacecraft. Toturn the spacecraft one way,thewheel spins the opposite way

·Advantage: Precise pointing

·Drawback: Cansaturate (reach max speed),requiring desaturation with thrusters

## 2.Control Moment Gyroscopes (CMGs):

·Mechanism: Constantly spinning flywheels on gimbals. Tilting the gimbal changes the direction of the angular momentum vector,producingapowerful torque

·Advantage:Much larger torques than reaction wheels, suitable for large structures (e.g.,ISS)

<!-- image-->  
Reaction Whel

<!-- image-->  
Control Moment Gyroscope (CMG)

# Part 4: Materials and Actuators Building for Survival

The components that create motion (actuators) and the structures that hold them must withstand launch and the space environment.

## Key Considerations:

·Actuator Choice: Electric motors preferred for reliability and efficiency

·Lubrication Challenges: Standard lubricants fail in vacuum

· Material Properties: Need for lightweight, strong, and radiation-resistant materials

<!-- image-->

## Space-Grade Robotic Actuators: The Muscles

## Electric motors are the preferred choice for space robotics due to reliability.

## Types of Actuators:

## Brushless DC (BLDC) Motors:

·Workhorses: High efficiency(85-95%),long life,nobrushes to wear out orarc in vacuum

·Advantages: Excellent thermal performance, precise control

## Stepper Motors:

·Function:Move inpreciseangular increments,good for accurate positioning without continuous feedback(e.g.antenna pointing)

## Piezoelectric Actuators:

·Function: Produce extremely small,highly precise motions (nanometer-scale)

·Applications:Fine alignment of optics (e.g.,James Webb Space Telescopemirors)

<!-- image-->

# The Lubrication Challenge: Preventing Seizing in Vacuum

Standard oils and greases evaporate (outgas) in vacuum, leading to component failure.

## Solid Lubricants:

·Materials: Molybdenum Disulfide (MoS2)，grapite

·Application: Applied as thin films to gears and bearings, providing low-friction interfaces

## Specialized Greases: Advanced Coatings:

Formulations: Spacebase on perlorogly greases (e.g.,Braycote) (PFPE) oils

·Properties: Extremely lowvaporpressure, chemically inert

Techniques:lon deposition for ultra-hard, low-friction coatings

·Example:Diamond-Like Carbon (DLC) on wear surfaces

<!-- image-->

# Solved Problem 3.3: Motor and Gearbox Selection for a Rover Wheel

## Problem:

Aroverwheel needs116 Nmtorque.A BLDCmotorprovides 0.5Nm. Whatgearratio isneeded,andwhatarethetrade-offs?

Solution Steps:

1. Calculate Required Gear Ratio: 116 Nm ÷0.5 Nm = 232:1

2. Analyze Trade-offs:

·Speed: High gear ratios reduce output speed (e.g.,oooRPMmotor→ \~43RPMwheel)

·Complexity:Multi-stage gearboxes (e.g.,harmonic drives) increase potential failure points

·Backlash: Highratios can introduce“slop,"requiring specialized,lowbacklash designs

·Efficiency: Gearboxes are not 100% efficient; power is lost as heat

Conclusion:Gearboxes are essential for space robotics,but design involvescriticaltrade-offsfocusingonreliabilityaboveallelseforMars roverapplications.

<!-- image-->

# Chapter 3 Summary: Key Takeaways

Module 1, Chapter 3 Summary: Physics & Mechanics

<!-- image-->

## Orbital Mechanics:

·Dictates how robotsmove betweencelestial bodiesand maneuver inorbit. The Hohmann   
transfer iskey for   
fuel effciency,   
whilerendezvous   
requires precise   
velocity   
matching.

<!-- image-->

·Space is challenging due tovacuum (outgassing, cold welding), extremethermal cycling,and damaging radiation (TID, SEEs).

<!-- image-->

Robust Design:

·Everycomponent mustbe meticulously selectedand engineeredfor survival in these conditions. Radiation hardening and thermal control arecritical.

<!-- image-->

Dynamics& Control:

· Understanding   
therelationship   
between   
forces/torques   
and motion is   
fundamental for   
robotmovement. Attitude control in microgravityrelies onmomentum   
exchange   
devices.

<!-- image-->

Specialized Hardware:

·Space-grade actuators (BLDC motors, steppers, piezoelectrics) and unique lubrication solutionsare necessaryfor reliable operation.

## Applying Foundational Knowledge

## Looking Forward:Applying These Principles

The principles of orbital mechanics, environmental hardening, dynamics, and specialized materials are not abstract; theyare the bedrock for designing successful space missions.

·Understanding these physical constraints directly informs the development of advanced robotic systems for exploration, construction,and maintenance in space.

Next Steps: In future modules,we will build upon this foundation to delve intoKinematics&Dynamics,Navigation&utonomyandRobotic Operating Systems,seeing how these physical realities drive mathematical and software solutions.

Question & Answer Session

<!-- image-->