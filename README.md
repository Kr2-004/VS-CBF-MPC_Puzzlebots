# VS–CBF–DMPC for Multi-Robot Formation Control

This repository contains the experimental implementation of a **Virtual Structure (VS) planner with Control Barrier Functions (CBFs)** combined with **decentralized Model Predictive Control (DMPC)** for multi-robot formation tracking and collision avoidance.

The framework is validated on four differential-drive mobile robots (Puzzlebots) in real-world experiments using a Vicon motion-capture system.

---

## System Overview

The architecture follows a **two-layer control structure**:

1. **Central planner (VS–CBF)**  
   - Maintains a virtual structure representing the desired formation  
   - Generates safe reference trajectories using CBF constraints  
   - Computes formation deformation and forward velocity adaptation  
   - Broadcasts reference poses and speeds to each robot

2. **Decentralized MPC (DMPC)**  
   - Runs onboard each robot independently  
   - Tracks the assigned VS slot using unicycle kinematics  
   - Handles actuation constraints and wheel-speed limits  
   - Converts velocity commands into left/right wheel speeds  

Each robot runs its own MPC controller, while the VS–CBF planner runs externally and provides online references.

## Repository Structure

This repository contains 2 independent ROS2 workspaces.

Each workspace:
   - Must be built separately.
   - Must be sourced separately.
   - Can be run independently from other.

There is no top level colcon build for this repository.

VS-CBF-MPC_Puzzlebots/
├── dmpc_controller_ws/
│   ├── src/
│   │   └── dmpc_controller/
│   └── README.md
├── planner_vs_cbf_ws/
│   ├── src/
│   │   └── vs_controller/
│   └── README.md
└── README.md

## How to Run
Refer to the README inside each workspace for exact build and launch instructions.

## Dependencies
- ROS 2 Humble
- Python 3
- CasADi
- IPOPT
- qpsolver
- NumPy
- Vicon motion capture system 

