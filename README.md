# Optimal Computation Resource Allocation in Energy-Efficient Edge IoT Systems With Deep Reinforcement Learning

[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)]()
[![Python](https://img.shields.io/badge/Language-Python-blue)]()
[![DRL](https://img.shields.io/badge/Method-Deep%20Reinforcement%20Learning-orange)]()
[![Institution](https://img.shields.io/badge/Level-B.Tech%20Final%20Year-lightgrey)]()

---

## Abstract

This project presents a Deep Reinforcement Learning (DRL) based framework 
for optimal computation resource allocation in energy-efficient Edge IoT systems. 
The proposed approach employs a Double Deep Q-Network (DDQN) with Dueling 
Network Architecture, combined with Lyapunov optimization to ensure long-term 
queue stability. The system intelligently determines offloading decisions, 
transmission power, and channel allocation for each IoT device, significantly 
improving energy efficiency over conventional baseline methods.

---

## Table of Contents
- [Problem Statement](#problem-statement)
- [Proposed Solution](#proposed-solution)
- [System Architecture](#system-architecture)
- [Methodology](#methodology)
- [Experimental Setup](#experimental-setup)
- [Results](#results)
- [Conclusion](#conclusion)
- [Team](#team)

---

## Problem Statement

In modern IoT + Edge Computing environments, millions of resource-constrained 
devices (sensors, cameras, wearables, autonomous vehicles) continuously generate 
computation-intensive tasks. The core challenges include:

- **Limited Edge Resources:** Edge servers have constrained CPU, memory, and 
  energy capacity, leading to task queuing delays under heavy load
- **Energy Consumption:** IoT devices operate on limited batteries; both local 
  computation and wireless transmission consume significant energy
- **Task Latency:** Latency-sensitive applications (e.g., autonomous driving, 
  medical monitoring) require guaranteed low-delay processing
- **Dynamic Environment:** Wireless channel conditions, device mobility, and 
  workload patterns are highly unpredictable, making static algorithms ineffective

---

## Proposed Solution

We propose a **Double Deep Reinforcement Learning (DDRL)** framework that makes 
three joint decisions per IoT device at each time step:

| Decision | Options | Objective |
|---|---|---|
| Computation Mode | Local (0) / Offload to MEC (1) | Minimize energy while meeting latency |
| Transmission Power | Continuous: 0W to 1.5W | Balance speed vs. energy consumption |
| Channel Selection | 10 available subchannels | Minimize interference, maximize link quality |

The optimization objective is to **maximize long-term average Energy Efficiency (EE)**:
```
EE = Total Data Successfully Processed (kbits) / Total Energy Consumed (Joules)
```

Subject to constraints on maximum power, minimum data rate, interference 
threshold, single-channel allocation per device, and queue stability.

---

## System Architecture

The complete MEC-IoT system consists of:

- **15 IoT Devices** — Battery + solar powered sensors, cameras, and wearables
- **3 Remote Radio Heads (RRHs)** — Solar-powered wireless access points
- **2 MEC Servers** — High-performance edge computers (10 GHz CPU, 10x faster 
  than local device CPU of 1 GHz)
- **DDRL Agent** — Centralized AI decision-making unit running on edge/cloud

Communication between devices and servers occurs over **40 MHz bandwidth** 
across **10 subchannels** via wireless links and fiber connections.

---

## Methodology

### 1. Double Deep Q-Network (DDQN)
Standard DQN suffers from overestimation of Q-values. DDQN addresses this by 
decoupling action selection and evaluation across two networks:
- **Online Network** — Selects the best action using epsilon-greedy exploration
- **Target Network** — Evaluates Q-values to reduce overestimation bias

### 2. Dueling Network Architecture
Instead of learning Q(s,a) directly, the network decomposes it into:
```
Q(s, a) = V(s) + A(s, a) − mean(A(s, a))
```
- **V(s):** Value function — measures how good a state is
- **A(s,a):** Advantage function — measures relative benefit of each action

### 3. Lyapunov Optimization
A mathematical framework used to ensure **queue stability** — preventing 
data packet congestion by keeping task queues bounded at all times. This 
allows the agent to balance short-term energy efficiency with long-term 
system stability without requiring future information.

### 4. Experience Replay
A replay buffer of size 400 stores transition tuples (s, a, r, s'). 
Random mini-batch sampling breaks temporal correlations and ensures 
diverse, stable learning updates.

---

## Experimental Setup

| Parameter | Value |
|---|---|
| IoT Devices | 15 |
| MEC Servers | 2 |
| Solar-powered RRHs | 3 |
| Subchannels | 10 |
| Total Bandwidth | 40 MHz |
| Local CPU | 1 GHz |
| MEC CPU | 10 GHz |
| Battery Capacity | 100 Joules |
| Max Transmit Power | 1.5 W |
| Training Episodes | 120 |
| Steps per Episode | 200 |
| Learning Rate | 0.01 |
| Discount Factor γ | 0.9 |
| Batch Size | 10 |
| Replay Buffer Size | 400 |
| Initial Exploration ε | 0.5 → 0.01 (decay: 0.995) |
| Neural Network Input | 495 neurons (state dimension) |
| Hidden Layer | 120 neurons, ReLU activation |

---

## Results

### Energy Efficiency
- Proposed DDRL method achieves **~13,000 kbits/J** energy efficiency
- Outperforms **JCRA baseline by approximately 50%**
- Outperforms **ORA baseline by approximately 120%**
- Performance gap increases with number of IoT devices, confirming scalability

### Training Convergence
- Model converges within **~60 episodes**
- Loss function decreases from **~8.0 to ~0** over 120 episodes
- No divergence observed — confirms stable learning behavior

### Batch Size Analysis
- Larger batch sizes (BS=40, 60) converge faster and more smoothly
- All batch sizes achieve similar final reward (~13,000 kbits/J)
- BS=10 selected for final model to balance memory and performance

### MEC Offloading Behavior
- MEC task percentage decreases from ~90% to ~30% over training
- Agent learns to process more tasks locally as policy matures
- Demonstrates intelligent adaptation toward energy-efficient local computation

---

## Conclusion

The proposed DDRL framework with Dueling DDQN and Lyapunov optimization 
demonstrates:

1. **Effective Learning** — Stable convergence with no divergence across all experiments
2. **Superior Performance** — Significant energy efficiency gains over JCRA and ORA baselines
3. **Practical Robustness** — Real-time decision capability under dynamic, uncertain conditions
4. **Scalability** — Performance advantage increases consistently with larger IoT deployments

---

## Team

| Name | Roll Number | Role |
|---|---|---|
| Sayan Khanra | 35000122001 | Team Member |
| Debasish Ghosh | 35000122006 | Team Member |
| Md Abu Bakar | 35000122064 | Team Member |

**Guide:** Dr. Bikash Choudhury
**Programme:** B.Tech Computer Science & Engineering — Final Year (2026)

---

> *Note: Code implementation will be uploaded upon project finalization.*
