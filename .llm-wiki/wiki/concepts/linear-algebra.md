# Linear Algebra

## Key Concepts for Space Robotics

### Rotation Matrix R (3D)
**Properties:**
- Orthogonal: RᵀR = I
- det(R) = +1

### Homogeneous Transformation Matrix T (4×4)
**Combines:**
- 3×3 rotation matrix
- 3×1 translation vector

**Chaining advantage:**
Multi-frame coordinate transformations (Tool→Body→World) via sequential matrix multiplication.

### Quaternions (q = w + xi + yj + zk)
**Preferred over Euler angles because:**
- Avoid gimbal lock singularities
- Computationally efficient for attitude control

## Related

- [[entities/space-robotics]]
- [[concepts/kalman-filter]]
- [[concepts/trajectory-generation]]
