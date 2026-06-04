# A* Path Planning Algorithm

## Overview
A* is a graph search algorithm that finds the shortest path from a start node to a goal node using a heuristic function. It's widely used in robotics for autonomous navigation.

## Cost Function

$$f(n) = g(n) + h(n)$$

Where:
- **$f(n)$**: Total estimated cost of path through node $n$
- **$g(n)$**: Actual cost from start node to node $n$
- **$h(n)$**: Heuristic estimated cost from node $n$ to goal

## Algorithm Properties

### Optimality
- **Admissible Heuristic**: Never overestimates actual cost
- **Consistent Heuristic**: Satisfies triangle inequality
- Guarantees shortest path when heuristic is admissible

### Completeness
- Will always find a solution if one exists
- Explores nodes in order of increasing $f(n)$

### Complexity
- **Time**: $O(b^d)$ where $b$ is branching factor, $d$ is depth
- **Space**: $O(b^d)$ for storing all nodes
- Typically much better than Dijkstra in practice

---

## Heuristic Functions

### Common Heuristics

| Heuristic | Formula | Use Case |
|-----------|---------|----------|
| Manhattan Distance | $|x_1-x_2| + |y_1-y_2|$ | Grid movement (4-direction) |
| Euclidean Distance | $\sqrt{(x_1-x_2)^2 + (y_1-y_2)^2}$ | Any-angle movement |
| Chebyshev Distance | $\max(|x_1-x_2|, |y_1-y_2|)$ | Grid movement (8-direction) |

### Space Robotics Heuristics

**Terrain Traversability:**
- Weight by slope angle
- Penalize soft soil
- Avoid rock fields

**Energy Cost:**
- Uphill = high cost
- Downhill = low cost (but controlled)
- Flat = baseline cost

**Risk Assessment:**
- Cliff proximity = high cost
- Unknown terrain = uncertain cost
- Scientific interest = negative cost (bonus)

---

## Mars Rover Implementation

### Cost Factors for Perseverance

1. **Terrain Traversability**
   - Steep slopes (>30°) = high cost
   - Rocks and boulders = obstacle
   - Soft sand = moderate cost

2. **Energy Consumption**
   - Uphill driving = power intensive
   - Battery state affects cost
   - Solar availability (if applicable)

3. **Risk Assessment**
   - Cliff edges = high cost
   - Poorly mapped areas = uncertain cost
   - Scientific targets = low cost (incentive)

### Performance

- **Autonomous Navigation**: Up to 200m per day
- **Decision Rate**: Every 10-30 seconds
- **Planning Horizon**: 10-50 meters ahead

---

## Algorithm Steps

### Basic A* Pseudocode

```
function A*(start, goal):
    open_set = {start}
    came_from = {}
    g_score[start] = 0
    f_score[start] = heuristic(start, goal)
    
    while open_set is not empty:
        current = node in open_set with lowest f_score
        
        if current == goal:
            return reconstruct_path(came_from, current)
        
        open_set.remove(current)
        
        for each neighbor of current:
            tentative_g = g_score[current] + cost(current, neighbor)
            
            if tentative_g < g_score[neighbor]:
                came_from[neighbor] = current
                g_score[neighbor] = tentative_g
                f_score[neighbor] = g_score[neighbor] + heuristic(neighbor, goal)
                
                if neighbor not in open_set:
                    open_set.add(neighbor)
    
    return failure
```

---

## Variants for Space Robotics

### D* (Dynamic A*)
- Handles dynamic environments
- Replanning when new obstacles detected
- Used in real-time rover navigation

### AD* (Anytime Dynamic A*)
- Provides solutions quickly, refines over time
- Good for time-constrained decisions
- Balances optimality and speed

### Field D*
- Interpolated paths (not grid-aligned)
- Smoother trajectories
- Better for continuous motion

---

## Key Insights

1. **Heuristic Quality**: Better heuristic = fewer nodes explored
2. **Admissibility**: Never overestimate for guaranteed optimality
3. **Real-Time**: Must balance optimality and computation time
4. **Dynamic Replanning**: Essential for unknown environments
5. **Multi-Objective**: Can combine distance, energy, risk

## Related Pages

- [[lectures/01-space-robotics1-ch1-foundations]]
- [[concepts/lidar-and-stereo-vision]]

---

*Source: space robotics1.pdf*
*Last Updated: 2026-06-04*