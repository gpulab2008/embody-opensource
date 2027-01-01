# GPULab · 具身智能可视化 GPU 云电脑

**在本地电脑上，清晰地看见云端机器人每一次抬手、转身和落脚。**

[进入高清远程桌面 →](https://robot.gpulab.top)　·　[平台介绍](https://my.feishu.cn/wiki/RLi1wMmpAi7eNfkx9PKcJEc4nHf)　·　[具身智能知识库](https://my.feishu.cn/wiki/VDGpwwnrxiZMJzkc91scCOFJn8b)　·　[下载介绍 PDF](assets/gpulab.pdf)

GPULab 提供带 **Ubuntu 图形桌面** 的 GPU 云电脑。仿真和渲染在云端运行，你用本地键鼠旋转视角、修改参数、回放策略。选择预装镜像，就能直接打开 Isaac Sim、MuJoCo 等图形界面，无需在本机配置仿真环境。

[![远程桌面实景：MuJoCo 与 mjlab 窗口中的人形机器人、关节轮廓、地面网格和运行状态](assets/robot.jpg)](assets/robot.jpg)

**点击查看原图** · 看左上角的仿真步数，再看膝关节的弯曲角度和脚底与网格的接触位置。这些细节可以在同一个远程窗口里对照查看。

[快速开始](#快速开始) · [仿真实景](#仿真实景) · [预装镜像与项目指南](#预装镜像与项目指南) · [本地设备联调](#本地设备联调) · [费用与团队管理](#费用与团队管理)

## 快速开始

1. **选镜像**：登录 [robot.gpulab.top](https://robot.gpulab.top)，按任务选择预装环境。第一次体验可选 MuJoCo。
2. **选 GPU**：按镜像兼容性和显存需求选择 RTX 3090、RTX 4090、RTX 5090 或 A100 等机型，启动云电脑。使用 Isaac Sim 时请选择满足其光追要求的 RTX 机型。
3. **打开远程桌面**：按镜像指南启动示例，拖动鼠标切换视角，滚轮放大关节。实验结束后，在平台确认云电脑已关机。

### 动手试试：让机械臂末端对准目标

在云桌面下载本仓库的 [双关节机械臂场景](examples/arm.xml)（打开链接后选择 **Download raw file**），用 MuJoCo 查看器打开。也可以在已安装 `mujoco` 的 Python 环境中，进入文件所在目录运行：

```bash
python -m mujoco.viewer --mjcf=arm.xml
```

展开 **Control** 面板，缓慢拖动 `shoulder` 和 `elbow` 滑块，观察青色连杆与黄色末端。切到俯视角，试着让黄色球心对准地面的橙色圆环。

<details>
<summary>查看一组参考参数</summary>

将 `shoulder` 设为 `0`，`elbow` 设为 `1.57`（弧度）。两段连杆接近直角，末端应位于圆环正上方。从侧面看，两者仍有高度差。

</details>

## 仿真实景

### Isaac Sim · 从整个工位看到手边的物体

[![Isaac Sim 多工位机器人操作场景，中央机器人面向桌面托盘](assets/house.jpg)](assets/house.jpg)

先从全景确认工作台、料箱与机器人的相对位置，再把镜头推近托盘，观察机械臂末端是否到达预期位置。[打开 Isaac Sim 指南 →](https://my.feishu.cn/wiki/OfGpwboyIisOR9ksxgkcQEVRnGe)

### MuJoCo + mjlab · 对比姿态与步态

| 人形机器人 · 动作跟踪 | 小鸭子机器人 · 双足行走 |
| :--- | :--- |
| [![白色机器人与绿色参考姿态叠加](assets/yushu.jpg)](assets/yushu.jpg) | [![双足机器人在棋盘格地面上行走](assets/duck.jpg)](assets/duck.jpg) |
| 对照白色和绿色两组姿态，查看手腕、肩部和躯干的偏差。[进入 Unitree 指南](https://my.feishu.cn/wiki/SkeNwICOditebAkNq5ucxHd3n4g) | 以网格为参照，检查左右脚落点和机身倾斜。[进入 MicroDuck 指南](https://my.feishu.cn/wiki/NMzEwMLUNiSUQdkO7zhcc5n6nht) |

以上图片均可点击放大。仿真窗口中的 FPS 是仿真程序显示的数值，不代表远程桌面的传输帧率。实际交互流畅度也受网络、桌面分辨率和云端负载影响。

<details>
<summary>查看 Ubuntu 远程桌面全屏实景与平台登录页</summary>

![Ubuntu 远程桌面全屏实景及六项平台功能](assets/all.jpg)

![GPULab 登录页、知识库与飞书通知群入口](assets/portal.png)

</details>

## 预装镜像与项目指南

热门开源项目已在云端部署并打包为镜像。**点击项目名查看一键启动指南**，按任务选择对应镜像；具体版本和预装范围以平台说明为准。云桌面默认加速访问 GitHub、Codex 和 pip 软件源，方便拉取代码、补充依赖。

### Ubuntu、ROS 与 CUDA

| 基础镜像 | 使用指引 |
| :--- | :--- |
| Ubuntu 20.04 + ROS 1 Noetic | [启动 ROS 1 环境](https://my.feishu.cn/wiki/TG24wA7m3iU57ek8dDgc9Qs3nVe) |
| Ubuntu 22.04 + ROS 2 Humble | [启动 ROS 2 环境](https://my.feishu.cn/wiki/WoCCwOpQ2iOqfrkddZ3csp9knAf) |
| `ubuntu-22.04-595.58.03-cuda13.2` | [启动 CUDA 13.2 环境](https://my.feishu.cn/wiki/V0TpwQUNNiTghtkZxeockResnKh) |
| Ubuntu 24.04 | [启动基础桌面](https://my.feishu.cn/wiki/XfCaw7IxJiPiuOk3OCFcezwUnag) |

### 仿真、策略训练与模仿学习

| 任务 | 镜像与指南 |
| :--- | :--- |
| 三维场景、物理仿真与动作调试 | [Isaac Sim](https://my.feishu.cn/wiki/OfGpwboyIisOR9ksxgkcQEVRnGe) · [Isaac Gym](https://my.feishu.cn/wiki/YHN4w4HSIiJcQhk8rIwcvycwnWb) · [MuJoCo](https://my.feishu.cn/wiki/YHN4w4HSIiJcQhk8rIwcvycwnWb) |
| 运动控制策略训练 | [Isaac Lab](https://my.feishu.cn/wiki/AZrww19nNi9lNTkpiNTc1Ssinhg) · [mjlab](https://my.feishu.cn/wiki/DA9XwYN7lilUF5k6iyocPwZMnYc) |
| 模仿学习与参考动作跟踪 | [BeyondMimic](https://my.feishu.cn/wiki/HS6hwW1hRiCWVMk5bt0cxhdnn6v) · [SuperMimic](https://my.feishu.cn/wiki/KftvwRQC7irDKhkE1IJc4QZ5nOh) |
| 人体动作重定向与机器人训练 | [Unitree-RL-Mjlab + GVHMR + GMR](https://my.feishu.cn/wiki/SkeNwICOditebAkNq5ucxHd3n4g) |

Isaac Gym 与 MuJoCo 目前指向同一文档。灵巧手仿真等更多环境可在[知识库](https://my.feishu.cn/wiki/VDGpwwnrxiZMJzkc91scCOFJn8b)中查找。

### VLA 与世界模型

**[VLA 全流程：云端仿真采集数据 → 云端训练 → 部署](https://my.feishu.cn/wiki/LaBnwe0oQiLD4Xkb1vwcVUXqnRc)**

| 任务 | 项目与指南 |
| :--- | :--- |
| 视觉语言动作（VLA）：根据图像和指令预测动作 | [OpenVLA](https://my.feishu.cn/wiki/Y4Z9wbn4MiV1iXkC256crqLSnLb) · [π0.5 / π0](https://my.feishu.cn/wiki/NorVwaEN9iChw7kS3WScGhF7njV) · [蚂蚁灵波 LingBot-VLA 2.0](https://my.feishu.cn/wiki/X0j8we1JGi8ol0kbP0LcAjlVn9e) · GR00T N1.6 |
| 机器人操作应用 | [商超取货机器人 VLA](https://my.feishu.cn/wiki/GdrlwCB85iIRf9kpUypcioHwnhc) |
| 世界模型：预测场景变化 | [LeWorldModel](https://my.feishu.cn/wiki/JdbTwA3ixifZ8fk77r2cJWNfnGh) · [FastWAM](https://my.feishu.cn/wiki/XIb5wIDS7iopwYk0h0ecfjp7ncd) · [蚂蚁灵波 LingBot-VA 2.0](https://my.feishu.cn/wiki/VSTvwGxEyirLWLkKvgmcn5Bxnfb) |

### 腿足机器人、无人机与导航

| 开源项目 | 实验方向 |
| :--- | :--- |
| [MicroDuck 小鸭子](https://my.feishu.cn/wiki/NMzEwMLUNiSUQdkO7zhcc5n6nht) | 双足机器人步态调试 |
| [NavRL](https://my.feishu.cn/wiki/AVTLw418Iis7UMkLNB2canBVnvO) | 无人机仿真，在动态环境中学习安全飞行 |
| [NaVILA](https://my.feishu.cn/wiki/IiyKwPqKUi8nnokQHzYc3ueJnsc) | 机器狗视觉、语言与动作导航 |
| [Flamingo](https://my.feishu.cn/wiki/T6osw5l9IirXrika2EScxTh5nTm) | 基于 Isaac Lab 的腿足机器人训练 |
| [DualMap](https://my.feishu.cn/wiki/OyyKwkn2biZ6vKk6BPycrWsxnbd) | 机器人自然语言导航 |

## 本地设备联调

**本地机械臂或遥控器 → 本机 USB 接口 → 远程挂载 → 云端仿真程序**

将设备接到本地电脑，把对应 USB 接口映射到云桌面。使用遥控器时，可以在屏幕上观察虚拟机器人如何响应输入；接入机械臂时，可以先在云端开发环境中检查设备识别与通信状态。

## 费用与团队管理

- **按量付费**：关机后停止 GPU 计费。关闭远程窗口不等于关机，可开启空闲自动关机，减少闲置费用。
- **飞书提醒**：云电脑运行期间，每隔 **2 小时**向告警通知群发送提醒。可从平台登录页进入通知群。
- **团队配额**：企业可购买 **50 元面额的额度 Key**，按成员分发给研究人员或实习生，无需为每人单独配置高性能工作站。

---

本仓库提供平台使用指南和可运行的仿真示例，不包含云平台后端或第三方镜像。[MIT 许可](examples/LICENSE)仅适用于 `examples/` 中的示例代码，不涵盖平台截图、宣传资料或第三方项目。欢迎通过 Issues 反馈失效链接或提交新的实验示例。

**[启动 GPU 云电脑](https://robot.gpulab.top)**　·　[GPULab 官网 www.gpulab.top](https://www.gpulab.top)　·　[具身智能知识库](https://my.feishu.cn/wiki/VDGpwwnrxiZMJzkc91scCOFJn8b)
