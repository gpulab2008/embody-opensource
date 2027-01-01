# GPULab · 具身智能可视化 GPU 云电脑

> **在新标签页打开链接**：按住 `Ctrl`（Windows / Linux）或 `⌘`（Mac）单击链接，也可以用鼠标中键点击。

**[进入 GPULab 云电脑 → www.gpulab.top](https://www.gpulab.top/)**　·　[具身智能知识库](https://my.feishu.cn/wiki/VDGpwwnrxiZMJzkc91scCOFJn8b)　·　[高清远程桌面实际样例](#远程桌面实拍)　·　[首次使用](#首次使用)

在普通笔记本上也能打开带有非常流畅的远程图形化界面的GPU云电脑（3090 4090 5090 a100等GPU型号随意切换 关机不计费），![大家再也不用购买昂贵的GPU电脑了](assets/gpu-highlight.svg)。**仿真和训练在云端 GPU 上运行，本地无需安装整套仿真环境。**

## 云端一键启动 · 25 个项目与环境入口

**点击项目名打开对应的飞书启动指南**，按指南在 [GPULab](https://www.gpulab.top/) 选择预装镜像。打开指南不会启动计费实例。

| 想做什么 | 点击打开启动指南 |
| :--- | :--- |
| **具身 仿真** | [**Isaac Sim**](https://my.feishu.cn/wiki/OfGpwboyIisOR9ksxgkcQEVRnGe) · [**Isaac Gym**](https://my.feishu.cn/wiki/YHN4w4HSIiJcQhk8rIwcvycwnWb) · [**MuJoCo**](https://my.feishu.cn/wiki/YHN4w4HSIiJcQhk8rIwcvycwnWb) |
| **强化学习** | [**Isaac Lab**](https://my.feishu.cn/wiki/AZrww19nNi9lNTkpiNTc1Ssinhg) · [**mjlab**](https://my.feishu.cn/wiki/DA9XwYN7lilUF5k6iyocPwZMnYc) |
| **模仿学习与动作跟踪** | [BeyondMimic](https://my.feishu.cn/wiki/HS6hwW1hRiCWVMk5bt0cxhdnn6v) · [SuperMimic](https://my.feishu.cn/wiki/KftvwRQC7irDKhkE1IJc4QZ5nOh) · [Unitree-RL-Mjlab + GVHMR + GMR](https://my.feishu.cn/wiki/SkeNwICOditebAkNq5ucxHd3n4g) |
| **视觉语言动作模型（VLA）** | [OpenVLA](https://my.feishu.cn/wiki/Y4Z9wbn4MiV1iXkC256crqLSnLb) · [π0.5 / π0](https://my.feishu.cn/wiki/NorVwaEN9iChw7kS3WScGhF7njV) · [蚂蚁灵波 LingBot-VLA 2.0](https://my.feishu.cn/wiki/X0j8we1JGi8ol0kbP0LcAjlVn9e) |
| **VLA 实战** | [仿真采集 → 云端训练 → 部署](https://my.feishu.cn/wiki/LaBnwe0oQiLD4Xkb1vwcVUXqnRc) · [商超取货机器人](https://my.feishu.cn/wiki/GdrlwCB85iIRf9kpUypcioHwnhc) |
| **世界模型** | [LeWorldModel](https://my.feishu.cn/wiki/JdbTwA3ixifZ8fk77r2cJWNfnGh) · [FastWAM](https://my.feishu.cn/wiki/XIb5wIDS7iopwYk0h0ecfjp7ncd) · [蚂蚁灵波 LingBot-VA 2.0](https://my.feishu.cn/wiki/VSTvwGxEyirLWLkKvgmcn5Bxnfb) |
| **腿足机器人** | [MicroDuck 小鸭子](https://my.feishu.cn/wiki/NMzEwMLUNiSUQdkO7zhcc5n6nht) · [Flamingo（Isaac Lab）](https://my.feishu.cn/wiki/T6osw5l9IirXrika2EScxTh5nTm) |
| **飞行与导航** | [NavRL 无人机动态避障](https://my.feishu.cn/wiki/AVTLw418Iis7UMkLNB2canBVnvO) · [NaVILA 机器狗导航](https://my.feishu.cn/wiki/IiyKwPqKUi8nnokQHzYc3ueJnsc) · [DualMap 自然语言导航](https://my.feishu.cn/wiki/OyyKwkn2biZ6vKk6BPycrWsxnbd) |
| **ROS 开发** | [Ubuntu 20.04 + ROS 1 Noetic](https://my.feishu.cn/wiki/TG24wA7m3iU57ek8dDgc9Qs3nVe) · [Ubuntu 22.04 + ROS 2 Humble](https://my.feishu.cn/wiki/WoCCwOpQ2iOqfrkddZ3csp9knAf) |
| **基础镜像** | [Ubuntu 22.04 + 驱动 595.58.03 + CUDA 13.2](https://my.feishu.cn/wiki/V0TpwQUNNiTghtkZxeockResnKh) · [Ubuntu 24.04](https://my.feishu.cn/wiki/XfCaw7IxJiPiuOk3OCFcezwUnag) |


## 远程桌面实际样例

**点击下图查看原图。** 在同一个 MuJoCo 窗口里，既能看清人形机器人的手指、膝关节和脚底姿态，也能读到左上角的仿真步数和运行状态。调整策略后，可以直接在桌面里回放动作。

[![GPULab 远程桌面：MuJoCo 人形机器人、坐标轴与仿真状态](assets/robot.jpg)](assets/robot.jpg)

| [MicroDuck 双足仿真](https://my.feishu.cn/wiki/NMzEwMLUNiSUQdkO7zhcc5n6nht) | [宇树机器人动作对照](https://my.feishu.cn/wiki/SkeNwICOditebAkNq5ucxHd3n4g) | [Isaac Sim 多工位场景](https://my.feishu.cn/wiki/OfGpwboyIisOR9ksxgkcQEVRnGe) |
| :---: | :---: | :---: |
| [![小鸭子机器人与障碍物](assets/duck.jpg)](assets/duck.jpg) | [![人形机器人与参考姿态叠加显示](assets/yushu.jpg)](assets/yushu.jpg) | [![三维工作台、货箱与机器人](assets/house.jpg)](assets/house.jpg) |

图中 FPS 为仿真程序显示的帧率，不代表远程桌面的传输帧率。实际交互流畅度还取决于网络和云端负载。

## 首次使用

1. **选项目**：例如，想看双足机器人走路，先打开 [MicroDuck 启动指南](https://my.feishu.cn/wiki/NMzEwMLUNiSUQdkO7zhcc5n6nht)。
2. **开云电脑**：登录 [www.gpulab.top](https://www.gpulab.top/)，按指南选择对应的预装镜像和 GPU，确认费用后开机。可选机型包括 RTX 3090、4090、5090 和 A100，具体以平台库存为准。
3. **连接图形桌面**：按照平台提示连接 Ubuntu 桌面，在终端执行指南中的示例命令，打开仿真窗口查看动作。
4. **结束实验**：保存结果，在平台确认云电脑已关机。平台按量收费，关机后停止计算计费；仅关闭远程桌面窗口不等于关机。

## 开发与设备支持

- **本地 USB 设备接入**：将本地 USB 接口远程挂载到云电脑，连接机械臂、遥控器等设备，与云端仿真环境联调。
- **代码与依赖下载**：默认提供 GitHub、Codex 和 pip 等常用开发服务的访问加速。
- **费用管理**：支持闲时自动关机；云电脑运行期间每隔 2 小时向飞书告警群发送提醒。团队可通过配额 Key 分配实验预算。

<details>
<summary>查看平台功能总览与登录界面</summary>

![Ubuntu 远程桌面与 GPULab 功能总览](assets/all.jpg)

![GPULab 登录界面与使用说明](assets/login.png)

</details>

本仓库汇总 GPULab 云端镜像的使用指南与实拍素材，不包含云平台后端或第三方项目源码。欢迎通过 Issue 补充镜像使用经验或反馈失效链接。
