# OpenPaws：开源四足机器人框架

OpenPaws 是一个专为构建基于FOC电机的机器人而设计的开源框架。该项目致力于为机器人爱好者和开发者提供低成本、模块化且跨平台的软硬件解决方案。  

## 我们的理念

OpenPaws 是一个由开源社区创建并为开源社区服务的项目。我们秉持透明、协作与创新的原则，通过分享成果，助力机器人生态系统的成长，并赋能他人在此基础上继续开发。  

## BOM清单  
| 序号 | 模块名称 | 数量 | 预算 | 推荐 |
| -------- | -------- | -------- | -------- | -------- |
| 1 | 框架结构(3D打印) | 耗材1公斤 | 100元 |3D打印 |
| 2 | FOC机器人关节电机 | 12只 | 500/只 | 小米CyberGear 或者 宇树GO-M8010-6 |
| 3 | 机器人集成板 | 1块 | 200元 | [SANPO机器人集成板](https://gitcode.com/sanpo/robot) 或者 [MIT Cheetash SPINE](https://gitcode.com/wangpuhk1/openpaws/tree/main/hardware/mit_solution) |
| 4 | 小电脑 | 1块 | 500-2000元 | 树莓派4B以上或者Nvidia Jetson系列等 |

- 框架结构可使用3D打印或者CNC，3D打印稳定性差，仅适用于学习电机控制, CNC可用于实际项目，但是成本较高
- 3D_model/v1/STL中是3D打印文件，螺孔位置已适配小米CyberGear电机，如果使用宇树电机，可以访问3D_model/v1/solidworks中的机械结构源文件，进行调整。
- 12只电机成本较高，可以先调试集成一个关节(3只电机)
- 小米CyberGear使用CAN通信，宇树GO-M8010-6使用RS485，宇树电机预留2个XT30(2+2)接口，电机串行连接较简单
- 小电脑主要用于运行ROS系统和人工智能推理，可根据实际需要选择，与集成板通常使用SPI进行通信

## 腿部组装演示

<video width="600" height="400" autoplay="true" src="https://raw.gitcode.com/wangpuhk1/openpaws/blobs/1c974428668513996d60145d5c0e01b2fc28309f/leg.mp4"></video>

机器人组装指南请查阅 3D_model/v1/solidworks 文件夹中的 OpenPaws.SLDASM 文件。此为 SolidWorks 装配文件，需使用 SolidWorks 软件打开。  

## 安装步骤

## 第一步：WSL2 配置（适用于Windows 10/11）

（若已使用Linux系统，请跳过此步骤。）

**1. 启用虚拟化功能**

- 打开任务管理器 → ​**​Performance​**​ tab → Verify ​**​Virtualization​**​ is enabled.
- 若未启用，需在 BIOS/UEFI 设置中开启.

​**2. ​安装 WSL2**

```bash
# Powershell
wsl --install -d Ubuntu-22.04  # Install Ubuntu distribution
wsl --set-default-version 2    # Set WSL2 as default
wsl --update                   # Update WSL kernel
```

​**​3. 安装 X Server 以支持图形界面**

- 从[sourceforge.net](https://sourceforge.net/projects/xlauncher/)下载 ​**​[XLaunch](https://sourceforge.net/projects/xlauncher/)**

- 启动 XLaunch 并勾选 ​**​"Disable access control"​**​，以允许 Docker 图形界面显示
- 在 XLaunch 的 **​"Additional parameters"​**" 字段中添加 -nogl，强制使用软件渲染而非 GPU 加速的 OpenGL

## Step 2: Docker 安装

​**1. ​如果是Windows系统，需要安装Docker Desktop**

- 下载 [Docker Hub](https://hub.docker.com/editions/community/docker-ce-desktop-windows).
- 在 Docker Desktop 设置中启用 ​**​WSL2 Integration​**。

​**2. ​在 WSL2（Ubuntu 终端）中配置 Docker**

```bash
# Add Docker's official GPG key andrepository
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

## Step 3: 项目配置与 Docker 运行

**1. 克隆代码仓库**

```bash
# Clone from GitHub (primary)
git clone https://github.com/wangpuhk1/openpaws.git

# Alternative mirror (if GitHub is inaccessible) 
git clone https://gitcode.com/wangpuhk1/openpaws.git
```

**2. 拉取并配置 Docker 镜像**

```bash
docker pull docker.1ms.run/fishros2/ros:melodic-desktop-full
docker tag docker.1ms.run/fishros2/ros:melodic-desktop-full openpaws:v2.2
```

**​3. 启动支持图形界面的容器**

```bash
# On Host Machine (Windows/WSL2, Ubuntu), 
# Enable GUI Support
xhost +

# Launch Container
docker run -it --name openpaws --net=host --privileged -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY -e GDK_SCALE=1.5 -e GDK_DPI_SCALE=0.8 -v "$(pwd)/openpaws:/root/openpaws" openpaws:v2.2
```

## Step 4: ROS工作空间构建（容器内）​

**1. ​安装依赖项**

```bash
apt-get update && apt install ca-certificates
cd /root/openpaws/software/ROS1
rosdep install --from-paths src --ignore-src -r -y
```

**2. 编译ROS功能包**

```bash
cd /root/openpaws/software/ROS1
source /opt/ros/melodic/setup.bash
catkin_make
```

## Step 5: 启动Gazebo仿真（容器内）​

```bash
cd /root/openpaws/software/ROS1

source devel/setup.bash  # Load ROS environment variables

roslaunch openpaws_config gazebo.launch
```

<img src="readme/gazebo.png" width="500px">

## Step 6: 启动遥控操作

```bash
# --------------------------------
# On Host Machine (Windows/WSL2, Ubuntu)
# --------------------------------
# 1. Open a new terminal window in WSL2/Ubuntu
# 2. Attach to the running Docker container

docker exec -it openpaws /bin/bash

# --------------------------------
# Inside Docker Container
# --------------------------------
# Navigate to ROS workspace and initialize environment

cd /root/openpaws/software/ROS1
source devel/setup.bash
# Launch teleoperation interface with GUI support
roslaunch openpaws_teleop teleop.launch
```

## Step 7: 硬件集成

驱动机器人运动，需实现以下功能：

- 根据集成板提供的SPI协议规则，以编程方式控制关节电机并读取其角度。  

- 订阅 [trajectory_msgs/JointTrajectory](http://docs.ros.org/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html) 消息。该ROS消息包含12个自由度的关节电机角度数据，驱动机器人运动。

- 通过 [sensor_msgs/JointState](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/JointState.html) 将所有关节电机的当前角度发布至'joint_states'话题。

## 社区

加入开发者社区交流创意、答疑解惑与协作开发： 

- [Discord Channel](https://discord.gg/qjGJGtSM)
- [QQ群] 760101443 
- [wechat/微信]

<img src="readme/code.jpg" width="300px">

## License

OpenPaw 采用 MIT 许可证。详情参见 LICENSE 文件。

## 致谢

部分代码与设计借鉴自以下项目：
[Cheetah](https://github.com/mit-biomimetics/Cheetah-Software)  
[Champ](https://github.com/chvmp/champ)  
[3D model Design](https://oshwhub.com/gulu666/detector-disaster-scene-3d-reconstruction-robot-dog)  
感谢他们的贡献！
