# mbot + ORB-SLAM3（ROS 2）仿真工程说明文档

## 一、项目简介

本工程基于 **ROS 2 Humble + Gazebo**，构建了一套用于移动机器人（mbot）的视觉 SLAM 仿真系统。机器人模型在 Gazebo 中运行，通过机载相机获取图像数据，并使用 **ORB-SLAM3（ROS2 版本）** 实现单目视觉定位与建图。

本仓库包含两个主要部分：

* **mbot_description**：机器人模型、传感器描述以及 Gazebo 仿真环境；
* **ORB_SLAM3_ROS2**：ORB-SLAM3 的 ROS 2 封装，用于订阅相机图像并运行 SLAM 算法。

本工程仅进行仿真，不涉及真实硬件。

---

## 二、运行环境与依赖

### 1. 操作系统与基础环境

* 操作系统：Ubuntu 22.04 LTS
* ROS 2 版本：Humble
* CMake 版本：3.22.1
* OpenCV 版本：4.5.4
* Gazebo：随 ROS 2 Humble 安装

### 2. 其他工具

* Git
* Git Large File Storage（Git LFS，用于管理 ORB-SLAM3 词典文件）

---

## 三、ORB-SLAM3 获取方式

本工程使用的 ORB-SLAM3 ROS 2 封装来源如下：

* 仓库地址：
  [https://github.com/zang09/ORB_SLAM3_ROS2](https://github.com/zang09/ORB_SLAM3_ROS2)

该仓库已集成 ORB-SLAM3 核心代码及 ROS 2 接口，用于直接订阅 ROS 2 图像话题并运行 SLAM。

### 词典文件说明

ORB-SLAM3 使用的词典文件 `ORBvoc.txt` 体积较大（约 138 MB），已通过 **Git LFS** 进行管理。首次克隆仓库后，请确保已正确下载词典文件。

---

## 四、工程结构说明

ROS 2 工作空间结构如下：

```
mbot_slam3_ws
├── src
│   ├── mbot_description        # mbot 机器人模型与 Gazebo 仿真
│   └── ORB_SLAM3_ROS2          # ORB-SLAM3 ROS2 封装
```

其中：

* `mbot_description` 中包含 URDF/Xacro 文件、相机传感器定义、Gazebo world 以及启动文件；
* `ORB_SLAM3_ROS2` 中包含 ORB-SLAM3 源码、配置文件、词典文件及 ROS 2 节点。

---

## 五、编译步骤

### 1. 编译 ORB-SLAM3

进入 ORB-SLAM3 ROS2 包目录，执行官方提供的编译脚本：

```bash
cd src/ORB_SLAM3_ROS2
./build.sh
```

该步骤用于编译 ORB-SLAM3 核心库。

---

### 2. 编译 ROS 2 工作空间

回到工作空间根目录，使用 colcon 进行编译：

```bash
cd ~/mbot_slam3_ws
colcon build
```

编译完成后，记得加载环境变量：

```bash
source install/setup.bash
```

---

## 六、运行步骤

### 1. 启动 Gazebo 仿真环境

使用 mbot_description 中提供的启动文件加载机器人与仿真场景：

```bash
ros2 launch mbot_description display_mbot_gazebo.launch.py
```

该命令将：

* 启动 Gazebo；
* 加载 mbot 机器人模型；
* 启动机载相机传感器并发布图像话题。

---

### 2. 图像话题说明

mbot 的相机传感器在 `mbot_description` 包中定义，Gazebo 会自动通过 ROS 2 接口发布相机图像话题。

ORB-SLAM3 **直接订阅该相机话题**，不需要额外编写图像订阅或转发节点。

---

### 3. 启动 ORB-SLAM3

在加载完仿真环境并确认相机图像正常发布后，启动 ORB-SLAM3 单目模式：

```bash
ros2 run orbslam3 mono \
  ~/orbslam_vocab.txt \
  ~/absolutely_final_config.yaml
```

其中：

* `orbslam_vocab.txt` 为 ORB-SLAM3 词典文件；
* `absolutely_final_config.yaml` 为相机与 SLAM 参数配置文件。

---

## 七、Git LFS 说明

由于 ORB-SLAM3 词典文件体积较大，本工程使用 Git LFS 进行管理。

克隆仓库后，如未自动下载大文件，请执行：

```bash
git lfs pull
```

否则 ORB-SLAM3 将无法正常运行。

---


## 八、说明

本工程主要用于教学、课程设计及算法验证场景，侧重于 ROS 2、Gazebo 与 ORB-SLAM3 的集成流程，而非系统工程优化或实时性能评估。

如需进一步扩展，可加入 IMU、轮速计或导航算法模块。
