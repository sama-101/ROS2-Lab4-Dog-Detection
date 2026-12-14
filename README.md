# Lab 4 – Dog Face Detection using ROS 2 and OpenCV

## Project Description

This project implements dog face detection using ROS 2 and OpenCV with a Haar Cascade classifier.

The system consists of two ROS 2 Python nodes:

1. **Image Publisher Node:** Reads frames from a video file and publishes them to `/image_raw`.
2. **Detection Node:** Receives the frames, detects dog faces, draws bounding boxes around detected dogs, and publishes the annotated images and detection data.

## Project Structure

```text
lab4_ws/
├── src/
│   ├── lab4_dog_detection/
│   │   ├── lab4_dog_detection/
│   │   │   ├── publisher_node.py
│   │   │   ├── detection_node.py
│   │   │   ├── models/
│   │   │   │   └── dog-cascade_40x40_rev2.xml
│   │   │   └── videos/
│   │   │       └── dog.mp4
│   │   ├── launch/
│   │   │   └── dog_detection.launch.py
│   │   ├── package.xml
│   │   └── setup.py
│   │
│   └── lab4_dog_detection_interfaces/
│       ├── msg/
│       │   └── BBox.msg
│       ├── CMakeLists.txt
│       └── package.xml
│
└── README.md
```

## Requirements

- Ubuntu 22.04
- ROS 2 Humble
- Python 3
- OpenCV
- cv_bridge
- rqt_image_view

## Custom Message

The project uses a custom message named `BBox.msg` to represent a detected bounding box.

```text
float64 x
float64 y
float64 w
float64 h
```

Where:
- `x`: X-coordinate of the bounding box.
- `y`: Y-coordinate of the bounding box.
- `w`: Width of the bounding box.
- `h`: Height of the bounding box.

## ROS 2 Topics

| Topic | Message Type | Description |
|---|---|---|
| `/image_raw` | `sensor_msgs/msg/Image` | Original video frames |
| `/image_with_detection` | `sensor_msgs/msg/Image` | Frames with detected dog faces and bounding boxes |
| `/raw_detection` | `lab4_dog_detection_interfaces/msg/BBox` | Bounding box coordinates for detected dogs |

## Installation and Build

Source ROS 2:

```bash
source /opt/ros/humble/setup.bash
```

Navigate to the workspace:

```bash
cd ~/lab4_ws
```

Build the packages:

```bash
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

## Running the Project

### Option 1: Run the nodes separately

Open two terminals.

**Terminal 1 – Detection Node:**

```bash
source /opt/ros/humble/setup.bash
source ~/lab4_ws/install/setup.bash

ros2 run lab4_dog_detection detection
```

**Terminal 2 – Image Publisher Node:**

```bash
source /opt/ros/humble/setup.bash
source ~/lab4_ws/install/setup.bash

ros2 run lab4_dog_detection publisher
```

Start the Detection Node before the Publisher Node.

### Option 2: Run both nodes using the launch file

```bash
source /opt/ros/humble/setup.bash
source ~/lab4_ws/install/setup.bash

ros2 launch lab4_dog_detection dog_detection.launch.py
```

## Viewing the Detection Results

To visualize the annotated images using `rqt_image_view`, open another terminal:

```bash
source /opt/ros/humble/setup.bash
source ~/lab4_ws/install/setup.bash

ros2 run rqt_image_view rqt_image_view
```

Select the following topic:

```text
/image_with_detection
```

## Testing the Detection Data

To inspect the published bounding box coordinates:

```bash
ros2 topic echo /raw_detection
```

To list available topics:

```bash
ros2 topic list
```

## Notes

- The video is played once from beginning to end. Run the Publisher Node again to replay it.
- The Detection Node must be running while the Publisher Node is publishing frames.
- The Haar Cascade XML file contains the trained classifier, so the original positive and negative training images are not required when running detection.
- The project uses OpenCV Haar Cascade detection, not a deep learning model.

## Pre-trained Model and Acknowledgment

This project uses a pre-trained Haar Cascade classifier for dog face detection.

The classifier file `dog-cascade_40x40_rev2.xml` was obtained from the GitHub repository by **Daniele Pettine**.

**Original Repository:** https://github.com/dpettine/pets-recognition

**Original Author:** Daniele Pettine

**License:** BSD 3-Clause License.

The pre-trained classifier was integrated into the ROS 2 Detection Node using OpenCV. The ROS 2 nodes, image publishing, detection processing, and bounding box publishing were implemented as part of this project.