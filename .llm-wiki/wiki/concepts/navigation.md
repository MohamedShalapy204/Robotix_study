# Navigation and Dead Reckoning

## Wheel Odometry

**Method:**
- Tracks wheel rotations
- Calculates distance traveled
- Simple and fast method

**Limitations:**
- Susceptible to wheel slippage
- Errors accumulate over distance
- 5-10 meters error over 100m traverse on Mars

## Inertial Navigation

**Method:**
- Integrates accelerometer data
- Estimates velocity & position
- Independent of wheel contact

**Limitations:**
- Accumulates bias and noise
- Rapid drift over time

## Critical Issue: Sensor Drift

Both methods require correction through **Visual Odometry**.

## Related

- [[entities/space-robotics]]
- [[concepts/a-path-planning]]
- [[concepts/computer-vision]]
