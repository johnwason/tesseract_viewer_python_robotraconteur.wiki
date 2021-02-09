Example to run the viewer

First, source `tesseract_python` workspace. Set `GAZEBO_MODEL_PATH` env variable:

    export GAZEBO_MODEL_PATH = ~/RR_Project/simulation/models

Make sure Robot Raconteur Python and Robot Raconteur Python Companion are installed.

Start the viewer service:

    python3 tesseract_viewer_python_service.py --urdf-file=~/RR_Project/simulation/standard_simulation/urdf/combined.urdf","--srdf-file=~/RR_Project/simulation/standard_simulation/urdf/combined.srdf

The service is now listening on HTTP port 8000 and RR port 59712. RR service name is `tesseract_viewer`. Connect browser to `http://localhost:8000` to see the scene.

Run the following to move the joints of Sawyer robot:

```
from RobotRaconteur.Client import *
import numpy as np
import time

c = RRN.ConnectService('rr+tcp://192.168.1.133:59712?service=tesseract_viewer')

print(c.joint_names)

joint_names = [f"right_j{i}" for i in range(6)]

# Set a static joint position
c.update_joint_positions(joint_names, np.array([1,-.2,.01,.3,-.5,-1.5]))

time.sleep(2)


#Play a joint trajectory
JointTrajectoryWaypoint = RRN.GetStructureType("com.robotraconteur.robotics.trajectory.JointTrajectoryWaypoint",c)
JointTrajectory = RRN.GetStructureType("com.robotraconteur.robotics.trajectory.JointTrajectory",c)

waypoints = []

for i in range(101):
    t = float(i)/10.0
    wp = JointTrajectoryWaypoint()
    wp.joint_position = np.deg2rad(15)*np.sin(2*np.pi*(t/10.0))*np.array([1,1,1,1,0,0])
    wp.time_from_start = t
    waypoints.append(wp)

traj = JointTrajectory()
traj.joint_names = joint_names
traj.waypoints = waypoints

c.update_trajectory(traj)

```