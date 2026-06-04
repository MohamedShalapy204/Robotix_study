# Chapter 6: Navigation & Autonomy

**File:** `sections/Chapter6_Assessment_*.pdf`  
**Format:** 20 MCQs | 5 Problems | 5 Essay Questions  
**Source:** [[SRC-2026-06-04-003]]

## Topics Covered

### Three Fundamental Questions
1. **Where am I?** — Localization
2. **What does my environment look like?** — Mapping
3. **How do I get there?** — Path Planning

### Why No GPS on Mars?
- GPS satellites orbit Earth only
- No satellite network around Mars
- Must rely on autonomous navigation

### Dead Reckoning
- [[Navigation]] — Track wheel rotations, integrate accelerometers
- Susceptible to drift (5-10m error over 100m)
- Requires correction via Visual Odometry

### Visual Odometry
- Camera-based motion estimation
- Stereo vision for depth perception
- Corrects dead reckoning drift

### Path Planning
- [[A* Path Planning]] — f(n) = g(n) + h(n)
- Terrain traversability analysis
- Energy-aware route selection

### SLAM
- Simultaneous Localization and Mapping
- Build map while localizing robot
- Feature-based matching

### Autonomy Levels
- Five generations of autonomy
- Communication delay: 4-24 minutes one-way to Mars

## Key Concepts

- Localization and mapping
- Path planning algorithms
- Sensor fusion for navigation
- Autonomous decision making

## Related

- [[Navigation]]
- [[A* Path Planning]]
- [[Computer Vision]]
- [[Robotics Study Index]]
