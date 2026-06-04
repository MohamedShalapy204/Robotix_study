# LiDAR and Stereo Vision: 3D Perception Technologies

## Overview
Both technologies enable robots to perceive their environment in three dimensions, essential for autonomous navigation and hazard avoidance in space.

---

## LiDAR: Light Detection and Ranging

### Principle
LiDAR uses laser pulses to measure distances and create 3D point clouds of the environment.

### Time-of-Flight Measurement

$$d = \frac{c \times \Delta t}{2}$$

Where:
- $d$ = distance to object
- $c$ = speed of light ($3 \times 10^8$ m/s)
- $\Delta t$ = round-trip time of laser pulse

### Key Characteristics

| Feature | Specification |
|---------|---------------|
| Range | Up to 7 km (Perseverance SuperCam) |
| Accuracy | ±2 cm typical |
| Resolution | High-density point clouds |
| Speed | Millions of points per second |

### Space Heritage

- **Apollo 15, 16, 17**: First lunar LiDAR experiments
- **Perseverance SuperCam**: 7 km range for terrain mapping
- **Mars Orbiter**: Global elevation mapping

### Advantages

1. **Active Sensing**: Works in complete darkness
2. **High Accuracy**: Precise distance measurements
3. **Long Range**: Suitable for orbital and surface operations
4. **Weather Independent**: Penetrates dust (to some extent)

### Limitations

- Power consumption
- Moving parts (mechanical scanning)
- Eye safety concerns (ground operations)

---

## Stereo Vision: Binocular Depth Perception

### Principle
Two cameras mimic human binocular vision, using triangulation to calculate depth.

### Triangulation Formula

$$Z = \frac{f \times B}{d}$$

Where:
- $Z$ = depth (distance to object)
- $f$ = focal length of cameras
- $B$ = baseline (distance between cameras)
- $d$ = disparity (difference in image positions)

### Key Characteristics

| Feature | Specification |
|---------|---------------|
| Range | 0.5 m to 50 m typical |
| Accuracy | ±5 cm at 10 m |
| Frame Rate | Real-time (30+ fps) |
| Power | Low (passive sensing) |

### Processing Pipeline

1. **Image Capture**: Synchronized stereo pair acquisition
2. **Rectification**: Align images to epipolar geometry
3. **Correspondence**: Match pixels between left/right images
4. **Disparity Map**: Calculate pixel-wise displacement
5. **3D Reconstruction**: Convert disparity to depth

### Space Applications

- **Mars Rovers**: Autonomous navigation (AutoNav)
- **ISS**: Docking and berthing operations
- **Lunar Landers**: Terrain-relative navigation

### Advantages

1. **Passive Sensing**: No active illumination needed
2. **Low Power**: Camera-based, minimal energy
3. **Rich Information**: Provides texture and color
4. **Real-Time**: Fast processing with modern GPUs

### Limitations

- Requires texture in scene
- Sensitive to lighting conditions
- Limited range compared to LiDAR

---

## Complementary Technologies

| Aspect | LiDAR | Stereo Vision |
|--------|-------|---------------|
| Range | Long (km) | Short (50 m) |
| Accuracy | High (cm) | Medium (5 cm) |
| Power | High | Low |
| Texture | Not needed | Required |
| Lighting | Works in dark | Needs light |
| Cost | High | Low |

## Fusion Approach

Modern space robots often use **sensor fusion**:
1. LiDAR for long-range terrain mapping
2. Stereo vision for close-range navigation
3. Combined point clouds for robust 3D perception

## Key Insights

1. **Redundancy**: Using both provides fault tolerance
2. **Complementary strengths**: Each covers the other's weaknesses
3. **Critical for autonomy**: Enables independent operation
4. **Hazard avoidance**: Essential for safe rover traversal

## Related Pages

- [[lectures/01-space-robotics1-ch1-foundations]]
- [[concepts/bldc-motors-space]]
- [[concepts/astar-path-planning]]

---

*Source: space robotics1.pdf*
*Last Updated: 2026-06-04*