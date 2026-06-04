# ROS vs Flight Software Frameworks

## Overview
Two distinct software paradigms for space robotics: ROS (Robot Operating System) for development/research, and flight software frameworks for mission-critical operations.

---

## ROS/ROS2 Middleware

### Architecture

**Core Concepts:**
- **Nodes**: Modular components performing specific tasks
- **Topics**: Named buses for pub-sub communication
- **Services**: Request-reply communication
- **Actions**: Long-running tasks with feedback

### Communication Model

```
Publisher Node → Topic → Subscriber Node
```

- Asynchronous messaging
- Decoupled components
- Easy integration

### Key Features

| Feature | Description |
|---------|-------------|
| Modularity | Independent nodes, easy replacement |
| Reusability | Package ecosystem |
| Tooling | RViz, rosbag, simulation |
| Community | Large open-source ecosystem |

### Space Applications

- **Research & Development**: Algorithm prototyping
- **Ground Testing**: Simulation and validation
- **Prototyping**: Rapid development cycle
- **Education**: Learning robotics concepts

### Limitations for Flight

- Not deterministic
- No formal verification
- Resource intensive
- Single point of failure risks

---

## NASA Flight Software (F' & cFS)

### F' (F Prime)

**Architecture:**
- Component-based design
- Hierarchical system composition
- Port-based communication

**Key Features:**
- Deterministic execution
- Formal verification support
- Built-in telemetry
- Command handling

### cFS (core Flight System)

**Architecture:**
- App-centric design
- Message-based communication
- Runtime configuration

**Key Features:**
- Flight-proven heritage
- Extensive testing
- Fault management
- Cross-platform

### Comparison

| Aspect | F' | cFS |
|--------|----|-----|
| Origin | JPL | NASA Goddard |
| Language | C++ | C |
| Heritage | Mars 2020 | Many missions |
| Flexibility | High | Medium |
| Verification | Formal | Testing-based |

---

## Key Differences

### Development vs Flight

| Aspect | ROS | Flight Software |
|--------|-----|-----------------|
| Priority | Flexibility | Reliability |
| Determinism | No | Yes |
| Verification | Testing | Formal methods |
| Resource Use | High | Low |
| Fault Tolerance | Basic | Extensive |
| Development Speed | Fast | Slow |

### Communication

**ROS:**
- Pub-sub (topics)
- Asynchronous
- Dynamic discovery

**Flight Software:**
- Command-telemetry
- Synchronous/asynchronous
- Static configuration

### Fault Management

**ROS:**
- Basic error handling
- Node restart
- Manual intervention

**Flight Software:**
- Automatic detection
- Redundancy management
- Safe mode
- Watchdog timers

---

## When to Use What?

### Use ROS When:
- Prototyping algorithms
- Ground-based testing
- Research environments
- Rapid development needed
- Human-in-the-loop operations

### Use Flight Software When:
- Spaceflight operations
- Mission-critical systems
- Deep space missions
- High reliability required
- Formal verification needed

### Hybrid Approach:
1. **Develop in ROS**: Rapid prototyping
2. **Validate in ROS**: Simulation and testing
3. **Port to Flight Software**: Production code
4. **Verify Formally**: Flight qualification

---

## Key Insights

1. **Different Goals**: ROS optimizes for speed, flight software for safety
2. **Heritage Matters**: Flight software has decades of proven reliability
3. **Verification Gap**: ROS lacks formal verification methods
4. **Resource Constraints**: Flight software designed for limited computing
5. **Fault Tolerance**: Flight software has extensive redundancy management

## Related Pages

- [[lectures/01-space-robotics1-ch1-foundations]]
- [[concepts/bldc-motors-for-space-applications]]

---

*Source: space robotics1.pdf*
*Last Updated: 2026-06-04*