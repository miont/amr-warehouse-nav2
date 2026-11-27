# AMR Warehouse Navigation with Payload-Aware Dynamics (ROS 2 + Gazebo)

Autonomous Mobile Robot (AMR) simulation and navigation stack built with **ROS 2 Jazzy**, **Nav2**, and **Gazebo Harmonic**. 

The core feature of this project is a **Payload Dynamics Adapter** node that dynamically recalculates kinematic and dynamic motion constraints (maximum linear/angular velocity and acceleration) based on the current payload mass and center of mass shift, updating the Nav2 local controller parameters in real time.

![Demo Placeholder](media/demo.gif)
*(Placeholder: Record a split-screen demo showing Gazebo, RViz2 path planning, and PlotJuggler velocity/acceleration curves with and without payload)*

---

## Key Features

* **Sensor Fusion (`robot_localization`):** Extended Kalman Filter (EKF) fusing wheel odometry and IMU data to minimize drift during acceleration and braking.
* **SLAM & Localization:** 2D warehouse mapping via `slam_toolbox` and particle-filter localization via `nav2_amcl`.
* **Payload-Aware Motion Control (`amr_dynamics_control`):** Custom ROS 2 node exposing a `/set_payload` service. Based on a simplified rigid-body dynamic model (wheelbase, center-of-gravity height, friction coefficient μ, and tipping stability criteria), it computes safe acceleration/velocity limits and updates `controller_server` parameters on the fly via the ROS 2 Parameter API.
* **Automated Warehouse Mission:** State-machine node executing a pick-and-place cycle (navigate to loading zone → apply payload → transport with restricted dynamics → unload → return at nominal speed).
* **Reproducible Environment:** Fully containerized setup using Docker and `docker-compose` with X11/GPU forwarding.

---

## System Architecture

```text
[ Gazebo Simulator ]
   ├── /scan (LaserScan) ──────────┐
   ├── /imu (Imu) ─────────────────┼──► [ robot_localization (EKF) ] ──► /odometry/filtered
   └── /odom (Odometry) ───────────┘                 │
                                                     ▼
[ Map Server ] ──► /map ──► [ AMCL Localization ] ──► TF (map -> odom -> base_link)
                                                     │
                                                     ▼
[ Mission Manager (Python) ] ──► NavigateToPose ──► [ Nav2 Stack ]
       │                                             ▲         │
       ▼ (call /set_payload)                         │         ▼ /cmd_vel
[ Payload Dynamics Adapter ] ────────────────────────┘   [ Gazebo DiffDrive ]
  (updates max_vel, acc_lim via Parameter API)
```

---

## Repository Structure

```text
amr-warehouse-nav2/
├── docker/
│   ├── Dockerfile              # ROS 2 Jazzy + Nav2 + Gazebo Harmonic + PlotJuggler
│   └── docker-compose.yml      # Host networking, X11 & DRI/GPU passthrough
├── src/
│   ├── amr_description/        # Robot URDF/Xacro, inertia tensors, LiDAR & IMU plugins
│   ├── amr_gazebo/             # Warehouse SDF world and simulation launch files
│   ├── amr_navigation/         # Nav2, EKF, AMCL configs and pre-built warehouse map
│   └── amr_dynamics_control/   # Payload dynamics adapter & mission manager nodes
├── media/                      # Demo GIFs and telemetry plots
└── README.md
```

---

## Getting Started

### Prerequisites
* Ubuntu 22.04 / 24.04
* Docker & Docker Compose
* X11 display server (or XWayland)

### 1. Build and Run the Container

Allow Docker to connect to your X server:
```bash
xhost +local:docker
```

Build the image and start the container in detached mode:
```bash
cd docker
docker compose up -d --build
```

Enter the container shell:
```bash
docker compose exec ros2_amr bash
```

### 2. Build the ROS 2 Workspace

Inside the container:
```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

### 3. Run the Simulation & Navigation

*(Update launch commands below once packages are created)*

**Launch Gazebo warehouse world + Robot + EKF:**
```bash
ros2 launch amr_gazebo warehouse_sim.launch.py
```

**Launch Nav2 + AMCL + RViz2:**
```bash
ros2 launch amr_navigation navigation.launch.py
```

**Run Payload Dynamics Adapter & Mission Manager:**
```bash
ros2 launch amr_dynamics_control mission.launch.py
```

**Manual Payload Testing (via CLI):**
```bash
ros2 service call /set_payload amr_interfaces/srv/SetPayload "{mass: 50.0, cog_height: 0.45}"
```

---

## Dynamic Model Overview

To prevent cargo tipping and wheel slip when carrying heavy loads, the `payload_dynamics_node` enforces two physical constraints:

1. **Longitudinal Tipping & Slip Limit ($a_{\max}$):**
   $$a_{\max} = \min\left(\mu g,\ \frac{g \cdot L_{\text{front}}}{h_{\text{cog}}(m)}\right) \cdot k_{\text{safety}}$$
2. **Lateral Cornering Limit ($v_{\max}, \omega_{\max}$):**
   Restricts centripetal acceleration $a_c = v \cdot \omega$ to keep the resultant force vector within the stability polygon of the wheelbase.

---

## Tech Stack
* **Middleware:** ROS 2 Jazzy Jalisco
* **Simulation:** Gazebo Harmonic (`ros_gz`)
* **Navigation & Control:** Nav2, `robot_localization`, `slam_toolbox`
* **Languages:** Python 3 (`rclpy`), C++
* **Tools:** Docker, RViz2, PlotJuggler
