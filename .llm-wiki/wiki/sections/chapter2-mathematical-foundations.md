# Chapter 2: Mathematical Foundations & Space Environment

**File:** `sections/Chapter2_Assessment_*.pdf`  
**Format:** 20 MCQs | 5 Problems | 5 Essay Questions  
**Source:** [[SRC-2026-06-04-003]]

## Topics Covered

### Linear Algebra
- [[Linear Algebra]] — Rotation matrices, homogeneous transformations
- R is orthogonal (RᵀR = I) and det(R) = +1
- 4×4 homogeneous transformation matrix combines rotation + translation

### Calculus & Differential Equations
- [[Trajectory Generation]] — Quintic polynomials
- Six boundary conditions: position, velocity, acceleration at start/end
- Jerk = rate of change of acceleration

### Probability & Statistics
- [[Bayesian Inference]] — P(H|E) = P(E|H) × P(H) / P(E)
- [[Kalman Filter]] — Predict-update cycle
- Prior → Posterior updates with sensor evidence

### Space Environment
- [[Thermal Management]] — Heat transfer via conduction & radiation only
- [[Radiation Hardening]] — Component protection
- Multi-Layer Insulation (MLI)

## Key Problems

### Problem 1: 2D Coordinate Frame Transformation
- LiDAR-to-Body transform (pure translation)
- Body-to-World transform (rotation + translation)

### Problem 2: Quintic Polynomial Trajectory
- θ(t) = a₀ + a₁t + a₂t² + a₃t³ + a₄t⁴ + a₅t⁵
- Six boundary conditions → six equations

### Problem 3: Bayesian Rock Classification
- Prior P(H) = 0.3 → Posterior P(H|E) = 0.695
- Sensor evidence increases confidence

## Related

- [[Linear Algebra]]
- [[Kalman Filter]]
- [[Bayesian Inference]]
- [[Robotics Study Index]]
