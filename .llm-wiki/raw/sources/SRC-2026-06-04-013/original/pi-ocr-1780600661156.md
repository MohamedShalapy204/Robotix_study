## Probability and Statistics in Space Robotics

## Robotics in an Uncertain World

## The Reality of Space:

· Noisy sensors,motor inaccuracies,wheel slip

· Imperfect maps and uncertainenvironments

·Need for optimal decisions despite uncertainty

## Bayesian Inference: Core of Robotic Perception

$$
\mathsf { P } ( \mathsf { H y p o t h e s i s } \mid \mathsf { E v i d e n c e } ) = \frac { \mathsf { P } ( \mathsf { E v i d e n c e } \mid \mathsf { H y p o t h e s i s } ) \times \mathsf { P } ( \mathsf { H y p o t h e s i s } ) } { \mathsf { P } ( \mathsf { E v i d e n c e } ) }
$$

$$
\begin{array} { r l } & { | \mathfrak { n } \mathsf { R o b o t i c s : } } \\ & { \mathsf { P o s t e r i o r \mathsf { B e l i e f } } = \frac { ( \mathrm { L i k e l i h o o d \ o f M e a s u r e m e n t } \times \mathrm { P r i o r \mathsf { B e l i e f } } ) } { \mathrm { N o r m a l i z a t i o n \mathsf { C o n s t a n t } } } } \end{array}
$$

## Sensor Fusion Applications:

- Combining odometry, visual odometryand IMUdata

- More accurate state estimation than any single sensor

<!-- image-->

## Solved Problem 2.3: Bayesian Rock Classification

## Problem Statement

· Mars rover classifies rock: Sedimentary (H) vs Igneous (-H)

·Prior: $P ( H ) = 0 . 3$

· Spectrometer accuracy: $P ( E | H ) = 0 . 8 , P ( E | \neg H ) = 0 . 1 5$

· Spectrometer reports "sedimentary"(E). Find $P ( H | E ) ?$

## Solution Steps

1. $P ( \neg H ) = 0 . 7$

2. $P ( E ) = P ( E | H ) P ( H ) + P ( E | \neg H ) P ( \neg H )$

<!-- image-->

3. P(E) = (0.8)(0.3) + (0.15)(0.7) = 0.345

4. P(H|E)=[P(E|H)× P(H)]/P(E)

5. $P ( H | E ) = \left( 0 . 8 \times 0 . 3 \right) / \ 0 . 3 4 5 \approx 0 . 6 9 5$

<!-- image-->

Answer: $P ( H | E ) \approx 6 9 . 5 \%$

Confidence increased from 30% to 69.5%！

## Kalman Filtering: Optimal Estimation

## Most Important Estimation Algorithm

. Recursive Bayesian filter for optimal state estimation

· Handles noisy, incomplete measurements

·Workhorse for navigation, localization, and SLAM

<!-- image-->

## Two-Step Cycle

·Predict: Uses dynamics model (increases uncertainty)

· Update: Incorporates sensor measurements

·Innovation: Difference between actual vs predicted

· Kalman Gain: Optimally weighs prediction vs measurement

Power: Produces statistically better state estimate than any single source alone

## Part 2: Physics and Mechanics for Space Introduction: The Rules of the Cosmic Game

Space Environment: Not empty, but filled with relentless and unforgiving hazards

## Fundamental Physical Principles Explored:

· Orbital Mechanics: Motion under gravity, efficient orbit changes, rendezvous

· The Space Environment: Vacuum, radiation, thermal extremes and their mitigation

· Dynamics and Actuation: Making robots move, attitude control

<!-- image-->

Mission Success: Understanding and engineering for these physical principles is essential; ignoring them leads to failure

# Orbital Mechanics: The Celestial Dance

Study of Motion under Gravity: The‘Interplanetary Highway System' Rules

Understanding orbital motion and efficient spacecraft maneuvering between orbits

## Hohmann Transfer: Most Fuel-Efficient Orbital Change

- Uses elliptical transfer orbit tangent to both initial and final orbits

- Two Critical Engine Burns:

·Burn1(Periapsis): Prograde burn in lower orbit to enter transfer ellipse

· Burn 2(Apoapsis): Prograde burn at apoapsis to circularize in higher orbit

<!-- image-->

Foundation foralinterplanetary mission planning

Higher Orbit

## Solved Problem 3.1: Hohmann Transfer Analysis

Problem: Calculate total velocity change (△v) fora Hohmann transfer from Low Earth Orbit (LEO) to Geostationary Earth Orbit (GEO).

