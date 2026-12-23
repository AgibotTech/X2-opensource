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
| Interaction robot | [`interaction-robot`](interaction-robot/) | On-robot voice interaction: local wake word, noise suppression, echo cancellation, and VAD; sends audio to the PC and plays replies over ROS |
| Interaction PC | [`interaction-pc`](interaction-pc/) | PC inference services: ASR and TTS, speaker embeddings and separation, knowledge base, vision, and a diagnostics Dashboard |
| SONIC teleoperation | [`sonic`](sonic/) | Pico headset whole-body teleoperation: local MuJoCo simulation and X2 T2D5 real-robot control, with KPlanner and the 45K-dual Tracker |
| X2 SuperMimic | [`X2-supermimic`](X2-supermimic/) | Human motion capture retargeting, imitation policy training, and MuJoCo validation. Simulation only; no real-robot deployment package. |

### The interaction modules depend on each other

`interaction-robot` (robot side) and `interaction-pc` (PC side) form one voice interaction system and must be deployed as a pair; neither alone completes the dialogue pipeline:

- **Split of work**: the robot side captures audio, cancels echo, suppresses noise, detects the wake word, and plays replies; the PC side runs recognition, speaker embeddings, separation, the knowledge base, vision, and LLM inference.
- **Connection**: the robot calls the PC services over token-authenticated HTTP.
- **Both required**: the robot side alone has no inference services to call; the PC side alone has no device to start a session.
- **Hardware**: the robot side runs on the Lingxi X2 PC2 (Jetson Orin NX); the PC side needs a dedicated GPU host (24 GB VRAM, 32 GB RAM, 120 GB disk).
- **Version alignment**: both repositories are released in step on `main`; mixing versions is not guaranteed to be interface-compatible.

## Getting started

```bash
git clone --recursive <repository-url>
```

If the repository is already cloned without submodules:

```bash
git submodule update --init --recursive
```

See each module's `README.md` for dependencies, building, and usage.

`sonic` stores its large runtime files in Git LFS. Install [Git LFS](https://git-lfs.com/) (`git lfs install`) before cloning, otherwise that directory only contains pointer files and cannot run. The other modules contain no LFS files.

## License

Original code in each module is licensed as described in its `LICENSE` file; third-party components remain under their own licenses.
