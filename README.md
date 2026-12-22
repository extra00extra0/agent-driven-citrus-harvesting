# Agent-driven citrus harvesting robot with spectral perception and low-damage picking

**基于 Agent 决策的光谱感知与低损伤柑橘采摘机器人**

🏆 **First Prize · 中南地区赛一等奖** &nbsp; | &nbsp; **Team Leader · 队长**

2026 Chinese Collegiate Computer Design Competition  
Central-South Regional Competition · Artificial Intelligence Application Track  
2026 年中国大学生计算机设计大赛中南地区赛 · 人工智能应用赛道

[Hardware · 硬件结构](#hardware) · [Architecture · 系统架构](#architecture) · [Workflow · 采摘流程](#workflow)

## Project overview · 项目概述

**Background**  
Traditional harvesting robots often struggle to combine information from multiple sensors when deciding which fruit to pick. Avoiding fruit damage during picking and sorting fruit efficiently after harvest remain two further challenges.

**Project description**  
We developed a citrus harvesting robot that uses an AI agent to prioritize fruit and coordinate picking. A depth camera locates each fruit in 3D. A custom end-effector holds the fruit for spectral sugar content estimation before the robot decides whether to pick it. Operators can monitor the process and intervene through a web interface.

**项目背景**  
传统采摘机器人难以综合多种传感器的信息来决定采摘顺序。如何减少采摘过程中的果实损伤、提高采后分选效率，也是柑橘采收面临的难题。

**项目介绍**  
我们将糖度检测提前到采摘环节。机器人通过深度相机定位柑橘，由智能体（Agent）安排采摘顺序。机械臂将低损伤末端执行器移至目标位置，轻柔包覆果实并采集光谱，系统根据糖度估计值判断是否采摘。操作人员可以通过 Web 界面实时查看进度并干预采摘任务。

<a id="hardware"></a>
## Hardware · 硬件结构

The robot combines a RealSense D435i depth camera, a Jetson AGX Orin computer and a robotic arm. The close-ups show the picking mechanism and the optical probe used for spectral measurements.

机器人搭载 RealSense D435i 深度相机、Jetson AGX Orin 计算平台和机械臂。图中右侧展示了采摘末端执行器、光纤探头和微型光谱仪。

![Robot and components · 机器人整机与硬件组成](硬件结构图.png)

<a id="architecture"></a>
## Architecture · 系统架构

The agent coordinates perception and motion through a harvesting state machine. ROS 2 services control the arm, while the web interface displays runtime and error logs.

感知层负责柑橘识别、三维定位和光谱糖度检测。Agent 通过采摘状态机协调各个步骤，调用 ROS 2 服务控制机械臂。Web 界面展示运行日志和异常信息。

![Perception, decision-making and execution · 感知、决策与执行架构](系统框架图.png)

<a id="workflow"></a>
## Workflow · 采摘流程

The robot ranks detected fruit, approaches a target and measures its sugar content. If the reading exceeds the threshold, the robot picks the fruit. Otherwise, it moves on. If it loses the target or the signal is unstable, the agent can adjust the pose, retry or skip the fruit.

机器人对候选柑橘排序，靠近目标并检测糖度。糖度高于阈值时执行采摘，否则跳过当前果实。遇到目标丢失或光谱信号波动等情况时，Agent 可根据异常类型调整姿态、重新尝试或跳过目标。

![Picking decisions and recovery steps · 采摘决策与异常处理流程](流程图.png)

---

This repository contains the project overview and diagrams only.  
本仓库仅用于项目展示，包含项目介绍与图示。
