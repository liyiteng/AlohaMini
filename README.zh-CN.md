# AlohaMini2

[English](README.md) | **简体中文**

[![加入 Discord](https://img.shields.io/badge/Discord-Join%20chat-blue)](https://discord.gg/CacMUBaFgJ) [![在 X 上关注我们](https://img.shields.io/twitter/follow/liyitengx?style=social)](https://x.com/liyitengx)

AlohaMini2 是一款面向具身智能研究的双臂移动机器人。相比 AlohaMini1，二代电动升降机构的晃动明显减小，升降更平稳。加固后的底盘最大载荷可达 70 kg，自制物料成本仍低于 1,000 美元。

所有打印件都可以用拓竹 P2S 打印，方便在家搭建机器人，开展真机操作实验。

## 更新日志

- [2026-12-27] [AlohaMini Framework](https://github.com/AlohaMini/alohamini-framework/blob/main/README.zh-CN.md) 集成了 40 多种机器人策略与训练算法，支持快速标定、VR 遥操作、ROS 2、仿真和真机基准评测。
- [2026-06-06] AlohaMini2 发布。底盘最大载荷 70 kg，升降载荷 30 kg，单臂负载 1 kg，单臂自由度 6+1，臂展 52 cm，自制物料成本低于 1,000 美元。
- [2026-02-26] 新增在 AlohaMini 上微调和部署 π0.5 的指南（`examples/pi0.5_openpi`）。
- [2025-12-18] 发布 URDF 和仿真资源（`AlohaMini1/simulation/src/Aloha/`）。
- [2025-11-27] 发布 STEP 格式的 CAD 文件（`AlohaMini1/hardware/mobile_base/step/`）。

## AlohaMini2 的硬件升级

### 硬件架构

| 项目 | AlohaMini | AlohaMini2 |
|---|---|---|
| 机械臂 | [SO-ARM100 / SO-ARM101](https://github.com/TheRobotStudio/SO-ARM100) | [AM-ARM200](https://github.com/liyiteng/AM-ARM) |
| 移动底盘 | [mobile_base1](AlohaMini1/hardware/mobile_base/) | [mobile_base2](AlohaMini2/hardware/mobile_base2/) |
| 打印机要求 | 大尺寸 FDM 打印机（热床尺寸 ≥ 380 mm） | 消费级拓竹 P2S |

### 性能对比

| 项目 | AlohaMini | AlohaMini2 |
|---|---|---|
| 底盘最大载荷 | 10 kg | 70 kg |
| 升降载荷 | 5 kg | 30 kg |
| 升降稳定性 | 标准 | 显著提升 |
| 单臂负载 | 0.3 kg | 1 kg |
| 臂展 | 40 cm | 52 cm |
| 单臂自由度 | 5+1 | 6+1 |
| 相机数量 | 5 | 5（前视、后视、胸部及左右腕部） |

AlohaMini2 的硬件 CAD 文件、URDF 和软件均已开源。

## 实物展示

<p align="center">
  <img src="AlohaMini1/docs/media/alohamini_git.png" alt="AlohaMini 机器人" width="100%"/>
</p>

## 物料清单（BOM）

> 下表仅列出机器人本体的主要部件，不含遥操作主臂。

| 部件 | 型号及说明 | 数量 | 参考单价（美元） |
|---|---|---|---|
| 标准舵机 | 飞特 STS-3215（12 V，用于从臂和底盘） | 11 | 约 16 |
| 大扭矩舵机 | 飞特 STS-3095（12 V，95 kg·cm，用于升降机构和机械臂大扭矩关节） | 7 | 约 50 |
| 总线舵机控制板 | 微雪（Waveshare） | 2 | 约 5 |
| 主控板 | 树莓派 5（2 GB） | 1 | 约 93 |
| 相机 | 720p USB，焦距 2.4 mm | 5 | 约 17 |
| 全向轮 | 127 mm（74A） | 3 | 约 40 |
| 12 V 电池 | 11200 mAh 锂离子电池 | 2 | 约 16 |
| 结构件 | 拓竹 P2S 打印，约需 6 kg 耗材 | — | — |
| **合计** | — | — | **约 950** |

查看[完整物料清单及中美采购链接](AlohaMini2/docs/BOM.md)。主控板也可换用 Jetson Orin Nano 或其他支持 USB 3.0 的单板计算机。

## 快速上手

1. **采购零件** — 按照[物料清单](AlohaMini2/docs/BOM.md)核对型号和数量，备齐零件。
2. **打印结构件** — 参考[打印指南](AlohaMini2/docs/print_guide.md)，使用拓竹 P2S 打印全部结构件，约需 6 kg 耗材。
3. **组装机器人** — 按照[组装指南](AlohaMini2/docs/assembly_guide.md)完成装配。机械臂已预装的情况下，整机组装约需 120 分钟。
4. **安装软件并开始遥操作** — 从下方选择一套软件，按照对应指南完成安装和标定，即可控制机器人。

### 选择软件方案

两套方案都支持遥操作、数据采集、训练和评估，任选一套即可开始。

| 软件 | 适用场景 |
|---|---|
| **[AlohaMini Framework](https://github.com/AlohaMini/alohamini-framework/blob/main/README.zh-CN.md)** | 希望尝试 40 多种机器人策略与训练算法、在真机上对比策略表现，或使用 ROS 2、仿真和 VR 遥操作。 |
| **[LeRobot 适配包](https://github.com/liyiteng/lerobot_alohamini)** | 已在使用 Hugging Face LeRobot，或希望沿用 LeRobot 的训练和部署流程。 |

#### AlohaMini Framework 主要功能

- **一秒标定** — 双臂摆到 Home 位后，按一次回车即可同时标定。
- **[ROS 2](https://github.com/AlohaMini/alohamini-framework/blob/main/docs/zh-CN/ros2.md)** — 使用 [Joy-Con 遥操作](https://github.com/AlohaMini/alohamini-framework/blob/main/docs/zh-CN/ros2.md#joy-con-遥操)，查看实时相机画面，或用 MoveIt 规划机械臂运动。
- **[仿真](https://github.com/AlohaMini/alohamini-framework/blob/main/docs/zh-CN/simulation.md)** — 支持 MuJoCo、EmbodiChain、ManiSkill 和 RoboTwin，涵盖物理仿真、任务开发、数据集生成和 Sim-to-Real 研究。
- **[训练与部署](https://github.com/AlohaMini/alohamini-framework/blob/main/docs/zh-CN/training.md#策略选择)** — 支持 40 多种策略的训练与微调，包括 AM-ACT、π0.5、GR00T N1.7、LingBot-VLA 2.0、FastWAM 和 Spirit v1.5。支持本地推理，部分策略还支持[云端 GPU 推理](https://github.com/AlohaMini/alohamini-framework/blob/main/docs/zh-CN/training.md#云端推理)。
- **[AlohaMini-Bench 真机评测](https://github.com/AlohaMini/alohamini-framework/blob/main/docs/zh-CN/benchmark.md)** — 在 AlohaMini2 Pro 上对比不同策略的表现。评测覆盖桌面抓放、擦白板等 6 项任务，包含 36 张通用题卡和 4 张语言指令题卡。

## 产品系列

| 型号 | 舵机 | 底盘 | 适用场景 | 国内官方店铺 |
|---|---|---|---|---|
| **AlohaMini2** | STS-3215 标准舵机 | 3D 打印底盘 | 自行搭建、研究与开发 | [淘宝](https://item.taobao.com/item.htm?abbucket=9&id=1015799132286) |
| **AlohaMini2 Pro** | STS-3250 工业级舵机 | 金属加固底盘 | 高强度科研与实验室使用 | [淘宝](https://item.taobao.com/item.htm?abbucket=9&id=1015799132286) |

## 联系方式

- 邮箱：liyiteng+github@gmail.com
- 微信：liyiteng
- 视频与教程：哔哩哔哩 / YouTube / TikTok

## 团队

AlohaMini 由 **Li Yiteng** 和 **Wu Zhiyong** 共同创立，现由 AlohaMini 团队持续研发与维护。

## 致谢

感谢开源机器人社区的贡献。

**ALOHA · LeKiwi · SO-ARM100 · SO-ARM100-Track-Axis · Pi-0.5 · LeRobot · Hugging Face**

## 支持 AlohaMini

如果这个项目对你有帮助，欢迎给仓库点个 Star，关注项目更新，或加入 [Discord 社区](https://discord.gg/CacMUBaFgJ)参与交流。
