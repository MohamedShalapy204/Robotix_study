# A* Path Planning

**Formula:** f(n) = g(n) + h(n)

## Components

| Term | Description |
|------|-------------|
| g(n) | Actual cost from start to node n |
| h(n) | Heuristic estimate from node n to goal |

## Cost Factors for Mars Rovers

- **Terrain Traversability:** Steep slopes, rocks, soft sand
- **Energy Consumption:** Uphill driving, power-intensive maneuvers
- **Risk Assessment:** Cliff edges, poorly mapped areas

## Performance

- Used by Perseverance rover for autonomous navigation
- Up to 200m per day autonomous traversal

## Related

- [[entities/space-robotics]]
- [[concepts/computer-vision]]
- [[concepts/navigation]]
