# Chapter 5: Kinematics & Dynamics

**File:** `sections/Chapter5_Assessment_*.pdf`  
**Format:** 20 MCQs | 5 Problems | 5 Essay Questions  
**Source:** [[SRC-2026-06-04-003]]

## Topics Covered

### Kinematics
- Studies position, velocity, acceleration WITHOUT forces
- **Forward Kinematics:** Joint angles → End-effector pose
- **Inverse Kinematics:** End-effector pose → Joint angles

### DH Convention
- [[DH Convention]] — 4 standardized parameters per link
- aᵢ (link length), αᵢ (link twist), dᵢ (joint offset), θᵢ (joint angle)
- Each joint → 4×4 homogeneous transformation matrix

### Forward Kinematics Formula
- T₀ⁿ = T₀¹ × T₁² × ... × Tₙ₋₁ⁿ
- Chain multiplication of transformation matrices

### Dynamics
- Studies forces, torques, and inertia
- **Lagrangian Formulation:** Energy-based method
- L = T - V (kinetic minus potential energy)

### Equations of Motion
- M(θ)θ'' + C(θ,θ')θ' + G(θ) = τ
- M(θ): Mass/inertia matrix
- C(θ,θ'): Coriolis & centrifugal forces
- G(θ): Gravity vector (zero in microgravity)
- τ: Applied joint torques

## Key Concepts

- Forward vs inverse kinematics
- DH parameter convention
- Lagrangian dynamics
- Microgravity effects on dynamics

## Related

- [[DH Convention]]
- [[Trajectory Generation]]
- [[Linear Algebra]]
- [[Robotics Study Index]]