## Solution Approach:

· Calculate velocities at start of transfer

· Calculate velocities at apoapsis of transfer ellipse

·Determine required velocity changes at each burn

· Sum total △v for complete maneuver

## Answer:

Total △v = 3.89 km/s

<!-- image-->

Significance: This massive energy requirement demonstrates why orbital maneuvers area primary driver of spacecraft fuel budgets.

## The Hostile Void: Space Environment Effects

## Relentless hazards that profoundly impact robotic design and survival

<!-- image-->

## Vacuum Effects

·Outgassing: Materials release volatiles (ASTM E595 standards)

· Cold Welding: Clean metal surfaces can fuse together

· Heat Transfer: Only conduction and radiation (no convective cooling)

## Thermal Extremes

<!-- image-->

· Brutal temperature swings (Moon: +127C to -173C)

·Solutions: MLl,radiators,electrical heaters,RHUs ·Thermal management is critical for survival

<!-- image-->

## Radiation Hazards

<!-- image-->

· Total lonizing Dose (TiD): Cumulative damage, gradual degradation

· Single Event Effects (SEEs):Bit-flips, destructive short-circuits

·Mitigation: Rad-hard processors,redundant systems,ECC memory

<!-- image-->

## Solved Problem 3.2: Radiation Dose Calculation

## Problem:

Commercial camera sensor rated for 5 krad(Si) TID. Proposed for 3-year Jupiter mission, average dose O.1 rad(Si)/hour. Is it suitable, considering a safety margin factor of 2?

## Solution Steps:

1.Calculate total misson duration: 3 years × 365 days/year × 24 hours/day = 26,280 hours

2. Calculate total expected radiation dose: 0.1 rad(Si)/hour × 26,280 hours = 2,628 rad(Si)

3. Apply safety margin: 2,628 rad(Si) × 2 = 5,256 rad(Si)

4.Compare with component rating: 5,256 rad(Si) (required)vs.5,0 rad(Si) (rated)

Answer: No,the component is NOT suitable.It fails to meet the required safety margin. Acomponent rated for at least 10 krad(Si) would be needed.

## Key Insight:

Safety marginsare critical in space missionswhere componentfailure can be catastrophic.

## Dynamics and Attitude Control in Microgravity

## The Challenge: Spinning Without Pushing

·In microgravity, robots cannot push off anything for attitude control

·Must use Conservation of Angular Momentum principles

Equations of Motion: Newton-Euler and Euler-Lagrange frameworks

## Reaction Wheels

Spin internalflywheels to create equal and opposite torque on spacecraft

·Reliable and widely used for precise attitude control

·Limited torque capability

<!-- image-->

<!-- image-->

## Control Moment Gyroscopes (CMGs)

· Constantly spinning flywheels mounted on gimbals

Generate powerful gyroscopic torque by tilting the gimbal

Reaction Whel

· Higher torque output but more complex

<!-- image-->  
Control Moment Gyrogosope (CMG)

## Materials and Actuators for the Final Frontier

## Review of space-grade components like brushless DC motors and specialized solid lubricants required to function in a vacuum

## Space-Grade Actuators

·Brushless DC (BLDC) Motors: Workhorses with high reliability, no brushes to wear out in vacuum

·Stepper Motors:Accurate positioning without feedback (antenna pointing)

·Piezoelectric Actuators: Nanometertomicrometer precision motions

<!-- image-->

## The Lubrication Challenge

·Standard oils/greases outgas in vacuum

· Critical for long-term space operation success

## Solutions

·Solid Lubricants: Molybdenum Disulfide $( M O S _ { 2 } )$ graphite

· Specialized Greases: Braycote, PFPE oils with low vapor pressure

·Advanced Coatings: Diamond-Like Carbon (DLC) for low friction

# Solved Problem 3.3: Motor and Gearbox Selection

## Problem:

1000 kg Mars rover wheel needs 116 Nm torque. BLDC motor provides 0.5 Nm. What gear ratio is required? What are the trade-offs?

## Solution:

Required Gear Ratio= 116 Nm ÷ 0.5 Nm = 232:1

## Trade-offs:

·Speed: High ratios trade speed for torque

·Complexity: More failure points, requires robust design

·Backlash: 'Slop' in high ratios, needs specialized gearboxes

·Efficiency: 10-20% power loss as heat

<!-- image-->

## Conclusion:

Motorand gearbox selection is critical engineering trade-off.For Mars rovers, reliabilityisamontdrivigost,ctomdegdutios.