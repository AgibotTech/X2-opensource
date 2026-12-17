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

## 获取

```bash
git clone --recursive <仓库地址>
```

已克隆但未拉取子模块时执行：

```bash
git submodule update --init --recursive
```

各模块的依赖、构建与使用方式见对应目录的 `README-cn.md`。

## 许可证

各模块自有代码的许可证见对应目录的 `LICENSE`，第三方组件适用各自许可证。
