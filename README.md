# IESL RoboGames 2023

A Webots controller in C++ for IESL RoboGames 2023, School Category. A KUKA youBot collects small boxes from a stack and distributes them across a row of drop-off points.

![RoboGames 2023 arena in Webots](docs/arena.jpg)

## How it works

- **Navigation:** GPS gives the robot's position. Proportional control drives the omnidirectional base in a straight line to each target, scaling the two axes so that both arrive together.
- **Preparation:** the robot first nudges the boxes into alignment so that they can be gripped reliably.
- **Pick and place:** the gripper takes boxes in pairs where possible to save trips. Some pairs are separated and placed one at a time.
- **Finish:** the base stops and the simulated time taken is printed in minutes.

The positions are written for this arena layout, so a different layout needs new coordinates in `main()`.

## Running it

1. Install [Webots R2023b](https://cyberbotics.com). A Windows build of the controller is included.
2. Open `worlds/RoboGames 2023 School Category.wbt`.
3. On macOS or Linux, or after changing the code, open `controller.cpp` in the Webots editor and choose **Build**.
4. Press play.

## Repository layout

| Path | Contents |
|---|---|
| `controllers/controller/controller.cpp` | Navigation and pick-and-place sequence |
| `controllers/controller/base.h` | Omnidirectional base control |
| `controllers/controller/arm.h`, `gripper.h` | Arm poses and gripper |
| `worlds/` | The competition world |

## Author

Nimesh Muthunayaka
