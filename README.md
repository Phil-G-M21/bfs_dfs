# MAZEBOT

A robot that goes into a maze it has never seen, maps the walls, and finds the shortest way out. It isn't finished yet. This repo is where it stands.

**Project page:** https://phil-g-m21.github.io/bfs_dfs/
**Search lab:** https://phil-g-m21.github.io/bfs_dfs/lab/

<img src="assets/photos/robot_front.jpg" width="320" alt="Version 1 robot with the HC-SR04 on a pan servo">

## How it started

Version 1 is a normal small robot: a blue aluminium 2WD chassis, two TT gear motors, a ball caster, a 3S LiPo on an XT60 lead, and an HC-SR04 ultrasonic sensor on a pan servo.

It drove and it could measure distance. What I didn't know was how a robot decides where to go next. So I stopped building and went to learn search: depth-first search, breadth-first search, frontiers, stacks and queues.

## What I learned about BFS and DFS

Both searches keep a frontier of cells the robot knows about but hasn't visited. DFS takes the newest one (a stack), so it dives down one corridor and backs up at dead ends. BFS takes the oldest one (a queue), so it spreads out evenly like a ripple.

I built a [3D lab](lab/) where a model of the robot has to physically drive to every cell the search explores. Same 11 by 11 maze for both:

| | Cells explored | Cells driven | Path |
|---|---:|---:|---:|
| BFS | 50 | 412 | 16 steps |
| DFS | 33 | 40 | 24 steps |

BFS finds the shortest path but drives back and forth across the maze. DFS barely moves but its path is longer. So the plan is: **explore with DFS, then run BFS on the saved map for the fast run.**

![BFS vs DFS on the same maze](assets/fig/bfs_vs_dfs.png)

## Version 2: Raspberry Pi, LiDAR and ROS 2

| Part | Pick | Job |
|---|---|---|
| Chassis | Double-layer mecanum kit, 4 x 370 encoder motors | Room for the Pi and LiDAR, odometry from encoders |
| LiDAR | SLAMTEC RPLIDAR C1 | 360 degree scans, ROS 2 driver |
| Brain | Raspberry Pi 4 (8 GB) | ROS 2 Jazzy, slam_toolbox, maze solver, dashboard |
| Muscles | ESP32-S3 N16R8 | PID on 4 wheels, encoders, IMU, odometry over USB serial |
| Drivers | 2 x TB6612FNG | Each drives two motors |
| IMU | MPU6050 | Heading when the mecanum wheels slip |
| Power | 3S LiPo, 5V 5A buck for the Pi | Switch, fuse and low-voltage alarm on the pack |

```
RPLIDAR C1 --USB--> Raspberry Pi 4 (ROS 2) <--USB serial--> ESP32-S3 --> 2 x TB6612 --> 4 motors
                     slam_toolbox, maze solver               PID, encoders, MPU6050
```

## Roadmap

1. **Version 1 and the search lab** - done
2. **Drive straight** - ESP32-S3 firmware with encoder counting, PID per wheel and mecanum moves. Pass: 2 m straight, within 2 cm of the line. *(next)*
3. **Talk to the Pi** - serial protocol plus a ROS 2 bridge node (`/odom` out, `/cmd_vel` in)
4. **See and map** - RPLIDAR C1 in RViz, then slam_toolbox while driving by hand
5. **Solve the maze** - map to cells, DFS explore, BFS speed run
6. **Navigate anywhere** - Nav2 in normal rooms

## Repo layout

```
index.html                      project page
lab/index.html                  3D BFS and DFS search lab (three.js, no build step)
docs/MAZEBOT_project_outline.pdf  first full write-up (written before the v2 parts, so it still plans a TF-Luna and 2WD)
assets/                         photos and figures
```

Firmware and ROS 2 packages will land here as they get written.

---

Philimon Gyamerah Afriyie Jr. · Computer engineering, GCTU, Accra · TechCamp Boot Camp
