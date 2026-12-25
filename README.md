<p align="center"><img src="assets/banner.svg" width="100%" alt="Capstone: Full Self-Driving Stack: Waypoints, traffic lights and drive-by-wire on a real and simulated car"></p>

> *A learning project from 2018, kept for reference and no longer maintained. The work continues in [Path Planning for Autonomous Vehicles](https://github.com/sharathsrini/Path-Planning-For-Autonomous-Vehicles).*

The final project of the Udacity Self-Driving Car Engineer Nanodegree, built as team **Auto.io**: a set of ROS nodes that drives a car around a track, stops at red lights and controls the throttle, brake and steering. The same code runs in the simulator and on Udacity's test car.

**Team:** Nahas Pareekutty (lead), [Yogesh Mahawar](https://github.com/yogeshmahawar), [Sharath Srinivasan](https://github.com/sharathsrini).

### Architecture

<table>
<tr><td width="90%" align="center"><img src="readme_image_1.png" width="100%" alt="ROS nodes and topics in the system"><br><sub>ROS nodes and topics in the system</sub></td></tr>
</table>

```mermaid
flowchart LR
    TL["Traffic light detector<br/>camera → red light waypoint"] --> WU
    BW["Base waypoints"] --> WU["Waypoint updater<br/>next 100 waypoints<br/>with target speeds"]
    WU --> WF["Waypoint follower<br/>pure pursuit → twist"]
    WF --> DBW["Drive-by-wire node"]
    DBW --> T["Throttle: PID"]
    DBW --> S["Steering: yaw controller<br/>+ low-pass filter"]
    DBW --> B["Brake: proportional,<br/>in newton-metres"]
```

### The parts

- **Waypoint updater.** Publishes the next 100 waypoints ahead of the car with a target speed for each. When a red light is ahead it lowers those speeds so the car slows smoothly and stops at the line, using the current speed and a maximum deceleration to size the braking zone.
- **Throttle.** A PID loop on the gap between current and target speed, tuned to accelerate without oscillating.
- **Steering.** Turns the requested linear and angular velocity into a steering angle from the steering ratio and wheelbase, with capped acceleration and a low-pass filter to remove jitter.
- **Brake.** Proportional to how much the car needs to slow down, converted to torque from the car's mass and wheel radius.

<table>
<tr><td width="50%" align="center"><img src="imgs/unity.png" width="100%" alt="Simulator view"><br><sub>Simulator view</sub></td><td width="50%" align="center"><img src="imgs/select_waypoint.png" width="100%" alt="Recording waypoints for the test lot"><br><sub>Recording waypoints for the test lot</sub></td></tr>
</table>

### Run it

```bash
git clone https://github.com/sharathsrini/Capstone-Project.git
cd Capstone-Project
pip install -r requirements.txt
cd ros && catkin_make && source devel/setup.sh
roslaunch launch/styx.launch      # then start the simulator
```

A [`Dockerfile`](Dockerfile) is included if you do not have ROS installed. Use `launch/site.launch` on the real car. The simulator and the ROS skeleton are Udacity's.

### Credits

The final project of Udacity's Self-Driving Car Engineer Nanodegree, by Nahas Pareekutty, Yogesh Mahawar and Sharath Srinivasan as team Auto.io. The ROS skeleton and simulator are Udacity's (MIT). The waypoint follower is from Autoware, © Nagoya University, and the `dbw_mkz` messages are from Dataspeed. Both keep their own notices in their files.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
