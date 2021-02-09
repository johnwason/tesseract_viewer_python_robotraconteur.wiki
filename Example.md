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

c = RRN.ConnectService('rr+tcp://192.168.1.133:59712?service=tesseract_viewer')

joint_names = [f"right_j{i}" for i in range(6)]

c.update_joint_positions(joint_names, np.array([1,-.2,.01,.3,-.5,-1.5]))
```