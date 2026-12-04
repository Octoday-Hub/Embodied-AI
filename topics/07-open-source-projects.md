
# 机器人系统与开源硬件

收录开源机器人与硬件项目，重点介绍项目功能、硬件方案、官方代码和复现所需资料，帮助开发者快速找到适合自己的机器人项目。


## 目录

<a id="new-projects"></a>

**🆕 本期新增（点项目名直达项目详情）**

  - 🧍 [GR00T-WholeBodyControl](#project-nvlabs-gr00t-wholebodycontrol) — NVIDIA 人形全身控制平台，SONIC 把行走、遥操作与 VLA 执行统一到一个策略
  - 🧍 [RP1](#project-roboparty-rp1) — RoboParty 的全栈开源人形，24 到 42 自由度四档配置
  - 🧍 [Roboto Origin](#project-roboparty-roboto-origin) — RoboParty 四个月手搓并全流程开源的人形原型机，结构、电气、训练与部署全部开放
  - 🐕 [Sesame 四足机器人](#project-dorianborian-sesame-robot) — ESP32 平价四足，8 个舵机加 OLED 表情屏，创客入门首选
  - 🐕 [MindPaw 桌面机器狗](#project-ace-trump-tech-mindpaw) — 低成本 ESP8266 桌面机器狗，语音、手势、网页遥控与大模型对话
  - 🐕 [CHAMP](#project-chvmp-champ) — 沿用 MIT Cheetah 分层控制思路的四足步态框架，含 Gazebo 仿真与导航
  - 🦾 [reBot DevArm](#project-seeed-projects-rebot-devarm) — 矽递 Seeed 全栈开源六轴桌面臂，公开图纸、BOM 与 Isaac Sim 接口
  - 🦾 [SmallRobotArm](#project-skyentificgit-smallrobotarm) — 六个步进电机驱动的开源六轴臂，绕开伺服与谐波减速器
  - 🦾 [Faze4](#project-source-robotics-faze4-robotic-arm) — 全 3D 打印六轴臂，打印摆线针轮减速箱做出低背隙，约一千个零件
  - 🚗 [OOMWOO](#project-makerspet-oomwoo) — 扫地机耗材加 3D 打印件自建的 ROS2 扫地机器人，树莓派配激光雷达
  - 🚗 [FOC 轮腿机器人](#project-skythinker616-foc-wheel-legged-robot) — 轮腿并联机器人全套资料，SolidWorks、STM32 FOC 驱动与 ESP32 图传
  - 🚗 [AlohaMini2](#project-liyiteng-alohamini) — 双臂升降移动机器人，官方 BOM 约 950 美元，对接 LeRobot 训练 ACT 与 π0.5
  - 👁️ [GLIM](#project-koide3-glim) — GPU 加速的通用三维定位建图框架，一套代码适配旋转式、非重复扫描与固态 LiDAR
  - 👁️ [KISS-ICP](#project-prbonn-kiss-icp) — 波恩大学极简 LiDAR 里程计，自适应体素配准、免调参跨雷达泛化
  - 👁️ [MASt3R-SLAM](#project-rmurai0610-mast3r-slam) — 借 MASt3R 重建先验的实时稠密 SLAM，直接在视频流上跟踪与重建
  - 👁️ [OpenVINS](#project-rpng-open_vins) — 视觉惯性导航开源平台，MSCKF 与 SLAM 路标增广两类 EKF 估计器加在线标定
  - 👁️ [RoboPianist](#project-google-research-robopianist) — CoRL 2023 双灵巧手弹钢琴基准，MuJoCo 建模一对 Shadow 灵巧手与 88 键钢琴
  - 👁️ [GraspXL](#project-zdchan-graspxl) — 强化学习生成 50 万以上物体的目标驱动抓取轨迹，覆盖多种灵巧手
  - 🧠 [StarVLA](#project-starvla-starvla) — 可插拔 VLA 代码库，模型、数据、训练器与评测共用同一套接口
  - 🧠 [Psi0](#project-physical-superintelligence-lab-psi0) — 人形 VLA 基础模型，海量人类视频预训练加少量真机轨迹后训练
  - 🧠 [lingbot-vla](#project-robbyant-lingbot-vla) — 强调工程可用的开源 VLA 基础模型，权重、微调脚本与真机部署齐全
  - 🧩 [dimOS](#project-dimensionalos-dimos) — 绕过 ROS 的物理空间智能体操作系统，纯 Python 串起感知、空间记忆与闭环
  - 🧩 [ROS MCP Server](#project-robotmcp-ros-mcp-server) — 把 Claude、GPT 经 MCP 接入 ROS 与 ROS2，自然语言直接变成话题与服务
  - 🏋️ [mjlab](#project-mujocolab-mjlab) — 用 MuJoCo Warp 复刻 Isaac Lab 接口的轻量仿真训练框架
  - 🏋️ [MimicKit](#project-xbpeng-mimickit) — 一套代码复现 7 种动作模仿算法，共享环境接口方便横向对比
  - 🏋️ [TienKung-Lab](#project-open-x-humanoid-tienkung-lab) — 北京人形创新中心为天工开源的 IsaacLab 流程，含 AMP 先验与 MuJoCo 复核
  - 🎮 [GMR](#project-yanjieze-gmr) — 把人体动作实时重定向到 17 种以上人形机型，TWIST 的核心组件
  - 🎮 [TWIST2](#project-amazon-far-twist2) — PICO 头显加一根网线直连 G1 的全身遥操作与动作采集系统
  - 🎮 [dex-retargeting](#project-dexsuite-dex-retargeting) — 人手到灵巧手的关节角重定向库，覆盖 Shadow、Allegro、Leap 等手型
  - 📚 [Embodied-AI-Guide（具身智能技术指南）](#project-tianxingchen-embodied-ai-guide) — Lumina 社区的中文具身智能知识库，从动手路线到算法、基础设施与硬件全景


**🤖 机器人项目（按首字母排序）**
  - [🦾 1. 整机与开源硬件](#硬件整机)
    - [人形机器人](#hardware-humanoid)
    - [四足机器人](#hardware-quadruped)
    - [机械臂与桌面机器人](#hardware-arms)
    - [移动机器人](#hardware-mobile)
  - [👁️ 2. 感知与操作算法](#感知操作)
    - [SLAM 与感知](#algo-slam)
    - [抓取与操作](#algo-grasping)
  - [🧠 3. 具身模型与平台工具链](#模型平台)
    - [具身模型](#model-vla)
    - [平台与工具链](#model-platform)
  - [🛠️ 4. 数据、训练与遥操作](#数据训练)
    - [学习与训练框架](#data-rl)
    - [数据采集与遥操作](#data-teleop)
    - [教程与知识库](#data-tutorial)

   


<a id="existing-projects"></a>


## 🤖 机器人项目

<a id="open-source-projects"></a>

<a id="hardware"></a>
<a id="硬件整机"></a>

<a id="humanoid"></a>

### 🦾 1. 整机与开源硬件

涵盖人形、四足、机械臂与移动机器人项目及相关硬件资源。

<a id="hardware-humanoid"></a>
#### 人形机器人


<a id="project-nvlabs-gr00t-wholebodycontrol"></a>

<p align="center">
  <img src="datasets-img/nvlabs-gr00t-wholebodycontrol.jpg"
       alt="GR00T-WholeBodyControl"
       height="300">
</p>

<h3 align="center"><strong>01. GR00T-WholeBodyControl</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>NVIDIA 开源的人形全身控制代码库，把 SONIC 训练、TensorRT 部署与 VR 遥操作串成一条链路，让一套策略同时覆盖行走、爬行与 VLA 执行，面向人形研究者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>SONIC 把行走、爬行、遥操作与 VLA 执行统一到运动跟踪这一个训练任务上，单个策略覆盖多类动作而无需分任务微调；Universal Token 控制器每拍输出 64 维潜动作 token、控制频率 50 Hz，可接受 SMPL 姿态、G1 动作参考与遥操作信号三类输入；发布 3 个 Unitree G1 检查点（默认、低延迟遥操作、航向归一化 v1.1），部署走 C++ 加 TensorRT 引擎推理，便于在机载计算机上实时运行；配套动作重定向与 Isaac Teleop 工具链，PICO 头显采集的 VR 数据可直接回流成训练参考；训练侧提供 PPO 训练栈与 Bones-SEED 动作数据处理管线，可在 Isaac Lab 中从零训练或基于检查点微调。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件项目，无自带硬件——训练与仿真需一台 Linux 加 NVIDIA GPU 工作站并安装 Isaac Lab；实机部署需自备 Unitree G1 人形机器人与机载计算机（官方已适配 Jetson AGX Orin），遥操作需 PICO VR 一体机与 Isaac Teleop 客户端；具体机型与依赖版本以官方文档为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/NVlabs/GR00T-WholeBodyControl">GR00T-WholeBodyControl</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://nvlabs.github.io/GR00T-WholeBodyControl/">官方文档</a>

<a id="project-roboparty-rp1"></a>

<p align="center">
  <img src="datasets-img/roboparty-rp1.jpg"
       alt="RP1"
       height="300">
</p>

<h3 align="center"><strong>02. RP1</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>RoboParty 的全栈开源人形平台，把机械、电控、ROMOMO 关节模组、RP Hand 灵巧手与训练部署代码放进同一套栈，解决子系统文档割裂的问题，面向整机研发团队。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>支持 24 / 28 / 30 / 42 自由度四档整机配置，躯干、手臂与灵巧手可按需求阶梯选配；ROMOMO 关节模组与 RP Hand 灵巧手各自带固件和上位机工具，可先单独台架测试再上整机；实时控制链路跑 500 Hz，动作解码加串联机构正逆解，带急停与高频反馈回路，避免策略输出与关节执行错拍；训练侧覆盖 AMP、BeyondMimic、Parkour、MimicLite、UFO、PBFM 等多种人形运动与模仿方法，可横向对比算法效果；硬件资料细到 CAD、原理图、PCB、Gerber、BOM 与装配 SOP，另附 URDF / MJCF 模型与 Isaac Lab 训练工作区。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>ROMOMO 关节模组若干套（按 24 / 28 / 30 / 42 DoF 配置选型，型号与数量见 rp1_hardware 仓库）；RP Hand 灵巧手 2 只（型号以官方为准）；机载 Linux 主控 1 台加 USB-CAN 桥接板；电源管理模块与急停开关；铝合金 / 碳纤维结构件 1 套；IMU 与相机模组若干；完整元件表以官方 BOM 为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Roboparty/RP1">RP1</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://roboparty.com">项目主页</a>

<a id="project-roboparty-roboto-origin"></a>

<p align="center">
  <img src="datasets-img/roboparty-roboto-origin.jpg"
       alt="Roboto Origin"
       height="300">
</p>

<h3 align="center"><strong>03. Roboto Origin</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>上海萝博派对（RoboParty）四个月手搓并全流程开源的人形原型机，结构、电气、训练与部署全部开放，整机可按淘宝采购加嘉立创打样独立复现，面向想从零做一台人形机器人的创客与实验室。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>结构、电气、训练、部署全流程开源：rpo_hardware 给出 V2.0 机械图纸、STL、PCB Gerber / 原理图与 BOM，rpo_description 提供 URDF / MJCF 模型；训练基于 Isaac Lab 2.1.1 与 rsl_rl，仓库自带直接训练流程并支持 Sim2Sim 迁移到 MuJoCo，部署侧 roboparty_deploy 是 ROS 2 Humble 的模块化框架，负责 IMU、电机驱动与推理接入；官方称整机可完全通过淘宝采购与嘉立创打样 DIY 组装，并已跑通行走与奔跑；V2.0 把电源与通信整合为单板，新增腰部机械限位开关、限位销标定流程与背板主控开关；还附带导航（roboparty_navigation）与 XR 遥操作（roboparty_xr_teleop）模块；许可分层明确：聚合层 GPL-3.0、硬件 CERN-OHL-W-2.0、文档 CC-BY-SA-4.0。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无整机现货，按开源硬件自建：V2.0 机械结构件（STL / CAD 与装配图，淘宝下单加工）、单板主控 PCB（Gerber / 原理图 / BOM，嘉立创打样）、USB2CAN 通信板、OrangePi / RDK 机载主机、IMU、关节电机与电池组（型号与数量以官方 BOM 为准）；软件侧需要 Ubuntu + ROS 2 Humble，训练需带 NVIDIA GPU 的工作站跑 Isaac Lab 2.1.1；V2.0 与 V1.0（atom01）硬件互不兼容，装配前需确认版本。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Roboparty/roboto_origin">roboto_origin</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://roboparty.com/roboto_origin/doc">官方文档</a>

<a id="project-agibot-x1"></a>

<p align="center">
  <img src="datasets-img/agibot-x1.jpg"
       alt="AgiBot X1"
       height="300">
</p>

<h3 align="center"><strong>04. AgiBot X1</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>智元机器人开源的模块化高自由度人形机器人，以自研 AimRT 中间件为骨架，用强化学习做运动控制，配套提供模型推理、平台驱动、软件仿真三类模块的完整代码。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>工程化程度较高，推理、驱动、仿真三块拆成独立模块，可以只取其中一块接入自己的系统；中间件用自研 AimRT，支持多语言与多种通信后端，适合作为大型机器人软件架构的学习样本；强化学习控制流程有完整示例，能跑通从仿真训练到实机部署的链路；官方提供开发指南与模块注释，对二次开发比较友好；硬件设计单独放在 agibot_x1_hardware 仓库，软件硬件可以分开跟进。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>模块化人形本体，具体关节数量与尺寸以官方硬件仓库 agibot_x1_hardware 为准；软件侧依赖自研 AimRT 中间件，支持 x86 与 ARM 平台。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/AgibotTech/agibot_x1_infer">推理</a> · <a href="https://github.com/AgibotTech/agibot_x1_train">训练</a> · <a href="https://github.com/AgibotTech/agibot_x1_hardware">硬件</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://aimrt.org/">AimRT 官方文档</a>

<a id="project-berkeley-humanoid-lite"></a>


<p align="center">
  <img src="datasets-img/berkeley-humanoid-lite.png"
       alt="Berkeley Humanoid Lite V1 人形机器人"
       height="300">
</p>

<h3 align="center"><strong>05. Berkeley Humanoid Lite V1</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向人形机器人研究的开源平台，开放机械结构、执行器设计、底层控制及强化学习工具链，适合学习人形机器人系统集成。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>支持强化学习驱动的行走与遥操作抓取；开放 CAD、低层控制、机器人模型、Isaac Lab 训练及真机部署相关资料。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>无刷电机、模块化 3D 打印摆线减速器、关节电机控制器、CAN 通信总线、IMU 和机载计算平台。V1 的具体执行器及控制器配置以对应版本的 BOM 为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td><a href="https://github.com/HybridRobotics/Berkeley-Humanoid-Lite">Berkeley Humanoid Lite</a></td>
    </tr>
  </tbody>
</table>

<a id="project-engineai-humanoid"></a>

<p align="center">
  <img src="datasets-img/engineai-humanoid.jpg"
       alt="EngineAI Humanoid"
       height="300">
</p>

<h3 align="center"><strong>06. EngineAI Humanoid</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>深圳众擎机器人开源的雙足机器人运动控制算法，基于 MIT Cheetah Software 的腿部控制框架改造，面向 SA01、PM01 等机型提供端到端神经网络拟人步态实现。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>算法源自 MIT 的 Cheetah Software，属于经过学术验证的腿部控制体系，理解门槛比从零写低得多；代码按 common、config、robot、scripts 等模块拆分，机器人建模、闭链映射等关键算法单独成目录，便于替换或复用；用 LCM 做数据记录与调试，与 MIT 系工具链兼容；工程以 C++ 为主，适合作为双足控制算法的入门参考；官方机型 SA01 与 PM01 有对应的实机验证。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>面向众擎 SA01 / PM01 双足机器人；控制算法运行在机器人本体计算单元上，依赖 LCM 通信中间件。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/engineai-robotics/engineai_humanoid">engineai_humanoid</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/mit-biomimetics/Cheetah-Software">MIT Cheetah Software</a>

<a id="project-fourier-n1"></a>

<h3 align="center"><strong>07. Fourier N1</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>傅利叶智能开源的人形机器人 N1 项目，提供硬件设计、BOM、装配指南与 Fourier-GRX SDK 等全套资料，是少数把整机图纸开放到零件级别的人形产品。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>面向 N1 机型开放了结构设计、物料清单与装配流程，按图可以复现出整机；配套 Fourier-GRX SDK 封装了底层运动接口，文档站单独维护，包含安装、运行模式、接口说明与任务示例；硬件与软件资料分开组织，硬件侧适合做结构参考，软件侧适合做控制算法验证；傅利叶在康复机器人与外骨骼方向有多年产品积累，整机的工程可靠性有保障。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>傅利叶 N1 人形本体；软件侧通过 Fourier-GRX SDK 接入，SDK 文档站用 Jekyll 维护。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/FFTAI/fourier-grx-N1">fourier-grx-N1 文档</a> · <a href="https://github.com/FFTAI/Wiki-GRx-Pipeline">GRx 开发管线</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://fftai.github.io/fourier-grx-N1/">Grex 文档站</a>

<a id="project-k-bot"></a>

<p align="center">
  <img src="datasets-img/k-bot.jpg"
       alt="K-Bot"
       height="300">
</p>

<h3 align="center"><strong>08. K-Bot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>K-Scale Labs 开源的全栈人形机器人平台，目标是让人人都能拥有一台机器人，从机械结构到控制软件整体开放。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>主打「人人都能拥有」的低成本路线，整机方案按消费级定价设计；代码按子模块组织，用一条命令就能把所有子模块更新到最新 master；项目处于公开 alpha 阶段，官方明确提示会有破坏性变更，适合关注早期形态而不适合直接做产品；提供 Discord 社区、文档站与赏金任务，社区参与度较高；开发者套件即便不满意也支持全额退款，说明官方对可用性有一定信心。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>K-Scale Labs 自研人形本体，面向开发者套件销售；控制软件运行在机载计算单元。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/kscalelabs/kbot">K-Bot</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://url.kscale.dev/docs">官方文档</a> · <a href="https://url.kscale.dev/discord">Discord</a>

<a id="project-openloong"></a>

<p align="center">
  <img src="datasets-img/openloong.jpg"
       alt="OpenLoong 青龙"
       height="300">
</p>

<h3 align="center"><strong>09. OpenLoong 青龙</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>人形机器人（上海）有限公司孵化并运营的全栈开源人形机器人项目，按「云端大脑—具身小脑—具身实体—具身数据」四层组织，覆盖从操作系统到本体硬件的完整链路。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>国内少数由国家队背景企业主导的全栈开源项目，层级划分清晰，每一层都能单独取用；云端大脑层采用多内核设计，可在 Linux 与 LiteOS 之间按设备资源情况选择；具身小脑侧重动力学控制，包含 MPC 与 WBC 等成熟算法栈；硬件设计、训练平台、技能调度框架分别有独立仓库，便于按需跟进；适合做国产人形机器人技术栈的整体性了解。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>青龙人形机器人本体，硬件系统单独开放；控制侧基于 MPC + WBC 的动力学算法栈，训练侧有 OpenLoong-Gymloong 平台。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/loongOpen/OpenLoong">OpenLoong</a> · <a href="https://github.com/loongOpen/OpenLoong-Dyn-Control">动力学控制</a> · <a href="https://github.com/loongOpen/OpenLoong-Hardware">硬件系统</a> · <a href="https://github.com/loongOpen/OpenLoong-Gymloong">训练平台</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/loongOpen/OpenLoong-Framework">项目框架</a>

<a id="project-phonebot"></a>

<p align="center">
  <img src="datasets-img/phonebot.jpg"
       alt="PhoneBot 复用手机的人形机器人"
       height="300">
</p>

<h3 align="center"><strong>10. PhoneBot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>加州大学洛杉矶分校 RoMeLa 实验室的低成本开源人形机器人，把一部普通 Android 手机当作躯干上的感知、计算与交互中枢，配合 13 个舵机驱动的下半身完成行走与视觉跟随。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>整机高 48.3 cm、含手机重约 1.8 kg、13 个主动自由度，硬件成本约 400 美元（不含手机）；手机提供相机、IMU、无线连接与板载算力，无需另购感知设备；手机与腿机构之间没有电源线硬连，指令经 Wi-Fi 下发给机载单板机再驱动舵机；行走策略在仿真中用强化学习训练并专门处理舵机力矩上限；展示了双足行走、视觉跟人与从趴地起身。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>13 个 DYNAMIXEL XL430-W250-T 舵机、一部普通 Android 手机、机载小型单板机、USB 转 TTL 的 U2D2 接口、3S 锂电池与 DC 转换器、模块化连杆与躯干结构件。当前版本没有手臂。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td>暂未核实到可公开访问的官方 GitHub 仓库，官方项目页：<a href="https://phonebot.dev/">phonebot.dev</a></td>
    </tr>
  </tbody>
</table>

配套资料：[论文 arXiv:2610.08737](https://arxiv.org/abs/2610.08737)

<a id="project-toddlerbot"></a>


<p align="center">
  <img src="datasets-img/toddlerbot.png"
       alt="ToddlerBot 2.0 人形机器人"
       height="300">
</p>

<h3 align="center"><strong>11. ToddlerBot 2.0</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向机器人学习与全身运动操作研究的开源人形机器人平台，提供仿真、遥操作、强化学习及视觉操作相关工具链。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>支持全向行走、全身动作及双手操作任务；提供 MuJoCo 仿真、强化学习、关键帧动作、全身遥操作和视觉操作策略，适合研究运动控制与操作能力的结合。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>3D 打印结构件、Dynamixel 舵机、Jetson 计算平台、定制电源与通信 PCB、摄像头及相关线束。具体配置按对应版本的官方文档核对。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td><a href="https://github.com/hshi74/toddlerbot">ToddlerBot 官方代码与文档</a></td>
    </tr>
  </tbody>
</table>

<a id="project-unitree-qmini"></a>

<p align="center">
  <img src="datasets-img/unitree-qmini.jpg"
       alt="Unitree Qmini"
       height="300">
</p>

<h3 align="center"><strong>12. Unitree Qmini</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树科技开源的低成本双足机器人，所有结构件都能用 3D 打印机做出来，按模块化方式像搭乐高一样快速装配，面向爱好者、教学与研究场景。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>整机完全开源，从物料清单、电气系统框图到 STEP 结构文件和装配 SOP 全部提供，拿到资料就能下手；定位极低门槛，官方强调是可负担的人形入门平台；结构件全 3D 打印，改设计只需改模型，试错成本低；配套 URDF 模型与 RoboTamer4Qmini 控制框架，装配完就能跑起来；适合作为高校课程设计或机器人竞赛的载体。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>全 3D 打印结构件 + 低成本舵机方案；提供完整 BOM、电气框图与 STEP 模型；核心软件栈为 RoboTamer4Qmini。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/Qmini">Qmini</a> · <a href="https://github.com/vsislab/RoboTamer4Qmini">控制框架 RoboTamer4Qmini</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/unitreerobotics/Qmini/blob/main/Qmini_DIY.pdf">DIY 说明 PDF</a>
<a id="project-bambot"></a>

<p align="center">
  <img src="datasets-img/bambot.jpg"
       alt="Bambot"
       height="300">
</p>

<h3 align="center"><strong>13. Bambot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用一条 SO-100 机械臂加一套 LeKiwi 底盘拼出来的低成本人形机器人，15 个舵机配三个全向轮，硬件成本约 300 美元，3D 打印件与采购清单全部公开。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>成本约 300 美元（中国大陆约 2000 元），核心件只有 15 个 STS3215 舵机、一块舵机控制板和三个 4 英寸全向轮；思路是复用现有生态，一条 SO-100 臂加一套 LeKiwi 底盘、再补几根线就成型，几乎不用自造零件；打印件在 Tinkercad 上有可交互三维模型，STL 与 3MF 走 GitHub Releases 分发；想做遥操作只需再加 12 个舵机、一块控制板和两根 1000mm 排线；自带浏览器端控制界面，Apache-2.0 许可，商用也放得开。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>15 × Feetech STS3215 舵机（12V 版）、1 × 舵机控制板、3 × 4 英寸全向轮、M2/M3/M4 螺丝套装、5264 排线与 Type-C 转 DC 供电线，结构件为 3D 打印；主控由电脑或树莓派承担。遥操作版本另加 12 个舵机与 1 块控制板。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/timqian/bambot">Bambot</a></td>
    </tr>
  </tbody>
</table>

配套资料：官网 <a href="https://bambot.org">bambot.org</a> · 三维模型在 <a href="https://www.tinkercad.com/things/ibgLfMl1NYQ-bambot-v0">Tinkercad</a>

<a id="project-microban"></a>

<p align="center">
  <img src="datasets-img/microban.jpg"
       alt="Microban"
       height="300">
</p>

<h3 align="center"><strong>14. Microban</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>波尔多大学 LaBRI 的 Rhoban 团队开源的小型人形，身高约 30 厘米，19 个 Dynamixel XL330 舵机驱动，除螺丝与轴承外全部件可 3D 打印，整机成本约 550 到 600 美元。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>19 个自由度全部由 XL330-M288-T 驱动，结构件约 30 个、推荐 PLA 打印；设计时就把自碰撞限位做进结构里，也规划了舵机走线，装好不会互相打架；供电用两节 18650 加 BMS，USB-C 充电，适合当桌面常驻平台；物料清单带购买链接与价格，CAD 同时给 STL 和 STEP，另有 Onshape 在线装配体可以逐件看；软件 GPLv3、硬件 CC BY-NC-SA 4.0，带 Zenodo DOI 可直接引用；面向学生与创客，装配有分步指引，一台普通桌面 3D 打印机就能开工。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>19 × Dynamixel XL330-M288-T 舵机、1 × 树莓派 Zero 2W、1 × Pollen RPI Robot Hat 扩展板、2 × 18650 锂电池与电池座、1 × BMS、约 200 颗塑料螺丝、12 片钢与 POM 垫片、约 30 个 PLA 打印件。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Rhoban/microban">Microban</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/Rhoban/microban/blob/main/docs/bom.md">完整物料清单</a> · <a href="https://youtu.be/1pnFrT_jfXQ">行走演示视频</a>

<a id="project-otto-diy"></a>

<p align="center">
  <img src="datasets-img/otto-diy.jpg"
       alt="Otto DIY"
       height="300">
</p>

<h3 align="center"><strong>15. Otto DIY</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>门槛最低的开源人形入门项目，Arduino Nano 加四个 SG90 舵机、结构件全 3D 打印，几十美元就能做出会走路会跳舞的小机器人，官方 Arduino 库覆盖多种主控。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>起步成本约 50 美元，四个 SG90 舵机加一块 Arduino Nano 就是全部执行与计算；官方库 OttoDIYLib 已迭代到 13.0，一套 API 同时支持 Arduino Nano、Uno、Micro、Mega、Mini、Leonardo 与 ESP8266，ESP32 在开发中；行为覆盖行走、跳舞、避障、声音互动，改几个参数就能调步态；社区衍生版本极多，ESP32 升级版、加机械臂版、换舵机云台版都有现成方案；从打印、接线到烧录全程有教程，适合课堂与亲子场景。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>4 × SG90 微型舵机、1 × Arduino Nano（或 Uno、Micro、Mega、ESP8266、ESP32）、3D 打印结构件、超声波传感器（避障可选）、蜂鸣器（声音互动可选）、电池盒与杜邦线。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/OttoDIY/OttoDIYLib">OttoDIYLib</a></td>
    </tr>
  </tbody>
</table>

配套资料：官网 <a href="https://www.ottodiy.com/">ottodiy.com</a>



<a id="hardware-quadruped"></a>

#### 四足机器人


<a id="project-dorianborian-sesame-robot"></a>

<p align="center">
  <img src="datasets-img/dorianborian-sesame-robot.jpg"
       alt="Sesame 四足机器人"
       height="300">
</p>

<h3 align="center"><strong>01. Sesame 四足机器人</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>基于 ESP32 的开源四足机器人，8 只舵机驱动、128×64 OLED 当脸，把行走与表情绑在一起，解决入门四足只会走不会表达的问题，面向想从零学步行机器人的创客。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>每条腿 2 个舵机共 8 自由度，8 只 180° MG90 由 ESP32 直出 PWM，结构件少、装配简单；128×64 OLED 当脸，表情帧与动作同步，可做转头、歪头、眨眼等反馈；固件内置 RESTful JSON API，用 Python 或 JS 发一行 JSON 就能改关节角，另带 Web UI 与串口 CLI；Sesame Studio 可视化摆姿、编排动画并导出舵机角数组，配套 Python Companion App 做语音控制；官方仓库另链接社区贡献的 Rust 网页仿真器与 MJCF / URDF 的 ML 工具链，可先在浏览器里试动作再上真机。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>8 只 180° MG90 金属齿舵机；主控 Wemos Lolin S2 Mini（ESP32-S2）或 ESP32-DevKitC-32E；Sesame Distro Board V3 分电板 1 片（预刷固件，支持 Bambu Lab 电池）；128×64 I2C OLED 1 块；5V 3A 供电，可用 USB-C PD 或 7.4V 800mAh 双 14500 锂电加降压模块；机身与腿部全 PLA 打印，支撑极少。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/dorianborian/sesame-robot">sesame-robot</a></td>
    </tr>
  </tbody>
</table>

<a id="project-ace-trump-tech-mindpaw"></a>

<p align="center">
  <img src="datasets-img/ace-trump-tech-mindpaw.jpg"
       alt="MindPaw 桌面机器狗"
       height="300">
</p>

<h3 align="center"><strong>02. MindPaw 桌面机器狗</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>跑在 ESP8266 上的桌面四足机器狗，把语音、手势、网页遥控与大模型对话压到一块自绘 PCB 上，全套散件复刻、不买成品套件，面向想搞懂底层链路的嵌入式 AI 新手。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>4 自由度四足，4 只 SG90 由 ESP12F 直出 PWM，结构全 3D 打印、PCB 自绘，不含成品模组；SSD1306 128×64 OLED 显示 7 种表情并随动作同步，配 10 种音效做情绪表达；语音走 SU-03T / HLK-V20 离线识别，手势用 OV2640 加轻量 MLP 认挥手、握拳、指点三类动作；固件自带 WebSocket 遥控页，连上热点开 192.168.4.1 即用，AI 对话接豆包，可选经网关做鉴权与模型路由；2.0 版加入流式 3D 重建感知层，摄像头推流到边缘网关算障碍距离并自动避障，浏览器里可看稀疏点云。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>ESP12F（ESP8266）模组 1 块；4 只 SG90 舵机；SSD1306 128×64 I2C OLED 1 块；OV2640 摄像头模组 1 个（手势方案）；HLK-V20 或 SU-03T 语音模块 1 块；8Ω 喇叭 1 只加 S8050 三极管驱动；立创 EDA 专业版自绘 PCB 1 片；3D 打印外壳与腿部；USB 5V 供电或小容量 18650 电池。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/ace-trump-tech/MindPaw">MindPaw</a></td>
    </tr>
  </tbody>
</table>

<a id="project-chvmp-champ"></a>

<p align="center">
  <img src="datasets-img/chvmp-champ.jpg"
       alt="CHAMP"
       height="300">
</p>

<h3 align="center"><strong>03. CHAMP</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>沿用 MIT Cheetah 分层控制思路的四足开发框架，含 ROS 控制包、Gazebo 仿真与建图导航，把 DIY 四足从能走推进到能自主导航，面向算法研究与整机自建者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>分层控制器把步态调制与阻抗控制拆开，按相位解算足端目标再交给阻抗控制跟踪；champ_setup_assistant 能从任意 URDF 生成配置包，含关节语义映射、步态参数与导航参数，新机型不必手写配置；配合 gmapping 与 move_base 打通建图、定位与导航闭环，没有实体机也能在 Gazebo 里演示 SLAM；提供 header-only 的 libchamp，同一套算法既能跑在 SBC 的 ROS 节点里，也能编进 Teensy 等单片机固件直接驱动舵机；仓库附带 Anymal、MIT Mini Cheetah、Spot、LittleDog 等预配置 URDF，可对照改自己的机型。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>本项目为软件框架，无自带硬件。运行平台为 x86 桌面 Linux，官方实测 Ubuntu 16.04 + ROS Kinetic、Ubuntu 18.04 + ROS Melodic 的 catkin 空间，纯仿真不需外设；落地真机的典型组合是 12 个大扭矩舵机或关节电机、跑轻量版固件的 Teensy 4.0、IMU、2S/3S 锂电与自选 3D 打印机身，具体关节数与电机选型以官方仓库和机器人配置为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/chvmp/champ">champ</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/chvmp/champ/wiki/Hardware-Integration">硬件集成指南（官方 Wiki）</a>

<a id="project-open-duck-mini"></a>


<table width="100%">
  <tr>
    <td align="center" width="33%">
      <img src="datasets-img/open-duck-mini-v2.png" width="220" alt="RIG-Hover">
    </td>
    <td align="center" width="33%">
      <img src="datasets-img/openduckminiv2-2.png" width="220" alt="OpenCat">
    </td>
    <td align="center" width="33%">
      <img src="datasets-img/openduckminiv2-3.png" width="220" alt="Open Duck Mini v2">
    </td>
  </tr>
</table>

<h3 align="center"><strong>04. Open Duck Mini v2</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向双足运动与强化学习研究的开源小型机器人，通过仿真训练行走策略，并将策略部署到真实机器人。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>支持站立、前后移动、左右移动和转向；使用 MuJoCo 相关仿真环境训练行走策略，并通过 ONNX 等部署流程将策略应用于真机，适合学习双足控制和 Sim-to-Real。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>3D 打印结构件、串行总线舵机、Raspberry Pi Zero 2 W、IMU、供电系统及线束。完整 BOM 和具体型号以对应版本的官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td><a href="https://github.com/apirrone/Open_Duck_Mini/tree/v2">Open Duck Mini v2</a></td>
    </tr>
  </tbody>
</table>

<a id="project-opencat"></a>

<p align="center">
  <img src="datasets-img/opencat.jpg"
       alt="OpenCat"
       height="300">
</p>

<h3 align="center"><strong>05. OpenCat</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>Petoi 开源的四足机器人框架，最初为 Bittle 机器狗与 Nybble 机器猫设计，把步态协调、舵机控制、IMU 融合这些底层难点封装好，让开发者专注在上层应用。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>老牌项目，累计出货 3 万多台，覆盖 60 多个国家，有 20 多篇学术论文引用，社区与教学资源都很成熟；本仓库对应 NyBoard 平台（ATmega328P），最多可协调 12 个舵机，支持行走、奔跑、跳跃甚至后空翻；当前世代硬件为 Bittle X 与 Nybble Q，代码在 OpenCatESP32 仓库；配套仿真器可以在网页里先试再买；支持传感器扩展包，适合 K12、高校实验室与创客空间做教学。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>NyBoard 主控（ATmega328P 定制 Arduino 板），可驱动最多 12 个高性能舵机；当前世代改用 ESP32 / BiBoard；结构件外壳与支架可 3D 打印。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/PetoiCamp/OpenCat">OpenCat</a> · <a href="https://github.com/PetoiCamp/OpenCatEsp32-Quadruped-Robot">OpenCatESP32</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://www.petoi.com/pages/bittle-x-robot-dog-simulator">Bittle X 仿真器</a>

<a id="project-rig-puppy"></a>

<p align="center">
  <img src="datasets-img/luwudynamics-rig-puppy.jpg"
       alt="RIG-Puppy 小狗形态桌面机器人"
       height="300">
</p>

<h3 align="center"><strong>06. RIG-Puppy</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>陆吾智能的小狗形态桌面机器人，五个总线舵机配合 ESP32-S3 与圆形屏幕完成摇尾、坐下、起身等动作与表情，支持语音对话与云端大模型智能体。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>五舵机机器狗形态，内置坐下、起身、摇尾巴等预设动作，头部可随设备倾斜做 IMU 姿态联动；圆形 LCD 播放 20 余种表情动画；语音链路为离线唤醒词加云端 ASR/TTS，接入小智 AI 相关能力并支持智能体个性配置；支持蓝牙配网、OTA 升级与 MCP 工具扩展，可选摄像头；电商有电子配件包与组装整机两种选择。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>ESP32-S3（N16R8）、GC9A01 240×240 圆形 LCD、串行总线舵机 ×5、QMI8658C 六轴 IMU、I2S 数字麦克风与功放喇叭、触摸模块、可选 OV2640 摄像头、锂电池与电源管理、3D 打印外壳与腿部结构件。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td><a href="https://github.com/LuwuDynamics/rig_omni">LuwuDynamics/rig_omni</a></td>
    </tr>
  </tbody>
</table>

配套资料：[官方 Wiki](https://wiki.xgorobot.com/kb/pet-puppy)

<a id="project-xgoduck"></a>

<p align="center">
  <img src="datasets-img/luwudynamics-xgoduck_hardware.jpg"
       alt="XGO-Duck 双足机器鸭"
       height="300">
</p>

<h3 align="center"><strong>07. XGO-Duck</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>陆吾智能基于 Pollen Robotics Microduck 改编的可 3D 打印双足机器鸭，以 Arduino UNO Q 加 15 个串行舵机搭建，配齐结构件、扩展板、装配指南与强化学习训练流程。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>15 个 Feetech 1910 串行舵机驱动双足，含 4 个颈部/头部关节与一个独立嘴部舵机；Arduino UNO Q 双芯架构，Linux 侧跑策略推理与网页 UI，STM32 侧做舵机与传感器实时通信；自研扩展板集成 IMU 与舵机接口，提供 PCBA 设计文件、Gerber 与 BOM；配套运行时与训练仓库，可在仿真中用强化学习训练行走策略再部署到真机。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>Arduino UNO Q（2GB 或 4GB 内存版）、陆吾机器人扩展板（含 IMU 与舵机总线）、Feetech 1910 舵机 15 个、AMP 3 芯舵机线 15 根、8.4V（2S 18650）电池组、8.4V 充电器、轴承与紧固件、3D 打印结构件。完整 BOM 以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td><a href="https://github.com/LuwuDynamics/xgoduck_hardware">LuwuDynamics/xgoduck_hardware</a> · <a href="https://github.com/LuwuDynamics/xgoduck_runtime_arduino">运行时</a> · <a href="https://github.com/LuwuDynamics/xgoduck_rl">训练</a></td>
    </tr>
  </tbody>
</table>

配套资料：参考 <a href="https://www.arduino.cc/en/software/">Arduino IDE</a>

<a id="project-unitree-quadruped-ros"></a>

<p align="center">
  <img src="datasets-img/unitree-quadruped-ros.jpg"
       alt="宇树科技四足机器人 ROS"
       height="300">
</p>

<h3 align="center"><strong>08. 宇树科技四足机器人 ROS</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树科技官方的 ROS 仿真与控制软件包，为 A1、Go1、Go2、B1、B2 等主力四足机型提供 Gazebo 仿真模型、关节控制器与实机控制接口。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>覆盖机型非常全，从 A1、A2、AlienGo、B1、B2、Go1、Go2 到四足新品基本都有对应 description 包，一个仓库解决多机型；每个机型都是独立的 ROS package，包含模型文件、变体配置与 launch 文件，可单独取用；Gazebo 侧支持力矩、位置、角速度等底层关节控制，适合做控制算法验证；需要高层步态控制时配合 unitree_ros_to_real 使用；官方持续维护，与实机 SDK 版本保持同步。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>适配宇树 A1 / A2 / AlienGo / B1 / B2 / Go1 / Go2 等四足机型，多为 12 自由度构型；仿真基于 Gazebo，实机控制依赖宇树官方 SDK。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/unitree_ros">unitree_ros</a> · <a href="https://github.com/unitreerobotics/unitree_ros_to_real">实机控制包</a></td>
    </tr>
  </tbody>
</table>

<a id="project-cyberdog-ros2"></a>

<p align="center">
  <img src="datasets-img/cyberdog-ros2.jpg"
       alt="小米 CyberDog"
       height="300">
</p>

<h3 align="center"><strong>09. 小米 CyberDog</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>小米铁蛋四足机器人的 ROS 2 主要功能包合集，基于 ROS 2 实现了多模态感知、自主决策、空间定位、导航与目标追踪等完整应用栈。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>大厂开源的四足项目，软件栈完整度高，不是单个算法而是整套机器人应用；基于 ROS 2 Galactic 与 Cyclone DDS，并针对 Jetson 平台做了 Ubuntu 18.04 的适配改造，这部分修改单独用 mini.repos 管理，可以参考它怎么把一个发行版裁到嵌入式设备上；功能覆盖多设备连接、多模态感知与交互、自主决策、SLAM 导航与目标追踪；文档分散在子模块根目录，另有 wiki 汇总；默认用户 mi、密码 123，可通过 USB 连接 Download 口后 ssh 登录调试。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>小米铁蛋 CyberDog 本体，机载 NVIDIA Jetson 计算平台；中间件为 Cyclone DDS，ROS 2 版本 Galactic。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/MiRoboticsLab/cyberdog_ros2">cyberdog_ros2</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/MiRoboticsLab/cyberdog_ros2/wiki">项目 Wiki</a>


<a id="hardware-arms"></a>

#### 机械臂与桌面机器人


<a id="project-seeed-projects-rebot-devarm"></a>

<p align="center">
  <img src="datasets-img/seeed-projects-rebot-devarm.jpg"
       alt="reBot DevArm"
       height="300">
</p>

<h3 align="center"><strong>01. reBot DevArm</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>矽递 Seeed 全栈开源的桌面六轴机械臂，有 B601-DM、B601-RS 两个电机版本，公开图纸、逐颗螺丝 BOM 与 Isaac Sim、LeRobot 接口，面向研究组复现工业级桌面臂。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>B601-DM 用达妙 43 系列电机，6+1 自由度、负载 1.5 kg、臂展 767 mm、重复定位精度优于 ±0.2 mm，整机约 4.5 kg；B601-RS 改用 RobStride 电机，负载 2.5 kg、臂展 754 mm、精度优于 ±0.1 mm，48V 供电；随仓库提供 Python SDK，Motorbridge 同时支持达妙、RobStride、Mota、高擎多种电机，换电机不必改上层代码；结构图纸、逐颗螺丝 BOM、3D 打印件全部开放，并给出 Isaac Sim 仿真与 LeRobot 数据集接口。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>B601-DM 版为达妙 DM4310(V4) ×4 加 DM4340P(V4) ×3、CAN-USB 驱动板 ×1、6707ZZ 与 6803ZZ 及 AXK5578 轴承若干、MGN9-170 mm 直线导轨与滑块 ×2、齿轮组 ×1、CNC 铝合金件约 20 种、3D 打印件 ×1 套、24V 14.6A 电源（LRS-350-24）×1；可选 Orbbec Gemini 2、RealSense D405/D435i 腕部相机与二指夹爪。B601-RS 版把电机换成 RobStride 系列、供电改 48V。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Seeed-Projects/reBot-DevArm">reBot-DevArm</a></td>
    </tr>
  </tbody>
</table>

<a id="project-skyentificgit-smallrobotarm"></a>

<p align="center">
  <img src="datasets-img/skyentificgit-smallrobotarm.jpg"
       alt="SmallRobotArm"
       height="300">
</p>

<h3 align="center"><strong>02. SmallRobotArm</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>六个关节全部由步进电机驱动的开源六轴机械臂，CAD 与源码同仓库，绕开伺服与谐波减速器，适合想从零理解臂体结构与运动学的自制者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>6 个关节全部用 NEMA 17/23 步进电机加同步带减速驱动，绕开伺服与谐波减速器，结构件是 3D 打印关节壳体加铝型材骨架；CAD 与源码同仓库、以 GPL-3.0 发布，可对照模型自定加工件并复算减速比；关节布局、减速比与走线方式能复用到其他自制步进臂；采用开环位置控制，需要做零位与减速比标定、失步后重新回零，适合当作运动学与结构设计的教学样本。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>NEMA 17/23 步进电机 ×6（配行星或同步带减速）、步进驱动器 ×6（DM542 或 TMC 系列等，按电机电流选型）、运动控制主控 ×1（Arduino/STM32，或 PC 加运动控制板）、开关电源 ×1（24V 或 48V，按电机额定选）、3D 打印关节壳体 ×1 套、铝型材骨架若干米，以及轴承、同步带、带轮、联轴器与紧固件若干；关节数量与减速比以 CAD 文件为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/SkyentificGit/SmallRobotArm">SmallRobotArm</a></td>
    </tr>
  </tbody>
</table>

<a id="project-source-robotics-faze4-robotic-arm"></a>

<p align="center">
  <img src="datasets-img/source-robotics-faze4-robotic-arm.jpg"
       alt="Faze4"
       height="300">
</p>

<h3 align="center"><strong>03. Faze4</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>整机几乎全部 3D 打印的六轴机械臂，关节用打印摆线针轮减速箱做出低背隙，线缆全内走、约一千个零件，面向科研教学与想造一台像样机械臂的自制者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>关节采用 3D 打印摆线针轮减速箱，背隙低，任一零件损坏都能单独重打替换；整机约 1000 个零件（含螺丝与轴承）、重约 15 kg，官方给出的整机成本约 1000 至 1500 美元；所有线缆走内线，外观接近工业机械臂，末端可换气动或伺服夹爪；提供装配手册 Assembly instructions 3.1、在线文档（电气、底层配置、ROS、Matlab 全套）与 URDF。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>步进电机 ×6、3D 打印摆线针轮减速箱 ×6（偏心轴、滚子、输出盘全部打印）、步进驱动器 ×6、限位开关 ×6、电磁阀与气动夹爪 ×1（可换伺服夹爪）、24V 开关电源 ×1、HTD 5M 同步带与带轮 ×1 套、滚珠轴承近 100 只、黄铜热熔螺母与 M2/M3/M5/M8/M10 紧固件若干、3D 打印结构件约 1000 件；官方 BOM 为仓库内 BOM_7_11_2023.xlsx。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Source-Robotics/Faze4-Robotic-arm">Faze4-Robotic-arm</a></td>
    </tr>
  </tbody>
</table>

<a id="project-dummy-robot"></a>

<p align="center">
  <img src="datasets-img/dummy-robot.jpg"
       alt="Dummy-Robot 超迷你机械臂机器人"
       height="300">
</p>

<h3 align="center"><strong>04. Dummy-Robot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>稚晖君（peng-zhihui）开源的超迷你桌面机械臂，用步进电机加减速器驱动，支持正逆解、CAN 总线控制与无线示教器，把工业机械臂那套运动学能力压缩到桌面尺寸。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>支持关节角到末端位姿的正解与逆解，逆解在 8 组解中取相对上一姿态转角最小的一组；梯形加减速配合 CAN 同步广播，让六个关节同时启动与停止；提供 SEQ 顺序、INT 实时、TRJ 轨迹三种指令模式，分别适配视觉抓取、实时操控与 3D 打印类轨迹任务；核心固件已从 LiteOS 迁到 FreeRTOS，运动学开源，换 DH 参数即可移植到自研机械臂；配套无线示教器 Peak 与上位机 DummyStudio。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>原版为铝 CNC 结构加 20/42 步进电机与谐波减速模组，共四块核心电路：REF 核心板、REF 底板、步进电机驱动板与 Peak 示教器；驱动器采用一体闭环加 CAN，每轴只要电源两根与 CAN 两根。官方建议成本敏感者等待「青春版」：结构改 3D 打印、用自制摆线针轮减速器替代谐波减速器，目标整机 2000 元以内。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td><a href="https://github.com/peng-zhihui/Dummy-Robot">peng-zhihui/Dummy-Robot</a></td>
    </tr>
  </tbody>
</table>

配套资料：介绍视频在 B 站与 YouTube 搜索「稚晖君 机械臂」

<a id="project-electronbot"></a>

<p align="center">
  <img src="datasets-img/electronbot.jpg"
       alt="ElectronBot 迷你桌面机器人"
       height="300">
</p>

<h3 align="center"><strong>05. ElectronBot 迷你桌面机器人</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>稚晖君开源的迷你桌面机器人，两个自由度的机械臂加一块圆形屏幕，可以做出丰富的表情与动作，是桌面级开源硬件的代表作之一。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>体积小但完整度极高，机械结构、电路、固件、上位机全流程开源；用舵机做驱动，配合圆形 LCD 做表情显示，动作与表情可以联动，观感接近小型机器人宠物；原作者是 B 站知名硬核 UP 主，配套视频讲解完整，社区复现案例非常多；结构件可 3D 打印，PCB 文件可直接打样；适合作为学习机械设计加嵌入式开发的综合项目。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>双自由度舵机驱动结构 + 圆形 LCD 显示屏；主控与驱动板一体设计，PCB 文件开源可直接打样；结构件 3D 打印。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/peng-zhihui/ElectronBot">ElectronBot</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://www.bilibili.com/video/BV1eR4y1w7uj">B 站演示视频</a>

<a id="project-rig-arm"></a>

<p align="center">
  <img src="datasets-img/luwudynamics-rig_omni.jpg"
       alt="RIG-Arm 机械臂桌面机器人"
       height="300">
</p>

<h3 align="center"><strong>06. RIG-Arm</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>陆吾智能的机械臂形态桌面机器人，基于开源 ESP32-S3 固件 RIG-Omni 的 ARM 板型，把机械臂运动、圆屏表情、语音对话与动作交互做进同一个桌面本体。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>RIG-Omni 同一代码库覆盖 Puppy、Hover、ARM、TARS 四种形态，各板型共享语音、联网与传感器驱动并各自实现运动控制；ARM 板型提供机械臂标定与示教模式，可通过语音或遥控调用动作；圆屏播放表情动画，离线唤醒词本地检测，对话走云端 ASR/TTS；支持蓝牙配网、OTA 升级与 MCP 工具扩展。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>ESP32-S3、SCS009 串行总线舵机、QMI8658C 六轴 IMU、GC9A01 240×240 圆形 LCD、I2S 数字麦克风与功放喇叭、触摸模块与按键、锂电池与电源管理、3D 打印结构件。具体配置以官方 BOM 为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td><a href="https://github.com/LuwuDynamics/rig_omni">LuwuDynamics/rig_omni</a></td>
    </tr>
  </tbody>
</table>

配套资料：[官方 Wiki](https://wiki.xgorobot.com/kb/pet-arm) · [MakerWorld 模型](https://makerworld.com.cn/zh/@LuwuDynamics)

<a id="project-rig-hover"></a>

<p align="center">
  <img src="datasets-img/rig-hover-01.gif"
       alt="RIG-Hover 双轮自平衡机器人动态演示"
       height="300">
</p>

<h3 align="center"><strong>07. RIG-Hover</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>基于 ESP32-S3 的开源双轮自平衡桌面机器人，集成运动控制、动态表情、语音交互与视觉感知。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>支持自平衡、LCD 动态表情、语音交互、人脸检测及蓝牙手柄控制。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>ESP32-S3、QMI8658C 六轴 IMU、FOC 无刷电机、圆形 LCD、头部舵机、摄像头、I2S 数字麦克风及 3D 打印外壳。</td>
    </tr>
    <tr>
      <td><strong>GitHub  <br> 链接</strong></td>
      <td><a href="https://github.com/LuwuDynamics/rig_omni">LuwuDynamics/rig_omni</a></td>
    </tr>
  </tbody>
</table>

配套资料：[官方文档](https://wiki.xgorobot.com/kb/pet-hover) · [3D 打印模型](https://makerworld.com/en/models/2909205) · [烧录工具](https://tools.luwudynamics.ai)

<a id="project-vlm-arm"></a>

<p align="center">
  <img src="datasets-img/vlm-arm.jpg"
       alt="vlm_arm"
       height="300">
</p>

<h3 align="center"><strong>08. vlm_arm</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>同济子豪兄开源的多模态机械臂智能体项目，把大语言模型与视觉理解模型接到六轴机械臂上，实现「听得懂人话、看得懂图像、指哪打哪」的人机协作。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>走的是「大模型当大脑、机械臂当手」的轻量路线，不需要自己训练模型，换 API Key 就能切换不同厂商的大模型；支持 Yi-Large、Claude 3 Opus、文心 4.0 Turbo 等多个 Agent 模型，视觉侧支持 GPT-4v/4o、Yi-Vision、CogVLM2-Grounding、Qwen-VL-Max，方便横向对比各家能力；配套 B 站视频教程与飞书文档，从原理到复现都有讲解；适合作为具身智能入门项目，理解「语言→坐标→动作」这条链路是怎么打通的。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>大象机器人 MyCobot 280 Pi 六轴机械臂 + 树莓派 4B（Ubuntu 20.04）；配件包括摄像头法兰与吸泵；需要 Python 3.12 环境。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/TommyZihao/vlm_arm">vlm_arm</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://www.bilibili.com/video/BV1Cn4y1R7V2">原理讲解视频</a> · <a href="https://njapov1vnz.feishu.cn/docx/Qosedmc5NoYK7IxVoMBcD47jn9b">复现教程（飞书）</a>

<a id="project-xiaochujun-dexterous-hand"></a>

<p align="center">
  <img src="datasets-img/xiaochujun-dexterous-hand.jpg"
       alt="小楚君灵巧手"
       height="300">
</p>

<h3 align="center"><strong>09. 小楚君灵巧手</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>以舵机为动力、用线绳模拟肌腱拉动手指的 3D 打印机械手，可完成张开、握拳与抓握动作，并配套手机控制 App，是低成本观察线控结构的入门项目。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>用普通舵机提供动力，再通过拉线带动 3D 打印手指弯曲，不必每个关节都配独立电机；可完成张开、握拳、抓握等基本动作，适合观察「一个舵机通过绳索驱动多个关节」的欠驱动思路；配套手机 App 用于手动控制与动作演示；作者在视频平台以「小楚君CC」发布教程，资料与 App 通过网盘分发。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>3D 打印手掌与手指结构件、驱动舵机若干、线绳与线管、主控板、供电电池与开关、紧固件与轴承。官方未公布完整物料清单，具体型号与数量以作者资料为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td>暂未核实到官方 GitHub 仓库，资料以作者网盘发布：<a href="https://pan.baidu.com/s/1QT5dh-R3a37De9sv_LerFw?pwd=xesd">开源资料（提取码 xesd）</a> · <a href="https://pan.baidu.com/s/1nbod7cnuJ4-DOrkbAUGfgA?pwd=12as">手机 App（提取码 12as）</a></td>
    </tr>
  </tbody>
</table>

配套资料：视频教程在各大平台搜索「小楚君CC」
<a id="project-reachy-mini"></a>

<p align="center">
  <img src="datasets-img/reachy-mini.jpg"
       alt="Reachy Mini"
       height="300">
</p>

<h3 align="center"><strong>10. Reachy Mini</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>Pollen Robotics 与 Hugging Face 合作推出的开源桌面机器人，四个运动轴做出头部与身体动作，配 Python 与 JavaScript 双 SDK，应用通过 Hugging Face Spaces 分发，面向想快速接上大模型的开发者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>分 Wireless 与 Lite 两个版本，前者内置树莓派 CM4、电池与 WiFi，可脱离电脑独立运行，后者走 USB 连电脑、价格更低；运动范围写得很明确，头部俯仰与横滚各 ±40°、头部偏航 ±180°、身体偏航 ±160°，官方还限制头身偏航差最大 65°，避免线缆被拧断；Python SDK 用来写控制循环，JavaScript SDK 走 WebRTC，网页应用可以直接分享给别人用；应用商店建在 Hugging Face Spaces 上，已有 LLM 对话、电台、手势跟随等现成应用可以直接装；没有硬件也能开发，官方提供完整的 MuJoCo 仿真平台；仓库里带 AGENTS.md，可以让 Claude Code、Codex 这类编码助手照着直接写应用。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>头部与身体共四个运动轴，配相机与麦克风、扬声器；Wireless 版主控为树莓派 CM4，带 IMU、电池与 WiFi，Lite 版通过 USB 由外部电脑供电与计算，两版机械结构一致。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/pollen-robotics/reachy_mini">Reachy Mini</a> · <a href="https://huggingface.co/docs/reachy_mini/">SDK 文档</a></td>
    </tr>
  </tbody>
</table>

配套资料：应用市场在 <a href="https://hf.co/reachy-mini/">Hugging Face</a> · 官网 <a href="https://www.pollen-robotics.com/reachy-mini/">pollen-robotics.com</a>


<a id="hardware-mobile"></a>
#### 移动机器人


<a id="project-makerspet-oomwoo"></a>

<p align="center">
  <img src="datasets-img/makerspet-oomwoo.jpg"
       alt="OOMWOO"
       height="300">
</p>

<h3 align="center"><strong>01. OOMWOO</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用市售扫地机易损件加 3D 打印件自建的 ROS2 扫地机器人，树莓派模组配 2D 激光雷达做建图导航，面向想把清洁机做成可维护、可改装的玩家与教学团队。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>采购件与打印件分离，刷子、滤网、驱动轮总成直接沿用扫地机通用易损件，坏哪换哪；本地运行 ROS2 与 Gazebo 仿真（oomwoo-one 描述包），全程无云依赖，断网也能建图导航；基站按自动充电、自动集尘、集尘加洗拖烘干三档递进，可分阶段搭建；驱动轮总成自带电机、编码器、悬架与掉轮检测，并为 LeRobot 集成预留扩展位。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>Raspberry Pi CM4（2GB 及以上）或 CM5 计算模块 ×1、2D 激光雷达 ×1（Camsense 或 3irobotix Delta 等扫地机现成件）、驱动轮总成 ×1 对（扫地机通用件，含电机、编码器、悬架与掉轮检测）、万向轮 ×1、6–10 kPa 风机 ×1（Nidec 等吸尘风机）、主刷总成与边刷各 ×1（边刷电机 JGA25-310 ×1）、14.4V/5200mAh 带 BMS 电池包 ×1、悬崖传感器 ×4，以及自制底板 PCB 与 3D 打印外壳；具体型号以官方 BOM 为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/makerspet/oomwoo">oomwoo</a></td>
    </tr>
  </tbody>
</table>

<a id="project-skythinker616-foc-wheel-legged-robot"></a>

<p align="center">
  <img src="datasets-img/skythinker616-foc-wheel-legged-robot.jpg"
       alt="FOC 轮腿机器人"
       height="300">
</p>

<h3 align="center"><strong>02. FOC 轮腿机器人</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>开源的双轮腿并联机器人资料，含 SolidWorks 结构、STM32 FOC 驱动板、ESP32 平衡控制与 FPV 图传，解决轮腿机器人缺可复现硬件方案，面向教学与创客团队。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>「轮 + 腿」并联构型：轮毂电机负责平面移动，腿部关节电机负责高度调节与越障，可做出加速前倾与跌落缓冲动作；自研无刷驱动板：STM32 跑 FOC 闭环，电流环在 20 kHz 级，多板之间走 CAN 总线，把实时运算从 ESP32 卸下来；ESP32 双核主控读取 MPU6050 做姿态解算与 LQR 类平衡控制，经 Wi-Fi 或蓝牙接收遥控指令；基于 ffmpeg/ffserver 的低耦合 FPV 图传模块即插即用，配安卓遥控 App，支持蓝牙一键配网。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>ESP32 主控模块 1 块；MPU6050 六轴 IMU 1 个（I2C）；STM32 系列 FOC 无刷驱动板 3 块，板间走 CAN；轮毂无刷电机 2 个、腿部关节无刷电机 2 个；3S/4S 锂电池组与充电器；Linux 图传板 1 块（树莓派 Zero 级或全志 H3 板卡）加 USB 摄像头 1 个；结构件按 SolidWorks 图纸 3D 打印或铝件加工，配航插线材。具体型号与驱动板数量以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Skythinker616/foc-wheel-legged-robot">foc-wheel-legged-robot</a></td>
    </tr>
  </tbody>
</table>

<a id="project-liyiteng-alohamini"></a>

<p align="center">
  <img src="datasets-img/liyiteng-alohamini.jpg"
       alt="AlohaMini2"
       height="300">
</p>

<h3 align="center"><strong>03. AlohaMini2</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>带电动升降的双臂移动机器人，整机可 3D 打印、开箱即接 LeRobot，官方 BOM 约 950 美元（不含主臂），可在真机采集并训练 ACT、π0.5，面向个人开发者与小团队。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>AlohaMini2 底盘承载 70 kg、升降台 30 kg、单臂负载 1 kg、臂展 52 cm，每臂 6+1 自由度（6 个转动关节加平行夹爪），状态与动作可拼成统一向量直接喂给 LeRobotDataset；11 只 STS-3215 与 7 只 STS-3095（12 V 高扭矩）分工驱动双臂、升降柱与底盘，两路 Waveshare 总线舵机板把 18 个舵机挂在同一条 TTL 总线上；五路 720p USB 相机（前视、后视、胸前、左右腕）刚性固定、同机采集，无需外置触发板；仓库提供 URDF、AlohaMini1/simulation 仿真资产与 STEP 结构图，主从遥操可用主臂，也可用 π0.5 示例微调后回放。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>Feetech STS-3215 总线舵机 11 只（12 V，从臂与底盘）；Feetech STS-3095 高扭矩舵机 7 只（12 V，升降柱与臂部动力关节）；Waveshare 总线舵机控制板 2 块；Raspberry Pi 5（2 GB）1 台（可换 Jetson Orin Nano 或任意带 USB 3.0 的单板机）；720p USB 相机 5 个（2.4 mm 焦距）；127 mm 74A 全向轮 3 只；12 V 11200 mAh 锂电池 2 块；5 V/12 V 降压模块与总线分线板；Bambu P2S 打印的车体、升降平台与双肩座（约 6 kg PLA/PETG）；M3 螺钉、轴承与同步带。做主从遥操需另配一套同构主臂。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/liyiteng/AlohaMini">AlohaMini</a></td>
    </tr>
  </tbody>
</table>

<a id="project-minirover"></a>

<p align="center">
  <img src="datasets-img/minirover.jpg"
       alt="MiniRover 火星车"
       height="300">
</p>

<h3 align="center"><strong>04. MiniRover 火星车</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>稚晖君开源的迷你火星车项目，ESP32 主控配摄像头与 ToF 传感器，可通过 WiFi 图传和手机 App 遥控，硬件与固件全部开放。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>硬件资料完整度高，原理图与 PCB 用 Altium Designer 打开，release 目录里直接给了 Gerber 文件，发给厂家就能打样；ESP32 固件包含摄像头驱动、JPEG 流式 Web 服务器、电机驱动与 ToF 的 ADC 读取，是一份完整的嵌入式案例；附带 Android 示例代码，演示怎么通过 WiFi 与 ESP32 通信并显示图传；Docs 目录里有相关芯片的数据手册，不用另外找；适合作为移动机器人入门的第一台车。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>ESP32 主控，集成摄像头驱动、JPEG 流式 Web 服务器、电机驱动与 ToF 传感器 ADC 读取；PCB 开源可直接打样。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/peng-zhihui/MiniRover-Hardware">MiniRover-Hardware</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://www.bilibili.com/video/BV1ZA411e7Ff">B 站演示视频</a>

<a id="project-one-robot"></a>

<p align="center">
  <img src="datasets-img/one-robot.jpg"
       alt="ONE-Robot 独轮机器人"
       height="300">
</p>

<h3 align="center"><strong>05. ONE-Robot 独轮机器人</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>稚晖君 2015 年做的独轮自平衡机器人，基于 IMU 与 STM32 实现姿态解算与平衡控制，是自平衡控制里结构最简单、最容易理解的一个形态。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>只有一个轮子，平衡逻辑却比两轮更纯粹，是理解倒立摆与姿态闭环控制的好载体；仓库包含 STM32 固件源码与机械结构 3D 模型；控制板电路因年代久远已丢失，但作者说明电路很简单，可自行参照固件引脚定义复刻；项目时间较早，技术栈偏基础，适合想从零理解自平衡原理的人。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>STM32 主控 + IMU 姿态传感器 + 单个驱动轮；控制板电路未公开（作者说明结构简单可自行复刻），机械结构提供 3D 模型。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/peng-zhihui/ONE-Robot">ONE-Robot</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://www.bilibili.com/video/av89252261/">B 站演示视频</a>
<a id="project-xlerobot"></a>

<p align="center">
  <img src="datasets-img/xlerobot.jpg"
       alt="XLeRobot"
       height="300">
</p>

<h3 align="center"><strong>06. XLeRobot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>基于 LeRobot 生态的双臂移动家用机器人，把两条 SO-101 机械臂、一套移动底盘和一辆宜家小推车拼成整机，官方给出的基础版硬件成本约 660 美元，装配时间在 4 小时以内。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>成本压得极低，基础版约 660 美元（中国大陆约 3999 元），官方原话是比一台 iPhone 便宜；不重复造轮子，直接站在 LeRobot、SO-100/SO-101、LeKiwi、Bambot 四个成熟项目上，件都是社区验证过的；控制方式覆盖面广，键盘、Xbox 手柄、Switch Joy-Con、Quest 3 VR 都能控，全部走蓝牙、不依赖 WiFi，延迟低；提供 MuJoCo 仿真与 URDF，还能在浏览器里用 3DGS 先看效果再动硬件；2025 年 12 月补了两轮差速底盘版本，比全向轮更稳更准且更便宜；文档独立成站，从装配到 VLA 训练都有教程。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>两条 SO-101 六自由度机械臂、Feetech STS3215 系列总线舵机与配套控制板、全向轮或两轮差速移动底盘、头部 RGB 相机（可选双目或 RealSense RGBD）、12V 电池与 Type-C 供电；主控可用自带笔记本，也可加装树莓派，整机搭载在宜家小推车上。具体舵机数量与物料清单以官方文档为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Vector-Wangel/XLeRobot">XLeRobot</a> · <a href="https://xlerobot.readthedocs.io/en/latest/index.html">文档站</a></td>
    </tr>
  </tbody>
</table>

配套资料：装配视频见 <a href="https://www.bilibili.com/video/BV1AGWFzUEJf/">B 站</a> 与 <a href="https://www.youtube.com/watch?v=upB1CEFeOlk">YouTube</a>



---

<a id="perception"></a>
<a id="感知操作"></a>
<a id="algo-slam"></a>

### 👁️ 2. 感知与操作算法

涵盖 SLAM、多传感器融合、视觉感知、抓取算法及相关传感器资源。

<a id="slam"></a>
<a id="algo-grasping"></a>

#### SLAM 与感知


<a id="project-koide3-glim"></a>

<p align="center">
  <img src="datasets-img/koide3-glim.jpg"
       alt="GLIM"
       height="300">
</p>

<h3 align="center"><strong>01. GLIM</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>可扩展的点云三维定位建图框架，把直接多扫描配准误差最小化放进因子图统一求解，一套代码适配旋转式、非重复扫描与固态 LiDAR 及 RGB-D 相机，面向需要高精度大场景建图的机器人开发者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>核心是把直接多扫描配准误差最小化（direct multi-scan registration error minimization）放进因子图，配准与位姿优化同时求解，长时间建图仍能保持全局一致；去掉传感器相关预处理，同一套代码可接旋转式 LiDAR（如 Velodyne HDL32e、Ouster OS1-32）、非重复扫描雷达（如 Livox Avia、MID360）、固态雷达（如 RealSense L515）与 RGB-D 相机（如 Azure Kinect）；CUDA 加速建图，官方在 Ubuntu 22.04/24.04 加 CUDA 12.2/12.6/13.1 与 Jetson Orin（JetPack 6.1）上验证，GPU 受限时可切轻量实时模式；交互式地图校正界面能手动修正建图失败区段并合并多段建图会话，全局回调槽机制可外挂回环检测、LiDAR-视觉-惯性里程计等扩展（官方示例在 glim_ext）；提供 glim_ros2 ROS 2 节点与 Docker 镜像，MIT 许可，配套 gtsam_points 库与在线文档。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Ubuntu 22.04/24.04，依赖 Eigen、nanoflann、GTSAM 与 gtsam_points，GPU 加速需支持 CUDA 12.x 的 NVIDIA 显卡（也支持 Jetson Orin，JetPack 6.1），ROS 2 接入用 glim_ros2；实机建图需自备 3D 激光雷达 1 台（旋转式如 Velodyne/Ouster、非重复扫描如 Livox MID360，或固态雷达）或 RGB-D 相机、IMU 与承载车体/工控机；具体传感器型号与配置以官方文档为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/koide3/glim">glim</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://koide3.github.io/glim/">官方文档</a>

<a id="project-prbonn-kiss-icp"></a>

<p align="center">
  <img src="datasets-img/prbonn-kiss-icp.jpg"
       alt="KISS-ICP"
       height="300">
</p>

<h3 align="center"><strong>02. KISS-ICP</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>波恩大学开源的极简激光雷达里程计，用自适应体素配准做到免调参与跨雷达型号泛化，为不愿逐个传感器调参的 SLAM 开发者提供稳定的里程计前端。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>核心实现只有数百行 C++，几乎没有可调超参，换 16 线、64 线或固态雷达不必重调阈值；自适应体素配准按距离动态降采样，点云规模随场景收敛，单帧配准耗时不会随雷达线数线性增长；原生提供 ROS 1、ROS 2 与 Python 接口，可直接读 KITTI、Newer College、Apollo Southbay 等公开数据集做基线对比；在多个公开数据集上与需精细调参的 LOAM 系列对比，相对误差一致性更好，适合作为 SLAM 前端的默认起点。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Ubuntu 20.04 及以上，ROS 1 侧对应 Noetic、ROS 2 侧对应 Humble，依赖 Eigen 与 PCL；跑公开数据集用普通 x86 主机即可，上真机需自备 16 线及以上激光雷达、IMU 与刚性安装支架。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/PRBonn/kiss-icp">kiss-icp</a></td>
    </tr>
  </tbody>
</table>

<a id="project-rmurai0610-mast3r-slam"></a>

<p align="center">
  <img src="datasets-img/rmurai0610-mast3r-slam.jpg"
       alt="MASt3R-SLAM"
       height="300">
</p>

<h3 align="center"><strong>03. MASt3R-SLAM</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>实时稠密 SLAM 系统，把 MASt3R 的重建先验用于视频流跟踪与稠密重建，单目即可运行、无需标定也不依赖深度相机，面向三维感知与 SLAM 研究者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>以预训练 MASt3R 作为几何先验，单目即可输出稠密点云，免标定、不依赖深度相机；轻量后端把关键帧匹配与局部稠密优化放到 GPU，在 TUM、Replica 等基准上精度优于传统稠密 SLAM；提供在线跟踪与离线后处理两套模式，输出稠密点云、相机轨迹与可导出的网格；支持单目 RGB 与 RGB-D 两种输入，与现有评测协议对齐，便于和 DROID-SLAM 一类方法对比。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Ubuntu 22.04、Python 3.10、PyTorch 2.x 与 CUDA 12.x，需编译 CUDA 扩展并自备 NVIDIA GPU；真实场景采集用 USB 单目 RGB 相机或 RealSense 级 RGB-D 相机，配手持或车载移动平台。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/rmurai0610/MASt3R-SLAM">MASt3R-SLAM</a></td>
    </tr>
  </tbody>
</table>

<a id="project-rpng-open_vins"></a>

<p align="center">
  <img src="datasets-img/rpng-open_vins.jpg"
       alt="OpenVINS"
       height="300">
</p>

<h3 align="center"><strong>04. OpenVINS</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>视觉惯性导航开源平台，提供 MSCKF 与带 SLAM 路标的 OpenVINS 两类估计器、在线标定与仿真工具，解决 VIO 算法缺少统一对照基线的问题，面向状态估计研究者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>提供 MSCKF 与带 SLAM 路标的 OpenVINS 两种估计器模式，可在同一份数据上对照精度与耗时；内置相机内参、相机-IMU 外参与时间偏移的在线标定，并附带可生成带真值数据的仿真器；支持单目、双目与多相机加 IMU 组合，附带 EuRoC 等公开数据集的完整运行配置；由 UDel 机器人感知与导航实验室维护，GPL-3.0 许可，代码按估计器与更新模块拆分，便于替换算法。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Ubuntu 20.04/22.04，配 ROS Noetic 或 Humble 与 C++17 工具链，依赖 Eigen、OpenCV、Ceres、Boost；真机实采需自备带 IMU 的相机模组（如 RealSense D435i 级）或自组双目相机加 IMU 板，并保证相机与 IMU 刚性安装、时间同步。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/rpng/open_vins">open_vins</a></td>
    </tr>
  </tbody>
</table>

<a id="project-fast-livo2"></a>

<p align="center">
  <img src="datasets-img/fast-livo2.jpg"
       alt="FAST-LIVO2"
       height="300">
</p>

<h3 align="center"><strong>05. FAST-LIVO2</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>香港大学 MARS 实验室开发的快速直接法激光惯性视觉里程计，把 LiDAR、IMU 与相机紧耦合在一个统一的 ESIKF 框架里，实时输出高精度位姿与着色点云地图。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>采用直接法而非特征法，图像部分不做特征提取与匹配，在纹理弱、重复纹理场景里更稳；ESIKF（误差状态迭代卡尔曼滤波）统一处理三种传感器的观测，耦合程度比松耦合方案高；速度与精度兼顾，论文被 T-RO 2024 接收，学术认可度高；官方开源代码与数据集齐全，FAST-LIVO 系列已在多个后续工作中被作为基线对比。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要 LiDAR + IMU + 相机的硬件组合；代码基于 ROS，依赖 PCL、Eigen、Sophus 等常见库。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/hku-mars/FAST-LIVO2">FAST-LIVO2</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://arxiv.org/abs/2408.14035">项目主页</a>

<a id="project-fast-lio"></a>

<p align="center">
  <img src="datasets-img/fast-lio.jpg"
       alt="FAST_LIO"
       height="300">
</p>

<h3 align="center"><strong>06. FAST_LIO</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>香港大学 MARS 实验室的激光惯性里程计，用紧耦合的迭代卡尔曼滤波处理 LiDAR 与 IMU 数据，靠自研 ikd-Tree 数据结构做到实时运行。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>核心是 ikd-Tree——一个支持增量更新的动态 KD 树，相比静态 KD 树在点云频繁增删的场景下效率高很多，这个数据结构也被单独开源供其他项目复用；紧耦合的 ESIKF 框架在处理高速运动与稀疏特征时表现稳定；计算量小，在普通机载计算单元上就能实时跑；生态成熟，衍生出 FAST-LIO-LOCALIZATION 重定位版本、LI_Init 外参初始化包、FAST-LIVO 系列等一整套工具链。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要 LiDAR + IMU；代码基于 ROS，能在低算力平台实时运行。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/hku-mars/FAST_LIO">FAST_LIO</a> · <a href="https://github.com/hku-mars/ikd-Tree">ikd-Tree</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/hku-mars/LiDAR_IMU_Init">外参初始化 LI_Init</a>

<a id="project-lio-sam"></a>

<p align="center">
  <img src="datasets-img/lio-sam.jpg"
       alt="LIO-SAM"
       height="300">
</p>

<h3 align="center"><strong>07. LIO-SAM</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>基于因子图优化的激光惯性里程计，把 LiDAR 与 IMU 的观测作为因子加入图优化，配合 IMU 预积分与回环检测，输出平滑的位姿轨迹与点云地图。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>走的是优化路线而不是滤波路线，因子图框架让回环约束、GPS 因子、外参都可以统一加进图里，扩展性好；IMU 预积分配合激光里程计做高频与低频两级估计，兼顾实时性与精度；社区活跃度高，衍生出大量适配不同雷达的 fork，常见雷达基本都能找到现成配置；官方建议先跑通提供的数据包再上实车，文档里有对应的调试指引；是激光 SLAM 方向最常见的对照基线之一。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要 3D LiDAR + 9 轴 IMU；代码基于 ROS，也可选接入 GPS 做全局约束。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/TixiaoShan/LIO-SAM">LIO-SAM</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/TixiaoShan/LIO-SAM">作者说明文档</a>

<a id="project-r3live"></a>

<p align="center">
  <img src="datasets-img/r3live.jpg"
       alt="R3LIVE"
       height="300">
</p>

<h3 align="center"><strong>08. R3LIVE</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>香港大学 MARS 实验室的激光惯性视觉紧耦合状态估计与建图框架，同时维护几何地图与纹理地图，输出的点云自带 RGB 颜色。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>同时构建两份地图——由 LiDAR 主导的几何结构和由相机主导的纹理颜色，最终合成有色点云，看着比纯几何地图直观得多；LIO 与 VIO 子系统各自独立又相互约束，单传感器短暂失效时鲁棒性更好；论文被 ICRA 2022 接收；采用 GPLv2 许可，个人与学术用途免费；适合做需要彩色地图的重建类任务。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要 LiDAR + IMU + 相机；代码基于 ROS。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/hku-mars/r3live">R3LIVE</a></td>
    </tr>
  </tbody>
</table>

<a id="project-vins-fusion"></a>

<p align="center">
  <img src="datasets-img/vins-fusion.jpg"
       alt="VINS-Fusion"
       height="300">
</p>

<h3 align="center"><strong>09. VINS-Fusion</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>香港科技大学开源的基于优化的多传感器状态估计器，支持单目、双目、双目加 IMU 等多种组合，为无人机、车辆、机器人提供高精度自定位。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>VINS-Mono 的扩展版，传感器组合从单目加 IMU 扩展到双目、双目加 IMU，甚至可接入 GPS 做全局融合；整个估计器基于滑动窗口优化，把视觉重投影误差与 IMU 预积分误差一起优化，精度与鲁棒性在同类中属于第一梯队；KITTI 等公开数据集上有现成对比结果；代码结构清晰，是很多视觉惯导工作的基线，学术界引用量非常高。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>支持单目 / 双目相机 + IMU 组合，可选接入 GPS；代码基于 ROS。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/HKUST-Aerial-Robotics/VINS-Fusion">VINS-Fusion</a></td>
    </tr>
  </tbody>
</table>

<a id="project-vins-mono"></a>

<p align="center">
  <img src="datasets-img/vins-mono.jpg"
       alt="VINS-Mono"
       height="300">
</p>

<h3 align="center"><strong>10. VINS-Mono</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>香港科技大学的单目视觉惯性状态估计器，用紧耦合的滑动窗口优化把相机与 IMU 融合，是视觉惯导 SLAM 方向上引用量最高的开源工作之一。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>后续加入了地图合并、位姿图复用、在线时间标定与卷帘快门相机支持，功能在同代方案里相当完整；紧耦合优化的架构成为此后大量 VINS 系列工作的基础；提供完整数据集与详细文档，复现门槛低；基于此扩展出的 VINS-Fusion 支持更多传感器组合，可根据需要选择；在无人机与移动机器人自定位场景里应用广泛。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>单目相机 + IMU；代码基于 ROS，依赖 Ceres、OpenCV 等库。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/HKUST-Aerial-Robotics/VINS-Mono">VINS-Mono</a></td>
    </tr>
  </tbody>
</table>

<a id="project-unitree-lidar-slam"></a>

<p align="center">
  <img src="datasets-img/unitree-lidar-slam.jpg"
       alt="宇树科技 4D LiDAR SLAM"
       height="300">
</p>

<h3 align="center"><strong>11. 宇树科技 4D LiDAR SLAM</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树把 Point-LIO 激光惯性里程计算法适配到自家 L1、L2 两款 4D 激光雷达上的开源实现，开箱即可跑通。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>Point-LIO 本身是点级更新的紧耦合激光惯性里程计，对剧烈运动与稀疏几何场景的适应性较好；宇树做了官方适配，省去了自己标定外参、调参数的时间，拿到 L1 或 L2 雷达就能直接运行；两款雷达都是 4D 规格，同时输出距离与反射率等信息；适合已经使用宇树雷达、想快速搭起定位链路的用户。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>宇树 LiDAR L1 或 L2 4D 激光雷达 + IMU；代码基于 ROS。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/point_lio_unilidar">point_lio_unilidar</a></td>
    </tr>
  </tbody>
</table>

<a id="project-slambook2"></a>

<p align="center">
  <img src="datasets-img/slambook2.jpg"
       alt="视觉 SLAM 十四讲"
       height="300">
</p>

<h3 align="center"><strong>12. 视觉 SLAM 十四讲</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>高翔（gaoxiang12）编写的《视觉 SLAM 十四讲》配套代码库，从数学基础讲到完整的视觉里程计与后端优化实现，是中文圈视觉 SLAM 最主流的入门教材。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>书与代码一一对应，每一讲都有可运行的示例程序，跟着敲一遍就能把理论落到代码上；覆盖范围完整，从三维空间刚体运动、李群李代数、相机模型，到特征点法、直接法、后端优化、回环检测与建图；使用 Eigen、Sophus、Ceres、g2o 等主流库，学完等于顺带熟悉了这套工具链；第一版与第二版代码都保留，勘误持续在本仓库更新；英文版正在翻译中，另有百度网盘备份方便国内访问。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无特定硬件要求，纯软件学习项目；依赖 Eigen、Sophus、OpenCV、Ceres、g2o、Pangolin 等常见库。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/gaoxiang12/slambook2">slambook2</a> · <a href="https://github.com/gaoxiang12/slambook">第一版代码</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://book.douban.com/subject/27028215/">豆瓣书评页</a>


<a id="grasping"></a>

#### 抓取与操作


<a id="project-google-research-robopianist"></a>

<p align="center">
  <img src="datasets-img/google-research-robopianist.jpg"
       alt="RoboPianist"
       height="300">
</p>

<h3 align="center"><strong>01. RoboPianist</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>CoRL 2023 的双灵巧手钢琴演奏仿真基准，在 MuJoCo 中建模两台 Shadow 手与 88 键钢琴，用强化学习研究高自由度双手协调，面向灵巧操作与机器人音乐研究者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>以一对模拟拟人灵巧手（Shadow Hand，来自 MuJoCo Menagerie）双人弹奏 88 键钢琴，每只手二十余个受控关节，琴键各带独立碰撞体与回弹参数，还原真实触键动力学；随仓库提供 MIDI 数据集下载与预处理脚本、音色库与命令行工具，PIG 数据集因授权原因不随仓库分发；以按键击发精度、音高误差与节奏匹配度作为评测指标，另含 pixel wrapper 可把 RGB 图像并入观测做视觉策略；官方另开放了 RL 策略训练代码入口 robopianist-rl 与 Colab 教程，可作为双手协同控制的仿真基准；该仓库已于 2024 年 11 月归档，代码与 MuJoCo 仿真基准仍可复现，但不再更新。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Linux 或 macOS、Python 3.8 以上与 MuJoCo，需安装 MuJoCo Menagerie 模型资源；若复现真机演奏，需一对 Shadow 灵巧手、配套驱控器、一台 88 键 MIDI 电子钢琴与臂端支架，具体配置以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/google-research/robopianist">robopianist</a></td>
    </tr>
  </tbody>
</table>

<a id="project-zdchan-graspxl"></a>

<p align="center">
  <img src="datasets-img/zdchan-graspxl.jpg"
       alt="GraspXL"
       height="300">
</p>

<h3 align="center"><strong>02. GraspXL</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用强化学习为超 50 万个物体生成目标驱动抓取轨迹的代码与数据，覆盖 MANO、Allegro、Shadow、LEAP 等手模型，解决抓取数据只有静态位姿的问题，面向抓取生成研究。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>二阶段训练（_fixed 固定手抓取加 _floating 提起物体）生成完整抓取轨迹而非静态位姿，可直接用于轨迹回放与策略学习；每只手配 4 套环境，分别用于训练、测试、可视化与演示录制，测试集覆盖 PartNet、ShapeNet、Objaverse 三个物体来源；MANO 手训练引入 manotorch 解剖学损失约束手指关节活动范围，避免不自然的手指姿态；提供 obj 转 URDF 的预处理脚本，可把新物体接入整条流水线，数据集已上传 Hugging Face Hub，可免生成直接下载。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 基于 RaiSim 物理引擎，运行平台为 Linux，实测 Python 3.8.10，需 PyTorch 2.3 系列加 CUDA 11.8 编译版，使用前须申请 RaiSim 学术授权并激活，MANO 手训练另需 manotorch 与 MANO 模型资产；若要把生成动作落到真机，需自备目标机械手（如 Allegro 或 LEAP 级）、驱动板与 CAN 转 USB 适配器。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/zdchan/GraspXL">GraspXL</a></td>
    </tr>
  </tbody>
</table>

<a id="project-anygrasp"></a>

<h3 align="center"><strong>03. AnyGrasp</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>上海交通大学与上海人工智能实验室开源的通用抓取检测与跟踪 SDK，能在任意物体、任意姿态下输出可执行的 6-DoF 抓取位姿，并支持抓取过程中的实时跟踪。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>不限定物体类别，对未见过的物体也能给出抓取建议，泛化能力比早期的专用抓取检测器强；同时支持抓取检测与抓取跟踪，抓取过程中手部移动时仍能持续修正目标；输出的是完整 6-DoF 位姿，可直接下发给机械臂执行；配套 GraspNet 数据集与 graspnetAPI 工具链，检测、评估、可视化都有现成工具；论文与项目页资料齐全，是抓取方向常用的对照方案。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要 RGB-D 相机提供深度与彩色图；SDK 提供 Python 接口，依赖 PyTorch 与 CUDA 环境。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/graspnet/anygrasp_sdk">anygrasp_sdk</a> · <a href="https://github.com/graspnet/graspnetAPI">graspnetAPI</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://graspnet.net/anygrasp.html">项目主页</a> · <a href="https://arxiv.org/abs/2212.08333">arXiv 论文</a>

<a id="project-mynt-eye-s"></a>

<p align="center">
  <img src="datasets-img/mynt-eye-s.jpg"
       alt="小觅双目相机系列"
       height="300">
</p>

<h3 align="center"><strong>04. 小觅双目相机系列</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>小觅智能（MYNT EYE）标准版双目相机的跨平台 SDK，提供图像采集、双目同步、深度计算与标定参数的统一接口。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>跨平台支持做得比较完整，Windows 10、Ubuntu 16.04 / 14.04、Jetson TX2 都有测试过的版本；SDK 封装了双目同步采集与深度图计算，不用自己处理左右目时间戳对齐；相机出厂带标定参数，SDK 直接读取，省去标定环节；双目方案在室内近距离场景下比结构光更稳，适合做视觉 SLAM 与抓取的前端感知；是国产双目相机里资料相对齐全的一款。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>MYNT EYE 标准版双目相机；支持 Windows / Ubuntu / Jetson 平台。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/slightech/MYNT-EYE-S-SDK">MYNT-EYE-S-SDK</a></td>
    </tr>
  </tbody>
</table>


---

<a id="models"></a>
<a id="模型平台"></a>

### 🧠 3. 具身模型与平台工具链

涵盖 VLA 操作模型、对话智能体、具身智能平台与零代码创作工具。

<a id="model-vla"></a>

#### 具身模型


<a id="project-starvla-starvla"></a>

<p align="center">
  <img src="datasets-img/starvla-starvla.jpg"
       alt="StarVLA"
       height="300">
</p>

<h3 align="center"><strong>01. StarVLA</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>把模型、数据、训练器与评测拆成可插拔模块的 VLA 代码库，让研究者用同一套接口组装并横向对比各类视觉-语言-动作方案，降低架构消融与复现成本。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>高内聚低耦合的分层设计，主干、动作头、数据管线与训练器各自可替换，单独调试某一层不影响其他模块；已集成 LIBERO、SimplerEnv、RoboTwin、VLA-Arena、RoboCasa365、RoboDojo 等多套基准，并自带 StarVLA-OFT、StarVLA-PI、StarVLA-GR00T 系列训练配方；支持 Qwen3-VL 等主干与 Ascend NPU 训练，换用 Florence-2 这类小 VLM 后单卡即可训完 libero_all 全量 30K 步；文档包含环境排错与评估隔离流程，LIBERO 评测单独建 conda 环境即可避开 flash-attn 版本冲突。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Ubuntu 20.04+，使用 conda + Python 3.10 + PyTorch，flash-attn 需与 CUDA、nvcc 版本匹配；支持 NVIDIA GPU 与 Ascend NPU 两类训练后端，仿真评估在 LIBERO、RoboTwin 等基准内完成，无需真实机械臂；若要真机验证，需自备六轴机械臂与 RGB 相机。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/starVLA/starVLA">starVLA</a></td>
    </tr>
  </tbody>
</table>

<a id="project-physical-superintelligence-lab-psi0"></a>

<p align="center">
  <img src="datasets-img/physical-superintelligence-lab-psi0.jpg"
       alt="Psi0"
       height="300">
</p>

<h3 align="center"><strong>02. Psi0</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向人形机器人的开源视觉-语言-动作基础模型，先在海量人类视频上预训练，再用少量真机轨迹做后训练，让研究者以较低数据成本获得长时序灵巧移动操作能力。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>双系统架构：System-2 用 Qwen3-VL-2B-Instruct 抽取视觉-语言特征，System-1 是受 Stable Diffusion 3 启发的多模态扩散 Transformer 动作专家，约 5 亿参数；System-0 由强化学习跟踪控制器执行下层动作指令，保证全身动作在物理上的稳定性；官方称约 80 条真机轨迹即可微调出新的长时序灵巧移动操作技能；数据采集支持 PICO VR 经 XRoboToolkit 记录位姿，也可在仿真中批量生成轨迹。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>真机为 Unitree G1 人形整机一台，含本体相机与机载计算；数据采集侧需 PICO 4 系列 VR 头显与 XRoboToolkit 采集链路；策略推理与仿真采数需一台带 NVIDIA GPU 的工作站；另需机器人侧相机支架与千兆网线。仓库不含机器人图纸，仅做仿真与离线微调时不需要机器人硬件。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/physical-superintelligence-lab/Psi0">Psi0</a></td>
    </tr>
  </tbody>
</table>

<a id="project-robbyant-lingbot-vla"></a>

<p align="center">
  <img src="datasets-img/robbyant-lingbot-vla.jpg"
       alt="lingbot-vla"
       height="300">
</p>

<h3 align="center"><strong>03. lingbot-vla</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向真机落地的开源视觉-语言-动作基础模型，把预训练权重、LoRA 微调脚本与部署链路一起给出，解决论文模型难以闭环落地的问题，面向具身工程团队。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>接口按真机部署设计，推理链路覆盖相机取流、动作平滑与超时保护；提供预训练权重与 LoRA 微调脚本，自有数据按统一数据格式整理后即可开训；支持多机械臂平台的数据格式适配，单臂与双臂共用同一套观测与动作规范；采用 Apache-2.0 许可，权重与代码都能直接进商业项目。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 训练与推理需一台带 NVIDIA 显卡的主机；真机侧建议 6 自由度协作机械臂（带 CAN 或 EtherCAT 控制口）、二指平行夹爪、1 个腕部 RGB 相机与 1 个固定视角 RGB-D 相机，数据采集可用主从同构臂或 VR 遥操作设备。具体机型与配置以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Robbyant/lingbot-vla">lingbot-vla</a></td>
    </tr>
  </tbody>
</table>

<a id="project-gr-1"></a>

<p align="center">
  <img src="datasets-img/gr-1.jpg"
       alt="GR-1（ByteDance Model）"
       height="300">
</p>

<h3 align="center"><strong>04. GR-1（ByteDance Model）</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>字节跳动开源的多模态视频预训练机器人操作模型，先在大规模视频数据上学习世界动态，再迁移到机器人操作任务上，论文被 ICLR 2024 接收。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>核心思路是把视频生成式预训练用到机器人操作上——视频里天然包含物体怎么动、手怎么伸这些物理常识，比纯文本预训练更贴近操作任务；采用 GPT 风格的统一架构同时处理视觉与动作，预测未来帧的同时输出动作序列；在 CALVIN 等长程操作基准上表现优于同期方法；代码与论文齐全，适合作为视频预训练路线的参考实现。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要机器人操作数据集做微调；模型推理需要 GPU，代码基于 PyTorch。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/bytedance/GR-1">GR-1</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://gr1-manipulation.github.io/">项目主页</a> · <a href="https://arxiv.org/abs/2312.13139">arXiv 论文</a>


<a id="model-platform"></a>

#### 平台与工具链


<a id="project-dimensionalos-dimos"></a>

<p align="center">
  <img src="datasets-img/dimensionalos-dimos.jpg"
       alt="dimOS"
       height="300">
</p>

<h3 align="center"><strong>01. dimOS</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>绕过 ROS 的物理空间智能体操作系统，用纯 Python 模块串起感知、空间记忆与控制回路，让人用自然语言指挥四足或人形完成空间任务，面向机器人应用开发者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>不依赖 ROS，智能体以原生 Python 模块订阅感知流、维护空间记忆并驱动控制回路，一直下探到电机驱动层；原生集成视觉检测、3D 投影、VLM 与语音处理，支持 MCP 工具调用与本地 Ollama 推理；提供 dimTELE 远程遥操作、replay 回放与 simulation 仿真三种运行模式，没接实机也能在仿真里跑通完整链路；用 Nix flakes 固定依赖与硬件驱动版本，同一套配置在开发机与机器人之间可复现。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Ubuntu 22.04/24.04、macOS 或 NixOS，需 Python 3.12，仿真与回放模式下不接任何设备即可；实机部署需自备机身，参考配置为 Unitree Go2 四足或 G1 人形，机载计算用 Jetson Orin 系列，外接 1 台 RealSense 级双目深度相机与 1 台激光雷达。具体机型与版本以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/dimensionalOS/dimos">dimos</a></td>
    </tr>
  </tbody>
</table>

<a id="project-robotmcp-ros-mcp-server"></a>

<p align="center">
  <img src="datasets-img/robotmcp-ros-mcp-server.jpg"
       alt="ROS MCP Server"
       height="300">
</p>

<h3 align="center"><strong>02. ROS MCP Server</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>把 Claude、GPT 等大模型经 MCP 接入 ROS/ROS 2 机器人的服务端，让自然语言变成话题发布与服务调用，解决模型看得见却动不了机器人的问题，面向智能体开发者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>双向通信，模型既能下发控制指令，也能订阅话题、读取传感器与机器人状态形成闭环观察，而不是一问一答的开环调用；无需改动机器人源码，只需在现有 ROS 环境里多起一个 rosbridge 节点，通过 WebSocket 与机器人本来的话题体系对接；内置 ROS 知识引导，模型可自行发现话题、服务、动作及其类型（含自定义消息），不必人工写死语法映射；兼容 Claude Code、Codex CLI、Gemini CLI、Claude Desktop、ChatGPT 等任意 MCP 客户端，并提供 Dev Container 省去繁琐的环境配置。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Linux、macOS 或 Windows，需 Python 3.10+ 与 pip 23 及以上，另需 rosbridge、一个 MCP 客户端与可访问大模型 API 的网络；接真机时用现有 ROS/ROS 2 机器人即可，机器人侧跑 rosbridge_server、服务端可跑在另一台机器上，纯仿真可用 Isaac Sim 的 Go2 等虚拟环境跑通全流程。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/robotmcp/ros-mcp-server">ros-mcp-server</a></td>
    </tr>
  </tbody>
</table>

<a id="project-viam"></a>

<p align="center">
  <img src="datasets-img/viam.jpg"
       alt="Viam"
       height="300">
</p>

<h3 align="center"><strong>03. Viam</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>开源的机器人软件平台，把硬件驱动、云端管理、数据采集与机器学习部署整合成一套工具链，支持在浏览器里配置机器人并远程下发指令。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>定位是机器人的「操作系统层」，硬件驱动、配置、数据、模型都在同一个平台里管理，不用自己拼一堆零散工具；提供云端界面，可以在浏览器里直接配置机器人、看传感器数据、发控制指令；支持多种主流硬件，接入新硬件只需按规范写驱动模块；开源且可自托管，不强制绑定厂商云服务；适合需要快速搭起机器人软件栈、又不想从零造轮子的团队。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>硬件无关，支持树莓派、Jetson、x86 等常见计算平台，可接入多种传感器与执行器。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/viamrobotics">Viam Robotics</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://www.viam.com/">官网</a>

<a id="project-joyinside"></a>

<p align="center">
  <img src="datasets-img/joyinside.jpg"
       alt="京东 JoyInside"
       height="300">
</p>

<h3 align="center"><strong>04. 京东 JoyInside</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>京东推出的具身智能开放平台，把京东在对话交互与内容生态上的能力开放给机器人厂商，让硬件具备自然语言对话与智能体能力。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>依托京东的对话模型与语音能力，接入后机器人可以直接具备多轮对话与意图理解；面向硬件厂商，提供 SDK 与接入流程，不需要自己训练对话模型；背靠京东的内容与服务生态，可以打通商品、服务等场景；属于平台服务型项目，公开资料以官方站点与接入文档为主，开源代码有限。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要联网，硬件侧通过官方 SDK 接入；对主控平台无严格限制。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://joyinside.com/">JoyInside 官网</a></td>
    </tr>
  </tbody>
</table>

<a id="project-x-humanoid-cloud"></a>

<h3 align="center"><strong>05. 北京人形机器人创新中心·慧思开物</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>北京人形机器人创新中心推出的通用具身智能平台，包含具身大脑与具身小脑两部分，目标是做机器人本体的通用软件底座。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>把机器人的「思考」与「运动」拆成大脑和小脑两层，大脑负责任务理解与规划，小脑负责实时运动控制；由国家级创新中心主导，背后有天工等实体机器人项目做验证；平台面向多种机器人本体，不是绑定单一机型；目前以平台官网与开放能力介绍为主，开放程度按官方公布的节奏推进。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>面向多形态机器人本体，具体适配清单以官方公布为准。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://open.x-humanoid-cloud.com/">慧思开物平台</a></td>
    </tr>
  </tbody>
</table>

<a id="project-linkcraft"></a>

<p align="center">
  <img src="datasets-img/linkcraft.jpg"
       alt="智元灵创平台 LinkCraft"
       height="300">
</p>

<h3 align="center"><strong>06. 智元灵创平台 LinkCraft</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>智元机器人推出的内容创作与动作编排平台，面向智元自家机器人提供动作生成、编排与下发能力，降低机器人表演与交互内容的制作门槛。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>把机器人动作拆成可编排的片段，用图形化方式拼接，不需要写代码就能做出完整表演；面向内容创作场景，适合展览、活动、科普等需要快速产出机器人动作的场合；与智元的硬件本体绑定，做出来的内容可以直接下发到实机；属于平台服务型项目，公开资料以官方介绍页为主。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>运行于智元机器人本体，具体机型支持以官方公布为准。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://www.agibot.com.cn/filepage/295.html">LinkCraft 介绍</a></td>
    </tr>
  </tbody>
</table>

<a id="project-netease-lingjue"></a>

<p align="center">
  <img src="datasets-img/netease-lingjue.jpg"
       alt="网易灵动·灵掘"
       height="300">
</p>

<h3 align="center"><strong>07. 网易灵动·灵掘</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>网易伏羲旗下机器人品牌的挖掘机器人产品，把具身智能能力用在工程机械上，实现挖掘作业的远程操控与自动化。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>面向的是工程机械这个相对少见的场景，不是通用的桌面或人形机器人；依托网易伏羲在游戏 AI 与强化学习上的积累，把智能决策用到挖掘作业里；提供远程操控与作业管理能力，属于产品化程度较高的具身智能落地案例；公开资料以产品介绍为主，底层算法与代码未完全开放。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>挖掘机器人整机（工程机械底盘 + 传感器 + 计算单元），具体型号以官方公布为准。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://lingdong.fuxi.163.com/productSummary/wj">灵掘产品页</a></td>
    </tr>
  </tbody>
</table>

<a id="project-tairos"></a>

<p align="center">
  <img src="datasets-img/tairos.jpg"
       alt="腾讯 Tairos（钛螺丝）"
       height="300">
</p>

<h3 align="center"><strong>08. 腾讯 Tairos（钛螺丝）</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>腾讯推出的具身智能开放平台，为机器人厂商提供感知、规划、控制等基础能力，让硬件团队不必自己从零搭建 AI 能力栈。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>由腾讯云主导，把大模型、视觉、语音等能力打包成机器人可用的服务；面向机器人厂商提供接入方案，合作机型覆盖多种形态；强调「开箱可用」，厂商接入后可以快速具备智能交互与任务执行能力；属于平台服务型项目，代码未开源，接入方式以官方文档为准。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需要联网，硬件侧按官方接入方案改造；对主控平台无严格限制。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://tairos.tencent.com/">Tairos 官网</a></td>
    </tr>
  </tbody>
</table>


---

<a id="data"></a>
<a id="数据训练"></a>

### 🛠️ 4. 数据、训练与遥操作

涵盖强化学习、模仿学习、数据采集、遥操作系统与机器人开发教程。

<a id="data-rl"></a>

#### 学习与训练框架


<a id="project-mujocolab-mjlab"></a>

<p align="center">
  <img src="datasets-img/mujocolab-mjlab.jpg"
       alt="mjlab"
       height="300">
</p>

<h3 align="center"><strong>01. mjlab</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用 MuJoCo Warp 复刻 Isaac Lab 接口的轻量仿真训练框架，省掉 Isaac Sim 的大体积安装，面向想跑人形与四足强化学习的中小实验室。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>沿用 Isaac Lab 的 manager-based 写法，环境、奖励、终止条件与课程各由一个 manager 管理，已有代码几乎不用改就能迁过来；后端换成 MuJoCo Warp，可在 GPU 上并行数千个环境，同时保留对原生 MuJoCo 数据结构的直接访问；依赖极简，用 uvx 一行命令即可跑 demo，支持 --gpu-ids 多卡训练与 W&B 边训边拉最新检查点；内置 Unitree G1 等模型的速度跟踪与动作模仿任务，四足与人形都有开箱即训的配置。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 训练平台为 Linux 加一块 NVIDIA 显卡，macOS 仅支持评估回放；Python 环境由 uv 管理，CUDA 版本随 MuJoCo Warp 与 PyTorch 一并安装；真机验证需对应机型，如 Unitree G1 人形整机与机载控制器。具体配置以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/mujocolab/mjlab">mjlab</a></td>
    </tr>
  </tbody>
</table>

<a id="project-xbpeng-mimickit"></a>

<p align="center">
  <img src="datasets-img/xbpeng-mimickit.jpg"
       alt="MimicKit"
       height="300">
</p>

<h3 align="center"><strong>02. MimicKit</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用一套精简代码复现 7 种主流动作模仿算法并共享同一套环境接口，方便研究者在等同条件下横向比较物理角色动画与整机运动策略的质量。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>覆盖 DeepMimic、AMP、AWR、ASE、LCP、ADD、SMP 共 7 种方法，每个算法一个 agent 文件，对照论文读一份就能复现；仿真后端可在 Isaac Gym、Isaac Lab、Newton 间切换，env / agent / engine 三层由 yaml 配置分离，换引擎不改算法代码；动作数据以 pkl 存 root 三维位置、root 三维指数映射旋转与各关节角，训练脚本支持多 GPU 分布式、W&B 与 TensorBoard 记录；依赖极简，支持 CPU 单机调试与 headless 录像，并提供 GMR 与 AMASS（SMPL）动作重定向的转换脚本。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 训练平台为 Linux，Python 3.8–3.10，建议为每个仿真器单建 conda 环境，需 PyTorch 与一块 NVIDIA 显卡，Isaac Gym 需申请下载权限；要落地真机另需一台四足或人形整机与配套控制器，型号以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/xbpeng/MimicKit">MimicKit</a></td>
    </tr>
  </tbody>
</table>

<a id="project-open-x-humanoid-tienkung-lab"></a>

<p align="center">
  <img src="datasets-img/open-x-humanoid-tienkung-lab.jpg"
       alt="TienKung-Lab"
       height="300">
</p>

<h3 align="center"><strong>03. TienKung-Lab</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>北京人形机器人创新中心为天工全尺寸人形开源的 IsaacLab 强化学习流程，用 AMP 运动先验加 MuJoCo 复核解决人形策略难迁移的问题，面向人形运动控制研究者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>面向身高 1.6 米级、腿长占比高的天工全尺寸人形，专注行走与奔跑策略训练；并行两条训练线，AMP 对抗式运动先验学拟人步态，带高程与惯性感知的感知行走练盲区跨越；提供 IsaacLab 到 MuJoCo 的 sim2sim 复核路径，先在大质量比条件下筛掉过拟合策略再上实机；版本锁定 Isaac Sim 4.5、IsaacLab 2.1 与 RSL-RL 2.3.1，并配官方仿真到实机教学课程。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Ubuntu 22.04 上的 Isaac Sim 4.5 与 IsaacLab 2.1 仿真环境；实机验证需自备天工全尺寸人形本体与机载计算单元，转实机的关节映射与通信配置以官方仓库为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/Open-X-Humanoid/TienKung-Lab">TienKung-Lab</a></td>
    </tr>
  </tbody>
</table>

<a id="project-booster-gym"></a>

<p align="center">
  <img src="datasets-img/booster-gym.jpg"
       alt="Booster Gym"
       height="300">
</p>

<h3 align="center"><strong>04. Booster Gym</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>Booster Robotics 面向人形机器人运动控制的强化学习框架，把训练、部署、资产三个环节拆成独立仓库，形成从仿真到实机的完整流水线。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>拆分成 Booster Train（训练）、Booster Deploy（部署）、Booster Assets（模型与动作数据）三个仓库，可以按需取用；训练侧基于 Isaac Lab，支持 K1 等机型的多类强化学习任务；部署侧提供了易用的框架，训练出的策略可以无缝跑到实机；官方有实机部署演示视频，说明整条链路是跑通过的；适合需要快速验证人形运动控制策略的团队。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>面向 Booster 人形机器人（如 K1）；训练侧需要 NVIDIA GPU，基于 Isaac Lab 仿真环境。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/BoosterRobotics/booster_gym">Booster Gym</a> · <a href="https://github.com/BoosterRobotics/booster_train">Booster Train</a> · <a href="https://github.com/BoosterRobotics/booster_deploy">Booster Deploy</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://github.com/BoosterRobotics/booster_assets">Booster Assets</a>

<a id="project-humanoid-gym"></a>

<p align="center">
  <img src="datasets-img/humanoid-gym.jpg"
       alt="Humanoid-Gym"
       height="300">
</p>

<h3 align="center"><strong>05. Humanoid-Gym</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向人形机器人的强化学习训练框架，主打零样本仿真到现实（Zero-Shot Sim2Real）迁移，在仿真里训练好的策略可以直接部署到实机。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>核心卖点是免调参的 Sim2Real——通过域随机化与对称性奖励等设计，训练出的策略不需要在实机上微调就能用；框架基于 Isaac Gym，训练速度快，单卡就能在几小时内训出一个可行走的策略；提供完整的训练、播放、导出流程，以及配套的评估脚本；论文有明确的实验对比，在多个地形上的迁移效果都有展示；是研究人形机器人运动控制时的重要基线。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>训练需要 NVIDIA GPU，基于 Isaac Gym；部署目标为人形机器人本体，官方以 XBot 系列验证。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/roboterax/humanoid-gym">Humanoid-Gym</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://sites.google.com/view/humanoid-gym/">项目主页</a> · <a href="https://arxiv.org/abs/2404.05695">arXiv 论文</a>

<a id="project-open-r1-multimodal"></a>

<p align="center">
  <img src="datasets-img/open-r1-multimodal.jpg"
       alt="OpenR1-Multimodal"
       height="300">
</p>

<h3 align="center"><strong>06. OpenR1-Multimodal</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>在 Qwen2-VL 基础上复现 DeepSeek-R1 强化学习范式的多模态项目，用 GRPO 让视觉语言模型学会先推理再回答。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>把 R1 的强化学习思路从纯文本扩展到多模态，说明这套范式在视觉任务上一样成立；完整复现了训练流程，模型、数据集、代码都在 HuggingFace 与 GitHub 上公开；训练数据规模不大（8k 级别）但效果明显，说明 GRPO 的数据效率较高；官方对实验结论保持克制，明确表示「见解不一定正确，但会诚实分享」；适合作为理解强化学习如何作用于多模态模型的实践材料。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>训练需要多卡 GPU；模型基于 Qwen2-VL-2B，推理可在消费级显卡上运行。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/EvolvingLMMs-Lab/open-r1-multimodal">open-r1-multimodal</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://huggingface.co/lmms-lab/Qwen2-VL-2B-GRPO-8k">HuggingFace 模型</a>

<a id="project-unitree-il-lerobot"></a>

<p align="center">
  <img src="datasets-img/unitree-il-lerobot.jpg"
       alt="unitree_IL_lerobot"
       height="300">
</p>

<h3 align="center"><strong>07. unitree_IL_lerobot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树基于 LeRobot 生态构建的模仿学习工具链，把宇树机器人的数据采集、数据集转换、策略训练与部署串成一条流水线。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>跟上 LeRobot 的版本节奏，已支持 lerobot dataset v3.0 格式；策略侧支持 pi0、pi05、GR00T 等多个主流 VLA 模型，不必自己实现；配套 any4lerobot 工具可以做不同版本数据集之间的格式转换；与宇树的 AVP 遥操作、Isaac Lab 仿真等仓库打通，形成采数据—训练—部署的闭环；数据集托管在 HuggingFace，可以直接下载复现。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>面向宇树机器人本体；训练需要 GPU，数据采集需配合 AVP 遥操作或 XR 遥操作设备。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/unitree_IL_lerobot">unitree_IL_lerobot</a> · <a href="https://github.com/unitreerobotics/avp_teleoperate">AVP 遥操作</a> · <a href="https://github.com/unitreerobotics/unitree_sim_isaaclab">仿真环境</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://huggingface.co/unitreerobotics">宇树数据集（HuggingFace）</a>

<a id="project-unitree-rl-gym"></a>

<p align="center">
  <img src="datasets-img/unitree-rl-gym.jpg"
       alt="unitree_rl_gym"
       height="300">
</p>

<h3 align="center"><strong>08. unitree_rl_gym</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树的强化学习运动控制框架，基于 Isaac Gym 提供多机型并行训练环境，配合 MuJoCo 做仿真到仿真的验证，最终部署到实机。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>把强化学习控制流程拆成 Train → Play → Sim2Sim → Sim2Real 四步，每一步都有对应命令，路径清晰；基于 Isaac Gym，支持大规模并行环境，训练效率高；提供 MuJoCo 的 Sim2Sim 环节，在部署实机前多一层验证，减少炸机风险；支持宇树多款机型（四足与人形），一套流程可以复用；是入门宇树强化学习控制最直接的起点。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>训练需要 NVIDIA GPU，基于 Isaac Gym；Sim2Sim 依赖 MuJoCo；部署目标为宇树机器人本体。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/unitree_rl_gym">unitree_rl_gym</a></td>
    </tr>
  </tbody>
</table>

<a id="project-unitree-rl-lab"></a>

<h3 align="center"><strong>09. unitree_rl_lab</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树基于 NVIDIA Isaac Lab 构建的新一代强化学习环境集合，为宇树机器人提供标准化的训练任务与并行环境。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>从 Isaac Gym 迁移到 Isaac Lab，跟进 NVIDIA 官方推荐的技术路线；Isaac Lab 本身在资产管理、传感器仿真、域随机化方面的抽象更完善，写新任务比 Isaac Gym 时代省事；提供一组开箱可用的宇树机器人任务，可直接训练也可在此基础上改；采用 Apache 2.0 许可，商用友好；适合已经跟上 Isaac Lab 生态、需要宇树机型资产与任务的用户。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>Isaac Sim 5.1 + Isaac Lab 2.3；训练需要 NVIDIA RTX 系列 GPU。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/unitree_rl_lab">unitree_rl_lab</a></td>
    </tr>
  </tbody>
</table>


<a id="data-teleop"></a>

#### 数据采集与遥操作


<a id="project-yanjieze-gmr"></a>

<p align="center">
  <img src="datasets-img/yanjieze-gmr.jpg"
       alt="GMR"
       height="300">
</p>

<h3 align="center"><strong>01. GMR</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>把人体动作实时重定向到人形机器人的通用工具，覆盖 17 种以上机型与 SMPL-X、BVH、FBX 等主流动作格式，是 TWIST 的核心组件，面向人形动作跟踪研究者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>纯 CPU 实时重定向，输入覆盖 SMPL-X（AMASS、OMOMO）、BVH（LAFAN1、Xsens、Nokov）与 FBX（OptiTrack），也支持 PICO VR 动作流在线使用；内置关节速度限制约束（默认每关节 3π rad/s）与几何一致性求解，输出直接满足 RL 跟踪策略的观测要求；提供机器人自由度数量、连杆命名与电机名称的查询接口，新增机型只需提交配置文件；支持用 GVHMR 从单目视频提取人体姿态后离线重定向，无需动捕场地。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Linux 加 Python 3.10，重定向在 CPU 上实时完成；动作输入可选 PICO 4 系列 VR 头显，或接入 Xsens、OptiTrack、Nokov 等动捕系统；实机执行需自备 Unitree G1 或 H1 人形机器人，通过动作流与本工具对接。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/YanjieZe/GMR">GMR</a></td>
    </tr>
  </tbody>
</table>

<a id="project-amazon-far-twist2"></a>

<p align="center">
  <img src="datasets-img/amazon-far-twist2.jpg"
       alt="TWIST2"
       height="300">
</p>

<h3 align="center"><strong>02. TWIST2</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>便携式人形全身数据采集系统：一台 PICO 头显加一根网线直连 Unitree G1，就能遥操作并录制全身动作，面向没有动捕棚的研究团队。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>同一仓库跑通仿真与真机，VR 遥操作经 GMR 在线重定向成机器人动作，RL 跟踪控制器以约 50 Hz 执行；便携部署，笔记本单根网线直连 G1 并进入 dev 模式即可，省掉动捕场地与多级交换机级联；用 Redis 做进程间通信、ZMQ 传输动作流，自定义 Tkinter GUI 统一做遥操作与数据采集，采集节奏可控；放出真机跟踪控制器与 TWIST2 数据集，可直接用于训练 iDP3 类模仿学习策略。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>机器人：Unitree G1 人形整机 1 台；遥操作：PICO 4 系列 VR 头显与手柄 1 套，安装 XRoboToolkit-Unity-Client；计算：一台带 NVIDIA GPU 的笔记本或工作站，也可用 G1 机载计算；网络：千兆网线与交换机，必要时单独起 Redis 服务端；数据侧需从 Google Drive 下载 TWIST2 数据集与示例动作。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/amazon-far/TWIST2">TWIST2</a></td>
    </tr>
  </tbody>
</table>

<a id="project-dexsuite-dex-retargeting"></a>

<p align="center">
  <img src="datasets-img/dexsuite-dex-retargeting.jpg"
       alt="dex-retargeting"
       height="300">
</p>

<h3 align="center"><strong>03. dex-retargeting</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>基于 DexPilot 思路的人手到灵巧手关节角重定向库，内置三种优化器覆盖 Shadow、Allegro、Leap 等手型，解决人手与机械手自由度不一致、示教数据难复用的问题。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>内置 Position、Vector、DexPilot 三类优化器，分别对应关节位置跟踪、关键矢量对齐与自适应距离投影三种重定向策略；手模型来自 dex-urdf，覆盖 Shadow、Allegro、Leap 等主流灵巧手，运动学求解基于 pinocchio；pip install dex_retargeting 即可使用，仓库附手部视频与手-物位姿数据集两个示例，可直接跑通；支持 numpy 与 torch 两套后端，重定向结果可接进训练管线做批量增广。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 运行平台为 Linux 或 macOS，Python 3.8 以上经 pip 安装，跑示例需另装 MediaPipe 与 SAPIEN 渲染依赖；接到真实灵巧手上做遥操作时，需自备 Leap Hand、Allegro 等灵巧手本体与手部追踪设备，可用单目或双目相机加 MediaPipe，也可用带手部追踪的 VR 头显。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/dexsuite/dex-retargeting">dex-retargeting</a></td>
    </tr>
  </tbody>
</table>

<a id="project-aloha2"></a>

<p align="center">
  <img src="datasets-img/aloha2.jpg"
       alt="ALOHA 2"
       height="300">
</p>

<h3 align="center"><strong>04. ALOHA 2</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>斯坦福与 Google DeepMind 联合推出的低成本双臂遥操作与示教平台，用主从臂结构让操作者可以直接「带着」机器人做动作，采集高质量示教数据。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>主从臂设计让操作者的动作直接映射到从臂，采集的数据天然带着人类的操作技巧，比遥控手柄自然得多；整机成本控制在两万美元级别，是同类双臂平台里最便宜的之一；ALOHA 2 在 1.0 基础上改进了重力补偿、夹爪与线束，耐用性提升明显；配套 ACT 等模仿学习算法，从示教到策略的链路完整；被学术界广泛采用，是双臂操作研究的事实标准平台之一。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>主臂 + 从臂的双臂结构，共 14 个自由度左右；采用 Dynamixel 舵机；整机成本约两万美元级别。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://aloha-2.github.io/">ALOHA 2 项目页</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://arxiv.org/abs/2406.09246">论文（arXiv）</a>

<a id="project-dexbotic-dexcap"></a>

<p align="center">
  <img src="datasets-img/dexbotic-dexcap.jpg"
       alt="DexCap"
       height="300">
</p>

<h3 align="center"><strong>05. DexCap</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>斯坦福开源的便携式手部动作捕捉与灵巧操作数据采集系统，用穿戴式设备捕捉手指动作，把人类手的精细操作直接映射到灵巧手上。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>穿戴式方案解放了操作者的活动范围，不像固定台架只能在特定区域采数据；重点捕捉的是手指的精细动作，这是灵巧操作数据里最难获取的部分；采集的数据可以直接用于训练灵巧手策略，省去从视频反推手部姿态的步骤；硬件成本比专业动捕设备低得多，适合实验室自建；是灵巧操作数据采集方向上比较有代表性的方案。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>穿戴式手部动捕设备 + 灵巧手执行端；采集与训练需配套计算单元。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://dex-cap.github.io/">DexCap 项目页</a></td>
    </tr>
  </tbody>
</table>

<a id="project-dobb-e"></a>

<p align="center">
  <img src="datasets-img/dobb-e.jpg"
       alt="Dobb-E"
       height="300">
</p>

<h3 align="center"><strong>06. Dobb-E</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用 iPhone 做遥操作与数据采集的机器人学习系统，靠一个简单的「Reacher」夹爪工具把手机夹在机械臂末端，就能采集操作数据并训练策略。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>采集设备就是一台 iPhone，把成本压到了极低，任何有机械臂的实验室都能复制；配套的 Reacher 夹爪工具结构简单，可以 3D 打印；演示了从零开始在一个家庭环境里采集数据、训练、部署的全流程；强调在非实验室的真实场景里工作，泛化能力是核心关注点；是「低成本采集 + 快速部署」这类工作的典型代表。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>机械臂 + iPhone（做位姿与视觉采集）+ 3D 打印 Reacher 夹爪。</td>
    </tr>
    <tr>
      <td><strong>官方<br>链接</strong></td>
      <td><a href="https://dobb-e.com/">Dobb-E 项目页</a></td>
    </tr>
  </tbody>
</table>

<a id="project-xr-teleoperate"></a>

<p align="center">
  <img src="datasets-img/xr-teleoperate.jpg"
       alt="宇树科技 XR 遥操作"
       height="300">
</p>

<h3 align="center"><strong>07. 宇树科技 XR 遥操作</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树开源的 XR 遥操作系统，用 Apple Vision Pro 等扩展现实设备操控宇树人形机器人，操作者的头与手动作实时映射到机器人上。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>用 XR 头显做遥操作，操作者能看到机器人视角的画面，同时用手势直接控制手臂与夹爪，沉浸感和直觉性都比手柄强；持续更新，已支持 H2、R1（A5/A7）等新机型，以及 BrainCo 手部控制器的输入；默认采用相对头偏航的手臂参考坐标系，长时间操作不容易疲劳；与 unitree_IL_lerobot 打通，采集的数据可以直接进训练流程；是当前人形机器人遥操作里比较好用的开源方案。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>Apple Vision Pro 或其他 XR 设备 + 宇树人形机器人（H2、R1 等）；可选 BrainCo 手部控制器。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/xr_teleoperate">xr_teleoperate</a></td>
    </tr>
  </tbody>
</table>


<a id="data-tutorial"></a>

#### 教程与知识库


<a id="project-tianxingchen-embodied-ai-guide"></a>

<p align="center">
  <img src="datasets-img/tianxingchen-embodied-ai-guide.jpg"
       alt="Embodied-AI-Guide（具身智能技术指南）"
       height="300">
</p>

<h3 align="center"><strong>01. Embodied-AI-Guide（具身智能技术指南）</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>Lumina 社区维护的中文具身智能知识库，用一条动手实践路线带新人入门，再梳理算法、基础设施、控制与硬件全景，帮转行者建立认知地图。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>面向中文读者，按「从这里开始／动手学习（RoboTwin）／认知资料／算法篇／基础设施篇／控制篇／硬件篇」组织；强调以实践项目带入门，从仿真环境跑通数据采集、训练与评测的完整闭环，而不是只看综述；每篇技术都交代能解决什么问题、想深入该看什么，避免只堆链接的口水文；由社区持续 PR 维护，配套 Lumina 社区交流与技术招聘通道。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件依赖（纯软件）—— 阅读章节任意平台即可；动手学习章节需带 NVIDIA 显卡的 Linux 工作站（Ubuntu 20.04 以上、CUDA 11.8 以上、Python 3.10）跑 RoboTwin 等仿真项目，Windows 用户可走 WSL 2，不需要机器人本体。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/TianxingChen/Embodied-AI-Guide">Embodied-AI-Guide</a></td>
    </tr>
  </tbody>
</table>

<a id="project-learn-arduino"></a>

<p align="center">
  <img src="datasets-img/learn-arduino.jpg"
       alt="Learn Arduino 浏览器三维互动课程"
       height="300">
</p>

<h3 align="center"><strong>02. Learn Arduino</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>浏览器里的 Arduino 三维互动课程，在虚拟开发板上拖线、接元件、改代码，观察 LED、舵机与传感器的模拟反馈，适合动手买板之前先建立硬件直觉。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>三维板级视图，可旋转缩放开发板，引脚与导线按电路连接摆放，接错线当场可见；课程内可直接改代码运行，并带串口监视器；16 节递进课程，从点亮 LED、按钮、电位器到超声波、舵机与步进电机，最后做成避障红绿灯项目；零硬件门槛，但不呈现接触不良、供电不足等真实问题。</td>
    </tr>
    <tr>
      <td><strong>硬件 <br> 方案</strong></td>
      <td>无硬件依赖，纯浏览器内运行的三维电路仿真与课程，无需下载安装。</td>
    </tr>
    <tr>
      <td><strong>GitHub <br> 链接</strong></td>
      <td>暂未核实到官方 GitHub 源码仓库，在线使用：<a href="https://learn-arduino-red.vercel.app/">learn-arduino-red.vercel.app</a></td>
    </tr>
  </tbody>
</table>

配套资料：站点由 <a href="https://x.com/DilumSanjaya">Dilum Sanjaya</a> 设计（独立开发者作品，非 Arduino 官方产品）

<a id="project-robowiki"></a>

<p align="center">
  <img src="datasets-img/robowiki.jpg"
       alt="RoboWiki"
       height="300">
</p>

<h3 align="center"><strong>03. RoboWiki</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>云飞机器人实验室发起的中文机器人维基，采用公共知识编辑的方式，覆盖机器人设计、建模、仿真、编程、视觉、算法与行业应用。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>走的是维基百科式的众包路线，提倡「知识自由」，任何人都可以参与编辑；内容按机器人研发的完整链条组织，从设计建模到算法应用都有覆盖；由 B 站机器人科普 UP 主云飞机器人实验室发起，内容风格偏工程实践；适合作为查找中文机器人资料的入口，遇到陌生概念先来这里扫一遍。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无硬件要求，纯知识库项目。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/yfrobotics/robowiki">RoboWiki</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://space.bilibili.com/493264461">发起方 B 站主页</a>

<a id="project-unitree-guide"></a>

<h3 align="center"><strong>04. 宇树科技机器人控制教程</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>宇树开源的机器人控制教学项目，配套《四足机器人控制算法》一书，从 Gazebo 仿真入手讲清楚四足机器人的建模、状态估计与运动控制。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>是少数以「教学」为主目标的官方开源项目，代码跟着书里的章节走，不是零散示例的堆砌；从 Gazebo 仿真环境快速起步，不需要先有实机；覆盖四足机器人控制的核心环节：腿部运动学、机身状态估计、步态生成与平衡控制；宇树开发者站点上还有更详细的文档补充；推荐在 Ubuntu 18.04 + ROS Melodic 环境运行；适合系统学习四足控制而不是只想跑个 demo 的人。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>无实机也可学习，基于 Gazebo 仿真；推荐 Ubuntu 18.04 + ROS Melodic；有宇树四足实机可直接部署。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/unitreerobotics/unitree_guide">unitree_guide</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://support.unitree.com/home/zh/Algorithm_Practice">宇树开发者文档</a>


<a id="reasoning-rl"></a>
