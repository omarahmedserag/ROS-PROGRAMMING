# ROS Programming Workspace

This repository contains a ROS 2 Python workspace for a simulated TurtleBot 3. It includes movement examples, image and 3D detection examples, navigation configuration, maps, and a Gazebo world.

## Repository Structure

```text
.devcontainer/                  Development container configuration
.github/workflows/              Container build and validation workflows
src/cmp9767_tutorial/
  cmp9767_tutorial/             ROS 2 Python nodes
  config/                       SLAM configuration
  maps/                         Saved navigation map
  params/                       Navigation parameters
  resource/                     ROS package resource marker
  test/                         Package lint tests
  worlds/                       Gazebo simulation world
USAGE.md                        Development environment usage guide
LICENSE                         Project license
```

## Available Nodes

| Command | Description |
| --- | --- |
| `mover` | Basic movement example |
| `move_square` | Drives the robot in a square |
| `move_circle` | Drives the robot in a circle |
| `image_projection_1` | Projects a detected object into a 3D image frame |
| `image_projection_2` | Performs the second image projection example |
| `detector_basic` | Runs basic object detection |
| `detector_3d` | Runs 3D object detection |
| `counter_3d` | Counts detected 3D objects |
| `tf_listener` | Demonstrates frame transformation listening |
| `demo_inspection` | Runs the inspection demonstration |

## Open in a Development Container

Open this repository in VS Code and choose **Reopen in Container**. The development container provides the ROS 2 environment and dependencies.

## Build the Workspace

```bash
cd /workspace
colcon build --symlink-install
source install/setup.bash
```

The workspace directory may differ when using a local installation. Run the build commands from the directory that contains `src/`.

## Run a Movement Example

```bash
source install/setup.bash
ros2 run cmp9767_tutorial move_square
```

For a circular path:

```bash
ros2 run cmp9767_tutorial move_circle
```
