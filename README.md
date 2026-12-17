# AgiBot X2 Open Source Modules

[简体中文](README-cn.md) | **English**

This repository collects the open-source modules for Lingxi X2 as Git submodules. Each module can be cloned and built independently.

| Module | Directory | Description |
| --- | --- | --- |
| SLAM | [`slam`](slam/) | LiDAR-inertial odometry and visual mapping/localization: FAST-LIO, RTAB-Map, and 3D-BBS relocalization, with mapping and localization modes |
| PnC | [`pnc`](pnc/) | Navigation stack built on Nav2 1.1.18: path planning and tracking, obstacle avoidance, works with open-source SLAM or the robot's native localization |
| Perception | [`perception`](perception/) | Stereo perception: depth estimation, local elevation maps, occupancy grids, and YOLO semantic segmentation |
| mc-rl | [`mc-rl`](mc-rl/) | End-to-end RL locomotion: Isaac Lab training, MuJoCo Sim2Sim validation, and ROS 2 on-robot deployment |
| x2_rl_deploy | [`x2_rl_deploy`](x2_rl_deploy/) | MuJoCo simulation deployment: run the dance policy, joystick control, and ONNX policy replacement |

## Getting started

```bash
git clone --recursive <repository-url>
```

If the repository is already cloned without submodules:

```bash
git submodule update --init --recursive
```

See each module's `README.md` for dependencies, building, and usage.

## License

Original code in each module is licensed as described in its `LICENSE` file; third-party components remain under their own licenses.
