# Kinematics: Denavit-Hartenberg (DH) Convention

## Overview
The DH convention is a systematic method for describing the relationship between consecutive links and joints in a robotic manipulator using four parameters.

## DH Parameters

For each joint $i$, four parameters define the transformation:

| Parameter | Symbol | Description |
|-----------|--------|-------------|
| Link Length | $a_i$ | Distance along $X_i$ axis |
| Link Twist | $\alpha_i$ | Angle between $Z_{i-1}$ and $Z_i$ axes about $X_i$ |
| Joint Offset | $d_i$ | Distance along $Z_{i-1}$ axis |
| Joint Angle | $\theta_i$ | Angle between $X_{i-1}$ and $X_i$ axes about $Z_{i-1}$ |

## Transformation Matrix

Each joint creates a 4×4 homogeneous transformation matrix:

$$
T_i^{i-1} = \begin{bmatrix}
\cos\theta_i & -\sin\theta_i\cos\alpha_i & \sin\theta_i\sin\alpha_i & a_i\cos\theta_i \\
\sin\theta_i & \cos\theta_i\cos\alpha_i & -\cos\theta_i\sin\alpha_i & a_i\sin\theta_i \\
0 & \sin\alpha_i & \cos\alpha_i & d_i \\
0 & 0 & 0 & 1
\end{bmatrix}
$$

## Forward Kinematics

The complete transformation from base to end-effector:

$$T_0^n = T_0^1 \times T_1^2 \times \cdots \times T_{n-1}^n$$

This gives the position and orientation of the end-effector in the base frame.

## Application in Space Robotics

- **Canadarm2**: 7-DOF serial manipulator using DH convention for kinematic modeling
- **Mars Rover Arms**: Position calculations for sample collection
- **Satellite Servicing**: Precise end-effector positioning

## Key Insights

1. **Systematic Approach**: DH provides a standardized way to describe any serial manipulator
2. **Minimal Parameters**: Only 4 parameters needed per joint
3. **Matrix Multiplication**: Forward kinematics becomes simple matrix multiplication
4. **Singularity Issues**: Some configurations may have mathematical singularities

## Related Pages

- [[lectures/01-space-robotics1-ch1-foundations]]
- [[concepts/lagrangian-dynamics]]

---

*Source: space robotics1.pdf*
*Last Updated: 2026-06-04*