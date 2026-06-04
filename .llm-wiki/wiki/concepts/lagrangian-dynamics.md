# Lagrangian Dynamics for Robotic Manipulators

## Overview
The Lagrangian formulation provides an energy-based approach to deriving equations of motion for robotic systems, alternative to Newton-Euler formulation.

## The Lagrangian

The Lagrangian $L$ is defined as:

$$L = T - V$$

Where:
- $T$ = Kinetic energy of the system
- $V$ = Potential energy of the system

## Equations of Motion

The general form of the manipulator equation:

$$M(\theta)\ddot{\theta} + C(\theta, \dot{\theta})\dot{\theta} + G(\theta) = \tau$$

### Component Breakdown

| Term | Symbol | Physical Meaning |
|------|--------|------------------|
| Mass Matrix | $M(\theta)$ | Configuration-dependent inertia |
| Coriolis/Centrifugal | $C(\theta, \dot{\theta})\dot{\theta}$ | Velocity-dependent forces |
| Gravity Vector | $G(\theta)$ | Torques due to gravity |
| Joint Torques | $\tau$ | Applied actuator torques |

## Detailed Explanation

### 1. Mass Matrix $M(\theta)$
- Symmetric, positive-definite matrix
- Represents how robot's inertia varies with configuration
- Diagonal elements: effective inertia at each joint
- Off-diagonal elements: coupling between joints

### 2. Coriolis & Centrifugal Terms $C(\theta, \dot{\theta})\dot{\theta}$
- **Coriolis forces**: Arise from interaction between different joint velocities
- **Centrifugal forces**: Arise from rotation of individual joints
- These are velocity-dependent and vanish at zero velocity

### 3. Gravity Vector $G(\theta)$
- Torques required to counteract gravity at each joint
- Configuration-dependent
- Zero in zero-gravity environments (space!)

### 4. Joint Torques $\tau$
- Actual torques applied by actuators
- What we need to compute for control

## Advantages for Space Robotics

1. **Energy-Based**: Intuitive physical interpretation
2. **Systematic**: Recipe-like procedure for deriving equations
3. **Configuration-Dependent**: Captures how dynamics change with pose
4. **Zero-G Consideration**: Gravity term disappears in space

## Computation Methods

### Lagrange-Euler Formulation
- Direct application of Lagrange's equations
- O(n⁴) computational complexity
- Good for analysis, not real-time control

### Recursive Lagrangian
- O(n) complexity using recursive algorithms
- Suitable for real-time control
- Used in modern robot controllers

## Application Example: 2-Link Manipulator

For a 2-link planar manipulator:

$$
M(\theta) = \begin{bmatrix}
m_2 l_2^2 + 2m_2 l_1 l_2 \cos\theta_2 & m_2 l_2^2 + m_2 l_1 l_2 \cos\theta_2 \\
m_2 l_2^2 + m_2 l_1 l_2 \cos\theta_2 & m_2 l_2^2
\end{bmatrix}
$$

Shows how inertia coupling depends on joint angle $\theta_2$.

## Related Pages

- [[concepts/kinematics-dh-convention]]
- [[lectures/01-space-robotics1-ch1-foundations]]

---

*Source: space robotics1.pdf*
*Last Updated: 2026-06-04*