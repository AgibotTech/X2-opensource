# AgiBot X2 Open Source Modules

**简体中文** | [English](README.md)

本仓库以 Git 子模块汇总灵犀 X2 的开源模块，各模块可独立克隆、独立构建。

| 模块 | 目录 | 说明 |
| --- | --- | --- |
| SLAM | [`slam`](slam/) | 激光惯性里程计与视觉建图定位：FAST-LIO、RTAB-Map、3D-BBS 重定位，支持建图与定位两种模式 |
| PnC | [`pnc`](pnc/) | 基于 Nav2 1.1.18 的导航栈：路径规划与跟踪、避障，可搭配开源 SLAM 或机器人原生定位 |
| Perception | [`perception`](perception/) | 双目感知：深度估计、局部高程地图、占据栅格与 YOLO 语义分割 |
| mc-rl | [`mc-rl`](mc-rl/) | 强化学习运动控制全链路：Isaac Lab 训练、MuJoCo Sim2Sim 验证、ROS 2 真机部署 |
| x2_rl_deploy | [`x2_rl_deploy`](x2_rl_deploy/) | MuJoCo 仿真部署：运行舞蹈策略、手柄控制与 ONNX 策略替换 |
| 交互机器人端 | [`interaction-robot`](interaction-robot/) | 机器人端语音交互：本地唤醒与降噪、回声消除、语音活动检测，把待推理音频送往 PC 再经 ROS 播放 |
| 交互 PC 端 | [`interaction-pc`](interaction-pc/) | PC 推理服务：语音识别与合成、声纹与分离、知识库、视觉理解，以及 Dashboard 诊断 |
| SONIC 遥操作 | [`sonic`](sonic/) | 基于 Pico 头显的全身遥操作：本地 MuJoCo 仿真与 X2 T2D5 实机遥操作，含 KPlanner 与 45K-dual Tracker |
| X2 SuperMimic | [`X2-supermimic`](X2-supermimic/) | 人体动捕重定向、模仿策略训练和 MuJoCo 仿真验证，仅用于仿真，不提供真机部署包 |

### 交互模块互相依赖

`interaction-robot`（机器人端）与 `interaction-pc`（PC 端）共同组成完整的语音交互系统，两者必须配对部署，单独使用其中一个无法完成对话链路：

- **分工**：机器人端负责拾音、回声消除、降噪、唤醒词检测和播报；PC 端负责识别、声纹、分离、知识库、视觉和大模型推理。
- **连接**：机器人端通过带令牌校验的 HTTP 接口调用 PC 端服务。
- **缺一不可**：只有机器人端时，没有可调用的推理服务；只有 PC 端时，没有设备来发起会话。
- **硬件要求**：机器人端运行在灵犀 X2 的 PC2（Jetson Orin NX）；PC 端需要独立 GPU 主机（24 GB 显存、32 GB 内存、120 GB 磁盘）。
- **版本对齐**：两个仓库按 `main` 分支同步发布，跨版本混用不保证接口兼容。

## 获取

```bash
git clone --recursive <仓库地址>
```

已克隆但未拉取子模块时执行：

```bash
git submodule update --init --recursive
```

各模块的依赖、构建与使用方式见对应目录的 `README-cn.md`。

`sonic` 通过 Git LFS 存放大文件运行时资源，克隆前请先安装 [Git LFS](https://git-lfs.com/)（`git lfs install`），否则该目录只会得到指针文件而无法运行。其余模块不含 LFS 文件。

## 许可证

各模块自有代码的许可证见对应目录的 `LICENSE`，第三方组件适用各自许可证。
