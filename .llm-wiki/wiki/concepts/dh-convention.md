# DH Convention (Denavit-Hartenberg)

**Purpose:** Systematic joint modeling for forward kinematics

## DH Parameters

| Parameter | Symbol | Description |
|-----------|--------|-------------|
| Link length | aᵢ | Distance along Xᵢ |
| Link twist | αᵢ | Angle between Z axes |
| Joint offset | dᵢ | Distance along Zᵢ₋₁ |
| Joint angle | θᵢ | Angle between X axes |

## Forward Kinematics

Each joint creates a 4×4 homogeneous transformation matrix T relating coordinate frames.

**Complete Forward Kinematics:**
T₀ⁿ = T₀¹ × T₁² × ... × Tₙ₋₁ⁿ

## Related

- [[concepts/linear-algebra]]
- [[entities/space-robotics]]
- [[concepts/trajectory-generation]]
