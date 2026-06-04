## Probability and Statistics in Space Robotics

## Robotics in an Uncertain World

## The Reality of Space:

·Noisy sensors,motor inaccuracies,wheel slip

· Imperfect maps and uncertain environments

·Need for optimal decisions despite uncertainty

Bayesian Inference: Core of Robotic Perception

Pe) P(Evidence)

In Robotics: PosteriorBelief

(Likelihood of Measurement × Prior Belief) Normalization Constant

## Sensor Fusion Applications:

- Combining odometry,visual odometry,and IMU data

-More accurate state estimation than any single sensor

<!-- image-->

## Solved Problem 2.3: Bayesian Rock Classification

## Problem Statement

·Mars rover classifies rock: Sedimentary (H) vs lgneous (-H)

·Prior: $P ( H ) = 0 . 3$

· Spectrometer accuracy: $P ( E | H ) = 0 . 8 , P ( E | \neg H ) = 0 . 1 5$

·Spectrometer reports "sedimentary"(E).Find $P ( H | E ) ?$

## Solution Steps

<!-- image-->

1. $P ( \neg H ) = 0 . 7$

2. $P ( E ) = P ( E | H ) P ( H ) + P ( E | \neg H ) P ( \neg H )$

3. P(E) = (0.8)(0.3) + (0.15)(0.7) = 0.345

4. P(H|E)=[P(E|H)× P(H)]/P(E)

5. $P ( H | E ) = \left( 0 . 8 \times 0 . 3 \right) / \ 0 . 3 4 5 \approx 0 . 6 9 5$

<!-- image-->

Answer: $P ( \mathbb { I } \mathbb { I } | { \it E } ) \approx 6 9 . 5 \%$

Confidence increased from 30% to 69.5%！

## Kalman Filtering: Optimal Estimation

## Most Important Estimation Algorithm

·Recursive Bayesian fiter for optimal state estimation

·Handles noisy, incomplete measurements

·Workhorse for navigation,localization,and SLam

<!-- image-->

## Two-Step Cycle

·Predict: Uses dynamics model (increases uncertainty)

·Update: Incorporates sensor measurements

· Innovation: Difference between actual vs predicted

·Kalman Gain: Optimally weighs prediction vs measurement

Power: Produces statistically beter state estimate than any single source alone

## Part 2: Physics and Mechanics for Space

## Introduction: The Rules of the Cosmic Game

Space Environment: Not empty，butfilled with relentless and unforgiving hazards

## Fundamental Physical Principles Explored:

·Orbital Mechanics: Motion under gravity,efficient orbit changes, rendezvous

· The Space Environment: Vacuum, radiation, thermal extremesand their mitigation

·Dynamics and Actuation: Making robots move, attitude control

<!-- image-->

Mission Success: Understanding and engineering for these physical principles is essential; ignoring them leads to failure

# Orbital Mechanics: The Celestial Dance

Study of Motion under Gravity: The 'Interplanetary Highway System' Rules

Understanding orbital motion and eficient spacecraft maneuvering between orbits

## Hohmann Transfer: Most Fuel-Efficient Orbital Change

- Uses elliptical transfer orbit tangent to both initial and final orbits

- Two Critical Engine Burns:

·Burn1(Periapsis): Prograde burn in lower orbit to enter transfer ellipse

·Burn 2(Apoapsis): Prograde burn at apoapsis to circularize inhigher orbit

Foundation forallinterplanetary mission planning

<!-- image-->

## Solved Problem 3.1: Hohmann Transfer Analysis

Problem: Calculate total velocity change (△v) for a Hohmann transfer from Low Earth Orbit (LEO) to Geostationary Earth Orbit (GEO).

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

<!-- image-->

·Outgassing: Materials release volatiles (ASTM E595 standards)

· Cold Welding: Clean metal surfaces can fuse together

·Heat Transfer: Only conduction and radiation (no convective cooling)

## Thermal Extremes

·Brutal temperature swings (Moon: +127C to -173C)

·Solutions:MLl,radiators,electrical heaters,HUs ·Thermal managementiscritical forsurvival

<!-- image-->

## Radiation Hazards

<!-- image-->

<!-- image-->

· Total lonizing Dose (TID): Cumulative damage, gradual degradation

·Single Event Efects (SEEs): Bit-flips,destructive short-circuits

·Mitigation:Rad-hardprocessors,edundantsystems,ECmemory

<!-- image-->

## Solved Problem 3.2: Radiation Dose Calculation

## Problem:

Commercial camera sensor rated for 5krad(Si) TID. Proposed for 3-year Jupiter mission, averagedose0.1rad(Si/hour.Isitsuitable,consideringasafetymarginfactorof 2?

## Solution Steps:

2.Calculate total expected radiation dose: 0.1 rad(Si)/hour x2628 hours = 2,628rad(Si)

3. Apply safety margin: 2,628 rad(Si) × 2 = 5,256 rad(Si)

4.Comparewithcomponentrating:5,256rad(Si)(required)vs.500rad(Si) (rated)

Answer: No, the component is NOT suitable.It fails to meet the required safety margin.Acomponentrated foratleast10krad(Si) wouldbeneeded.

## Key Insight:

Safety marginsare critical in space missionswhere componentfailure can be catastrophic.

<!-- image-->

## Dynamics and Attitude Control in Microgravity

## The Challenge: Spinning Without Pushing

In microgravity, robots cannot push off anything for attitude control

Must use Conservation of Angular Momentum principles

·Equations of Motion: Newton-Euler and Euler-Lagrange frameworks

## Reaction Wheels

Spin internal flywheels to create equal and opposite torque on spacecraft

·Reliable and widely used for precise atitude control

·Limited torque capability

<!-- image-->  
Reaction Whel

## Control Moment Gyroscopes (CMGs)

·Constantly spinning flywheels mounted on gimbals

Generate powerful gyroscopic torque by tilting the gimbal

·Higher torque output but more complex

<!-- image-->  
Control Moment Gyrogosope (CMG)

## Materials and Actuators for the Final Frontier

## Review of space-grade components like brushless DC motors and specialized solid lubricants required to function inavacuum

## Space-Grade Actuators

·Brushless DC (BLdC)Motors: Workhorseswithhighreliability, no brushes towearout in vacuum

·StepperMotors:Accurate positioningwithout feedback (antenna pointing)

·PiezoelectricActuators: Nanometertomicrometer precisionmotions

<!-- image-->

## The Lubrication Challenge

·Standard oils/greases outgas invacuum

·Critical for long-term space operationsuccess

## Solutions

·Solid Lubricants: Molybdenum Disulfide $( M O S _ { 2 } )$ ,graphite

·Specialized Greases: Braycote,PFPEoils with low vapor pressure

·Advanced Coatings: Diamond-Like Carbon (DLC) for low friction

# Solved Problem 3.3: Motor and Gearbox Selection

## Problem:

1000 kg Mars rover wheel needs 116 Nm torque. BLDC motor provides 0.5 Nm. What gear ratio is required?Whatare the trade-offs?

## Solution:

Required Gear Ratio = 116 Nm ÷ 0.5 Nm = 232:1

## Trade-offs:

·Speed: High ratios trade speed for torque

·Complexity: More failure points,requires robust design

·Backlash: 'Slop' in high ratios, needs specialized gearboxes

·Efficiency:10-20% power loss as heat

<!-- image-->

## Conclusion:

Motorand gearbox selection is critical engineering trade-off.For Marsrovers, reliabilityispramount,driving robust,custom-designedsolutions.