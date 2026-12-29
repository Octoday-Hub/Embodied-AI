
# 机器人系统与开源硬件

收录开源机器人与硬件项目，重点介绍项目功能、硬件方案、官方代码和复现所需资料，帮助开发者快速找到适合自己的机器人项目。


## 目录

<a id="new-projects"></a>

**🆕 本期新增（点项目名直达项目详情）**

  - 🧍 [Poppy Humanoid](#project-poppy-humanoid) — 25 自由度的经典 3D 打印人形，欧洲创客教育标杆
  - 🧍 [Zeroth-01 Bot](#project-zeroth-bot) — 3D 打印人形平台，硬件、SDK、MuJoCo 与强化学习 Sim2Real 全链路
  - 🧍 [HOPEJr](#project-hopejr) — 全尺寸 DIY 人形，配套灵巧手、LeRobot 集成与外骨骼遥操作
  - 🐕 [Stanford Pupper](#project-stanford-pupper) — 斯坦福经典低成本四足，配完整视频课程与步态库
  - 🐕 [Stanford Doggo](#project-stanford-doggo) — 能跳跃与腾空的高动态四足，公开机加工图纸与自制 PCB
  - 🐕 [D1 四足机器人](#project-d1-quadruped) — 开源研究四足的硬件与生态枢纽，串起数据生成、训练与部署
  - 🦾 [SO-101](#project-so-101) — LeRobot 生态最热的低成本主从机械臂，六个舵机跑通数据闭环
  - 🦾 [OpenArm](#project-openarm) — 7 自由度开放人形机械臂，附 ROS 2、MuJoCo、Isaac Lab 与遥操作教程
  - 🦾 [PAROL6](#project-parol6) — 3D 打印桌面 6 轴臂，工业级软件体验，0.1 mm 重复精度
  - 🚗 [JPL 开源火星车](#project-jpl-open-source-rover) — NASA JPL 六轮火星车复刻，摇臂-转向架悬挂与阿克曼转向
  - 🚗 [OpenBot](#project-openbot) — 用 Android 手机当大脑的超低成本移动机器人
  - 🚗 [微型轮腿机器人 Micro-Wheeled_leg-Robot](#project-micro-wheeled-leg-robot) — 全球最小的桌面双轮腿机器人，欠驱动平衡与跳跃
  - 👁️ [pySLAM](#project-pyslam) — Python/C++ 视觉 SLAM 框架，单目双目 RGB-D 统一管线
  - 👁️ [MonoGS](#project-monogs) — 高斯泼溅 SLAM，CVPR 2024 Highlight，照片级重建
  - 👁️ [Kimera-VIO](#project-kimera-vio) — MIT 实时视觉惯性里程计，CPU 上跑 VIO、回环与语义网格
  - 👁️ [SLAM Toolbox](#project-slam-toolbox) — ROS 2 下的 2D 激光 SLAM，终身建图与大规模定位
  - 👁️ [LIBERO](#project-libero) — 终身操作学习基准，130 个任务与统一评测口径
  - 👁️ [SERL](#project-serl) — 真机样本高效强化学习套件，在 Franka 上练精细插装
  - 🧠 [Kairos 世界模型](#project-kairos-world-model) — 具身世界模型，预测动作后果并做想象式 rollout
  - 🧠 [OpenDM](#project-opendm) — 开放世界具身基础模型，开放词表语义与动作共训
  - 🧠 [NVIDIA Isaac GR00T](#project-isaac-gr00t) — NVIDIA 通用机器人基础模型，双系统架构适配多种本体
  - 🧩 [MCAP](#project-mcap) — 序列化无关的机器人日志容器，流式写入且带索引
  - 🧩 [Rerun](#project-rerun) — 多模态数据可视化与查询 SDK，时间轴对齐图像、点云与关节
  - 🏋️ [robot_lab](#project-robot-lab) — 基于 Isaac Lab 的足式 RL 扩展库，任务与资产开箱可用
  - 🏋️ [walk-these-ways](#project-walk-these-ways) — Unitree Go1 sim-to-real 起步套件，域随机化加并行 PPO
  - 🏋️ [PBHC](#project-pbhc) — KungfuBot 官方实现，让 G1 复现太极与武术等动态动作
  - 🎮 [GELLO](#project-gello) — 低成本通用遥操作主手，支持 7 种机械臂
  - 🎮 [Koch v1.1](#project-koch-v1-1) — LeRobot 生态入门主从臂，12 个 Dynamixel 跑通模仿学习
  - 🎮 [human2humanoid](#project-human2humanoid) — 人形全身加双灵巧手实时遥操作，教师-学生蒸馏出可部署策略
  - 📚 [ROS 运动规划算法集](#project-ros-motion-planning) — 二十余种 ROS 规划算法插件与可视化对比环境


**🤖 机器人项目（按首字母排序）**
- [机器人系统与开源硬件](#机器人系统与开源硬件)
  - [目录](#目录)
  - [🤖 机器人项目](#-机器人项目)
    - [🦾 1. 整机与开源硬件](#-1-整机与开源硬件)
      - [人形机器人](#人形机器人)
      - [四足机器人](#四足机器人)
      - [机械臂与桌面机器人](#机械臂与桌面机器人)
      - [移动机器人](#移动机器人)
    - [👁️ 2. 感知与操作算法](#️-2-感知与操作算法)
      - [SLAM 与感知](#slam-与感知)
      - [抓取与操作](#抓取与操作)
    - [🧠 3. 具身模型与平台工具链](#-3-具身模型与平台工具链)
      - [具身模型](#具身模型)
      - [平台与工具链](#平台与工具链)
    - [🛠️ 4. 数据、训练与遥操作](#️-4-数据训练与遥操作)
      - [学习与训练框架](#学习与训练框架)
      - [数据采集与遥操作](#数据采集与遥操作)
      - [教程与知识库](#教程与知识库)

   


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


<a id="project-poppy-humanoid"></a>

<p align="center">
  <img src="datasets-img/poppy-humanoid.jpg"
       alt="Poppy Humanoid"
       height="300">
</p>

<h3 align="center"><strong>01. Poppy Humanoid</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>经典开源 3D 打印人形机器人，25 个自由度，长期用于机器人教育、人机交互与形态控制研究。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>全机 25 个自由度（双腿 12、双臂 8、躯干 3、头 2），结构件可整体 3D 打印；基于 DYNAMIXEL MX 系列总线舵机，配合 Pypot 库统一控制，配套 Poppy 图形化编程与 Jupyter Notebook 教程；支持 V-REP/Gazebo 仿真与 URDF 模型，可做运动学、动力学与形态控制实验；社区与教学资源丰富，是欧洲创客社区最成熟的开源人形平台之一。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>官方 BOM 列出 25 个 DYNAMIXEL MX 系列总线舵机（腰部大扭矩关节为 MX-64 级，其余为 MX-28 级）、USB2Dynamixel 或 USB2AX 适配器与 12V 电源；上位机可用树莓派 3/4，也可直接用 PC 连接；结构件以 PLA 3D 打印为主。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/poppy-project/poppy-humanoid">poppy-humanoid</a></td>
    </tr>
  </tbody>
</table>

<a id="project-zeroth-bot"></a>

<p align="center">
  <img src="datasets-img/zeroth-bot.jpg"
       alt="Zeroth-01 Bot"
       height="300">
</p>

<h3 align="center"><strong>02. Zeroth-01 Bot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>3D 打印开源人形平台，覆盖硬件、SDK、MuJoCo 仿真与强化学习 Sim2Real 全链路。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>结构件全部 3D 打印，官方公开 BOM 与装配说明，整机成本可控；提供强化学习训练工程与 MuJoCo 仿真环境，打通训练、策略导出到真机部署的链路；自研 Python SDK 统一舵机、IMU 等传感器访问，便于二次开发；设计按学生与创客的能力分步拆解，适合作为第一台人形机器人机体。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>十余路 Feetech 总线舵机构成四肢与躯干关节，配总线舵机驱动板、树莓派级主控、IMU 与 3S 锂电池组；结构件 3D 打印，USB 摄像头可选；BOM 与装配教程随仓库公开。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/zeroth-robotics/zeroth-bot">zeroth-bot</a></td>
    </tr>
  </tbody>
</table>

<a id="project-hopejr"></a>

<p align="center">
  <img src="datasets-img/hopejr.jpg"
       alt="HOPEJr"
       height="300">
</p>

<h3 align="center"><strong>03. HOPEJr</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>DIY 全尺寸开源人形项目，包含完整人形、灵巧手、LeRobot 集成与遥操作外骨骼。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>全尺寸人形，公开机械 CAD、3D 打印件与自绘 PCB，可按模块分阶段装配；配套 HOPE 灵巧手与腕部机构，可做灵巧操作与抓取实验；与 LeRobot 生态打通，支持 1:1 关节映射的外骨骼遥操作、数据录制与模仿学习训练；提供 MuJoCo 仿真与 URDF 模型，真机与仿真共用同一套控制接口。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>全尺寸人形结构件以 3D 打印为主，关节采用总线电机（新版改用 Robstride 02），配套自绘电机驱动与配电 PCB、IMU 与相机；官方按模块给出装配与接线说明，无需焊接即可完成电气连接。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/therobotstudio/hopejr">hopejr</a></td>
    </tr>
  </tbody>
</table>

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


<a id="project-stanford-pupper"></a>

<p align="center">
  <img src="datasets-img/stanford-pupper.jpg"
       alt="Stanford Pupper"
       height="300">
</p>

<h3 align="center"><strong>01. Stanford Pupper</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>斯坦福学生机器人俱乐部的开源四足系列（Pupper/Woofer），以低成本、完整课程和高可复现性著称。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>12 个高扭矩舵机构成 3 自由度单腿，可实现小跑、越障与跳跃；官方给出从 CAD 装配、走线、固件烧录到步态调参的分步视频课程；自带 Python 步态库与游戏手柄遥控，便于课堂演示与二次开发；结构以 3D 打印件加标准件为主，维修与替换成本低，适合反复拆装；仓库同时给出后续 Pupper v3（无刷电机 + 树莓派 5 + 强化学习步态）的资料入口。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>经典 Pupper 方案为 12 个舵机（3 自由度/腿）+ Raspberry Pi 主控 + PWM 舵机驱动板 + 3S 锂电池，机身与腿部结构 3D 打印，IMU 与相机可选；官方后续版本已转向无刷电机与树莓派 5，具体以仓库说明为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/stanfordroboticsclub/stanfordquadruped">stanfordquadruped</a></td>
    </tr>
  </tbody>
</table>

<a id="project-stanford-doggo"></a>

<p align="center">
  <img src="datasets-img/stanford-doggo.jpg"
       alt="Stanford Doggo"
       height="300">
</p>

<h3 align="center"><strong>02. Stanford Doggo</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>斯坦福开源高动态四足平台，以跳跃能力与力控架构闻名（仓库已停止维护，官方推荐转向 Pupper v3）。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>准直驱无刷电机加高扭矩密度关节，单腿推力足以完成跳跃与腾空动作；力控架构让四条腿同时做反馈控制，落地冲击由电机电流环吸收；公开机械加工图纸、自制电机驱动与主控 PCB 以及完整 BOM；附带步态、跳跃与 trot 控制器代码，可作为高动态运动控制的教学案例。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>12 个准直驱无刷电机 + 自研电机驱动板（DRV8323 级三相驱动 + STM32 主控，PCB 公开）+ 髋部位置传感器与可选足端力传感器 + 6S 锂电池；腿部连杆为碳纤维/铝加工件，需一定机加工能力。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/nate711/stanforddoggoproject">stanforddoggoproject</a></td>
    </tr>
  </tbody>
</table>

<a id="project-d1-quadruped"></a>

<p align="center">
  <img src="datasets-img/d1-quadruped.jpg"
       alt="D1 四足机器人"
       height="300">
</p>

<h3 align="center"><strong>03. D1 四足机器人</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>开源研究型四足 D1 的硬件资源与生态导航仓库：机械模型、加工图纸、BOM 与 BMS 全部开放，并串联数据生成、策略训练与实机部署三个软件仓库。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>12 自由度四足构型，机身采用铝合金机加工件与 3D 打印关节件，完整 STEP/STL 与腿部加工图纸公开；BOM、电池管理系统（BMS）PCB 与 STM32 固件一并开源，便于整机复现；软件拆成 D1_Legged_mpc_amp（动作数据生成）、D1_HIMLoco（策略训练）与 D1_rl_sar（部署）三个仓库，形成完整流水线；部署侧支持 MuJoCo 复核、Jetson Orin + USB-CANFD 实机运行与 ONNX 策略导入。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>12 个关节电机（BLDC + 低减速比减速箱）与 CAN 总线驱动器、Jetson Orin 级主控、IMU 与磁编码器、24V 锂电池组；躯干铝合金件与关节 3D 打印件按官方图纸加工，BMS 板需自行打样并烧录固件。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/navbothub/d1">d1</a></td>
    </tr>
  </tbody>
</table>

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


<a id="project-so-101"></a>

<p align="center">
  <img src="datasets-img/so-101.jpg"
       alt="SO-101"
       height="300">
</p>

<h3 align="center"><strong>01. SO-101</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>LeRobot 生态最流行的低成本主从机械臂之一，官方仓库同时维护 SO-100 与 SO-101 两代图纸、固件与教程。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>单臂仅 6 个 Feetech 总线舵机，3D 打印结构件加舵机直驱，无需谐波或行星减速器，装配门槛低；leader/follower 同构主从遥操作，USB 串口即可读取关节角并直接写入 LeRobotDataset 格式；LeRobot 官方提供遥操作、录制、训练（ACT 等）与评测全流程脚本；与 SO-100、LeKiwi 移动底盘等生态件可复用，社区教程、打印参数与标定脚本丰富。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>每臂 6 个 Feetech STS3215 总线舵机、1 块总线舵机控制板、5V 6A 电源与 USB-C 数据线；结构件为 PLA/PETG 3D 打印，配 M4 螺丝与轴承套件；主从两臂结构相同，可分别打印装配。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/therobotstudio/so-arm100">so-arm100</a></td>
    </tr>
  </tbody>
</table>

<a id="project-openarm"></a>

<p align="center">
  <img src="datasets-img/openarm.jpg"
       alt="OpenArm"
       height="300">
</p>

<h3 align="center"><strong>02. OpenArm</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>7 自由度开放人形机械臂平台，面向物理 AI 研究与接触丰富环境部署，覆盖双臂、ROS 2、MuJoCo、Isaac Lab 与遥操作数据采集。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>单臂 7 自由度、人尺度比例与高背驱性，强调人机交互安全性；官方提供 CAN 控制库（openarm_can）、ros2_control/MoveIt 包与 MuJoCo、Isaac Lab 仿真环境；配套 dora-rs 数据流教程，可用 KER 主臂、VR 或 WebXR 采集示教数据；CAD、BOM 与装配文档开放，支持按需选配夹爪与传感器，并提供统一背景与光照的 OpenArm Cell 评测环境。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>单臂 7 个准直驱关节电机，配 CAN 总线驱动与主控工控机；双臂系统另含 2 个平行夹爪、铝合金/碳纤维臂身与 48V 电源模块；机械与电气资料见官方硬件仓库与 docs.openarm.dev。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/enactic/openarm">openarm</a></td>
    </tr>
  </tbody>
</table>

<a id="project-parol6"></a>

<p align="center">
  <img src="datasets-img/parol6.jpg"
       alt="PAROL6"
       height="300">
</p>

<h3 align="center"><strong>03. PAROL6</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>高性能 3D 打印桌面 6 轴机械臂，从机械结构、控制软件到使用方式都按工业机械臂思路设计。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>6 轴串联结构，臂展约 408 mm、负载 0.5–1 kg、重复定位精度 0.1 mm，整机约 5.5 kg；关节采用步进电机加同步带减速，结构件 PETG/ASA 3D 打印；自研 PAROL Commander 软件接近工业示教器，支持关节/笛卡尔编程、队列执行与 URDF；提供 Python API、ROS 2/MoveIt 与多种夹爪接口，官方维护 BOM、STL、打印参数与装配视频。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>6 个闭环步进电机与配套驱动器、定制控制板（基于 Teensy 4.1，含开源固件）、24V 电源；PETG/ASA 3D 打印结构件、同步带与滑轮、轴承与螺丝套件，末端可更换平行夹爪等执行器。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/source-robotics/parol6-desktop-robot-arm">parol6-desktop-robot-arm</a></td>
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


<a id="project-jpl-open-source-rover"></a>

<p align="center">
  <img src="datasets-img/jpl-open-source-rover.jpg"
       alt="JPL 开源火星车"
       height="300">
</p>

<h3 align="center"><strong>01. JPL 开源火星车</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>NASA JPL 推出的可自制六轮火星车平台，采用摇臂-转向架（rocker-bogie）悬挂与六轮阿克曼转向，适合移动机器人、导航与机械结构学习。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>结构以市售标准件加 3D 打印件复刻，普通桌面打印机即可完成大部分零件；完整保留火星车的 rocker-bogie 悬挂与六轮阿克曼转向，可验证越障与悬挂几何；控制器与固件开源，可在 Rosmaster/自写状态机之间切换，对比不同越野控制策略；官方提供逐件装配教程、BOM 与常见踩坑清单，是成本可控的火星车类实物学习路径。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>整机约 10 个电机（6 轮驱动 + 4 轮转向），配 Arduino 主控与电机/舵机驱动板、12V 锂电池组；结构件为标准铝型材、3D 打印件与乐高式轴套，具体型号以官方 BOM 为准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/nasa-jpl/open-source-rover">open-source-rover</a></td>
    </tr>
  </tbody>
</table>

<a id="project-openbot"></a>

<p align="center">
  <img src="datasets-img/openbot.jpg"
       alt="OpenBot"
       height="300">
</p>

<h3 align="center"><strong>02. OpenBot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用 Android 手机充当「大脑」的超低成本开源移动机器人，整车成本可压到 50 美元级别。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>手机承担算力与摄像头、陀螺仪、GPS 感知，完成视觉导航与人物跟随；提供 Arduino 固件、Android App 与 Python 训练脚本，覆盖遥操作、物体跟随、行人跟随与自主导航四种模式；配套 OpenBot 数据集与端到端神经网络训练流程，可直接复现；分 OpenBot 与 OpenBot-Lite 两档，后者用 PCB 替代 Arduino 进一步降低成本。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>Android 手机 1 台（作主控与相机）+ Arduino Nano 或官方 OpenBot PCB + 2 个带编码器 TT 电机与 L298N 驱动板 + 7.4V 锂电池组 + 3D 打印车身与手机支架；蓝牙模块与充电器可选。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/ob-f/openbot">openbot</a></td>
    </tr>
  </tbody>
</table>

<a id="project-micro-wheeled-leg-robot"></a>

<p align="center">
  <img src="datasets-img/micro-wheeled-leg-robot.jpg"
       alt="微型轮腿机器人 Micro-Wheeled_leg-Robot"
       height="300">
</p>

<h3 align="center"><strong>03. 微型轮腿机器人 Micro-Wheeled_leg-Robot</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>号称全球最小的桌面级双轮腿机器人，用两个轮子加两条可伸缩腿实现平衡、跳跃与稳定，面向教学与低成本平衡控制实验。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>欠驱动轮腿结构，通过腿部伸缩改变重心实现自平衡与跳跃；基于 LQR 与状态反馈的全向平衡控制器，可在桌面尺度稳定运行；ESP32 主控带 WebSocket 网页调试，可用手柄遥控并观察姿态曲线；全开源 3D 打印结构与 STEP/CAD 模型，硬件资料可完整复现。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>ESP32 主控板 + L6234 无刷驱动 + 2 个轮毂电机与 2 个关节电机（simpleFOC 驱动）+ MPU6050 IMU + 锂电池组；结构件 3D 打印，共 100 余件，官方提供 BOM 与装配教程。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/mushibo/micro-wheeled_leg-robot">micro-wheeled_leg-robot</a></td>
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


<a id="project-pyslam"></a>

<p align="center">
  <img src="datasets-img/pyslam.jpg"
       alt="pySLAM"
       height="300">
</p>

<h3 align="center"><strong>01. pySLAM</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>Python/C++ 混合的视觉 SLAM 框架，统一管线支持单目、双目与 RGB-D，集成十余种特征与回环方法。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>前端可选 SIFT、ORB、SuperPoint、D2Net 等十余种局部特征，并可组合不同全局描述子做回环检测；统一 VO/SLAM 管线包含局部建图、回环优化、稠密点云重建与基于深度估计的稠密建图；已接入 PyTorch 学习模块，可跑深度估计、实例分割与 Gaussian Splatting 重建；自带三维可视化与数据集回放，不依赖 ROS 也能离线跑 TUM、KITTI、EuRoC。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，Ubuntu 20.04/22.04 + Python 3.8+，依赖 OpenCV、g2o、Pangolin、Eigen 与可选 PyTorch/CUDA；真机采集可用 RealSense D435i 级深度相机或双目 USB 相机，加一台带 USB3 的笔记本即可手持采集。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/luigifreda/pyslam">pyslam</a></td>
    </tr>
  </tbody>
</table>

<a id="project-monogs"></a>

<p align="center">
  <img src="datasets-img/monogs.jpg"
       alt="MonoGS"
       height="300">
</p>

<h3 align="center"><strong>02. MonoGS</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>高斯泼溅 SLAM，用三维高斯表示场景并同时优化相机位姿与地图，直接产出照片级重建（CVPR 2024 Highlight）。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>地图表示改为各向异性 3D 高斯，跟踪与建图同时优化高斯几何与相机位姿；一套代码覆盖单目、双目、RGB-D 三种输入，并支持跟踪与建图分离的 SLAM 范式；建图联合优化高斯基元、位姿与曝光补偿，支持回环与在线可视化；配套 Replica、TUM、EuRoC 等数据配置与评测脚本。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，Ubuntu 20.04+、PyTorch + CUDA 与 diff-gaussian-rasterization 可微渲染器，需 NVIDIA GPU；真机采集用 RGB-D 相机或双目相机，配带 USB3 的笔记本或边缘设备。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/muskie82/monogs">monogs</a></td>
    </tr>
  </tbody>
</table>

<a id="project-kimera-vio"></a>

<p align="center">
  <img src="datasets-img/kimera-vio.jpg"
       alt="Kimera-VIO"
       height="300">
</p>

<h3 align="center"><strong>03. Kimera-VIO</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>MIT 开源的实时视觉惯性里程计与建图系统，在 CPU 上跑紧耦合 VIO、回环与三维网格重建。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>紧耦合 IMU 与双目/单目 VIO 前端，GTSAM iSAM2 因子图后端，可在 CPU 上实时运行；内置回环检测、位姿图优化与 Kimera-Multi 多机协同建图接口；通过 OpenGL 管线生成语义三维网格（Kimera-Semantics），可导出稠密 mesh；高度模块化，支持 EuRoC、KITTI 等数据集评测与 ROS 1/ROS 2 节点。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，需与相机硬同步的 IMU 与双目相机（如 RealSense D435i 级）+ Intel NUC 或 i7 级计算平台；可选配移动平台做实测，模块化设计便于替换相机与 IMU 型号。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/mit-spark/kimera-vio">kimera-vio</a></td>
    </tr>
  </tbody>
</table>

<a id="project-slam-toolbox"></a>

<p align="center">
  <img src="datasets-img/slam-toolbox.jpg"
       alt="SLAM Toolbox"
       height="300">
</p>

<h3 align="center"><strong>04. SLAM Toolbox</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>ROS 1/ROS 2 下的 2D 激光 SLAM 工具包，基于图优化实现终身建图与大规模地图定位。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>基于 Karto 的图优化 SLAM，支持在线建图、离线建图与纯定位三种模式；终身建图可在已有地图上增量更新节点与约束，避免大场景漂移与重复建图；支持扫描匹配与 Ceres 位姿图优化后端，参数可调；提供地图序列化存储与多机器人地图合并接口，与 Nav2 生态无缝衔接。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，需 2D 激光雷达（RPLIDAR/YDLIDAR 级）、带里程计的轮式底盘，以及运行 ROS 2 的 x86 主机或树莓派级板卡。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/stevemacenski/slam_toolbox">slam_toolbox</a></td>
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


<a id="project-libero"></a>

<p align="center">
  <img src="datasets-img/libero.jpg"
       alt="LIBERO"
       height="300">
</p>

<h3 align="center"><strong>01. LIBERO</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向终身机器人学习的知识迁移基准，含 130 个桌面操作任务、四大任务套件与人类示教数据，是 VLA 与模仿学习论文常用评测环境。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>四大套件分工明确：LIBERO-Spatial 考空间关系、LIBERO-Object 考物体识别、LIBERO-Goal 考目标改写、LIBERO-100 考纠缠知识迁移；LIBERO-100 再拆为 LIBERO-90 预训练与 LIBERO-10 下游终身评测；每个任务提供高质量人类遥操作演示，并内置顺序微调与多任务学习基线；生态成熟，大量开源 VLA 直接以 LIBERO 成功率作为主指标，结果横向可比。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，Linux/Ubuntu 20.04+ 与 Python 3.8/3.10，依赖 MuJoCo、robosuite 与 PyTorch；微调建议 RTX 4090 级显卡与 32GB 内存，演示数据需数十 GB 存储，纯 CPU 可评测但速度较慢。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/lifelong-robot-learning/libero">libero</a></td>
    </tr>
  </tbody>
</table>

<a id="project-serl"></a>

<p align="center">
  <img src="datasets-img/serl.jpg"
       alt="SERL"
       height="300">
</p>

<h3 align="center"><strong>02. SERL</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向真机样本高效强化学习的软件套件，在 Franka 机械臂上用少量在线交互训出插销对位、PCB 插装等精细操作策略。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>Actor-Learner 异步架构，通过 agentlace 在控制端与训练端传递策略权重，训练与推理解耦；内置 DRQ、SAC 与行为克隆预热等视觉强化学习智能体，另附通用 Gym 包装器可套在已有任务上；自带 franka_sim（MuJoCo）仿真路径，可先把奖励与观测验证好再切换到真机；支持 SpaceMouse 在线人类干预纠错，是 HIL-SERL 的直接前身。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>仿真路径零硬件；真机需 Franka Panda/Research 3 机械臂与 Franka Hand 夹爪、腕部与第三人称 RGB 相机、3Dconnexion SpaceMouse、带 NVIDIA 显卡的工控机（经 ROS 1 与 Franka 控制柜通信），另需标定板与夹爪指垫。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/rail-berkeley/serl">serl</a></td>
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


<a id="project-kairos-world-model"></a>

<p align="center">
  <img src="datasets-img/kairos-world-model.jpg"
       alt="Kairos 世界模型"
       height="300">
</p>

<h3 align="center"><strong>01. Kairos 世界模型</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>大晓机器人开源的具身世界模型，学习环境动力学并预测未来观测与动作后果，可用于策略评估与数据合成。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>以视频生成骨干构建世界模型，预测给定动作序列下的未来画面；支持在模型内进行想象式 rollout，为下游策略提供合成轨迹；支持多视角相机输入，并保持视角之间的几何一致性；提供训练脚本、推理接口与评估流程，可对接主流具身数据集。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件；训练需多卡 NVIDIA A100/H100 服务器与大容量存储，推理可用单卡 RTX 4090 24GB；实机评测需机械臂平台与多目相机。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/daxiaorobotics/kairos">kairos</a></td>
    </tr>
  </tbody>
</table>

<a id="project-opendm"></a>

<p align="center">
  <img src="datasets-img/opendm.jpg"
       alt="OpenDM"
       height="300">
</p>

<h3 align="center"><strong>02. OpenDM</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>面向通用具身智能的开源开放世界基础模型，把多源机器人数据与开放词表语义结合，提升跨物体、跨场景泛化。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>定位为基础模型而非单一任务策略，训练时混入多机器人、多场景数据以覆盖开放世界分布；视觉与语言同模态输入、动作异步输出，支持用自然语言直接指定目标物体与操作方式；开放词表语义与动作生成共训，新物体只靠语言描述即可尝试操作，不必重新采集示教；提供模型权重与推理接口，可与同厂 Dexbotic 工具链共用数据与训练管线。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件；真机侧需 6–7 自由度单臂或双臂平台（配二指或三指夹爪）、腕部 RGB 相机与固定视角 RGB-D 相机；推理需 24GB 以上显存工作站，更大模型需 40GB 以上服务器，机载部署另配 32–64GB 内存的边缘计算模块。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/dexmal/opendm">opendm</a></td>
    </tr>
  </tbody>
</table>

<a id="project-isaac-gr00t"></a>

<p align="center">
  <img src="datasets-img/isaac-gr00t.jpg"
       alt="NVIDIA Isaac GR00T"
       height="300">
</p>

<h3 align="center"><strong>03. NVIDIA Isaac GR00T</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>NVIDIA 推出的通用机器人基础模型系列，采用视觉-语言-动作双系统架构，可用少量数据微调到不同机器人本体。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>双系统设计：视觉语言骨干做慢思考规划，动作专家输出关节级动作块；多本体统一动作空间，同一模型可适配人形、机械臂与移动平台；支持真人第一视角视频、仿真轨迹与遥操作数据混合训练；提供数据格式规范、后训练微调脚本与部署推理接口模板。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件；训练需多卡 H100/A100 或 RTX 4090 多卡工作站，部署推理可用单张 RTX 4090 24GB 或 Jetson Orin 级边缘单元；真机侧需 6–7 自由度机械臂或人形平台。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/nvidia/isaac-gr00t">isaac-gr00t</a></td>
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

<a id="project-lento-1-0"></a>
<p align="center">
  <img src="datasets-img/lento-1-0.jpg"
       alt="Lento 1.0"
       height="300">
</p>
<h3 align="center"><strong>05. Lento 1.0</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>RLinf 团队开源的通用机器人智能体模型，基于约 270 亿参数视觉语言模型，用最小完备接口 Min ARI 实现实时 Robot-Use Agent，并配套 RUAInfer 推理框架。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>仅用仿真交互轨迹后训练；提出 Min ARI 接口，把机器人操作集中于语义空间定位、三维相对运动与闭环验证纠错，降低学习难度与推理开销；配套 RUAInfer 支持多模型协同推理与异步执行；Franka 真机无相关真机训练轨迹下 40 次测试完成 33 次，成功率 82.5%，稳定状态动作决策延迟约 0.89 秒。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件为主；模型权重与 RUAInfer 推理框架开源，可部署于支持 VLM 推理的 GPU 环境；真机验证使用 Franka 机械臂。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/RLinf">RLinf</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://arxiv.org/abs/2612.18627">原始论文</a> · <a href="https://huggingface.co/RLinf/Lento-1.0">Hugging Face 模型权重</a>


<a id="model-platform"></a>

<a id="project-neso"></a>

<p align="center">
  <img src="datasets-img/neso.jpg"
       alt="Neso"
       height="300">
</p>

<h3 align="center"><strong>06. Neso</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>MolinX 开源的 Robot-Use Agent 系列，含 27B 与 4B 两种参数规模，仅通过仿真强化学习训练即可直接输出末端执行器指令，并开源 Neso-18K 成功轨迹数据集。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>Neso-27B 在 LIBERO-Spatial 仿真任务中通过强化学习自主探索，无需专家示范；采用分层任务训练、可验证任务进度奖励与动态上下文管理降低训练难度；将 27B 的成功轨迹蒸馏给 Neso-4B 并继续 RL；LIBERO-Spatial 成功率 Neso-27B 70.6%、Neso-4B 71.6%；OpenArm 真机四任务 40 次测试成功 12 次（30%）。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件模型；训练在仿真环境（LIBERO-Spatial）中完成；真机验证使用 OpenArm 平台，训练阶段使用单臂 Franka。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/molinx-ai/Neso">Neso</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://arxiv.org/abs/2612.02557">技术报告</a> · <a href="https://huggingface.co/molinx-ai/Neso-27B">Neso-27B 权重</a> · <a href="https://huggingface.co/molinx-ai/Neso-4B">Neso-4B 权重</a> · <a href="https://huggingface.co/datasets/molinx-ai/Neso-18K">Neso-18K 数据集</a>

#### 平台与工具链


<a id="project-mcap"></a>

<p align="center">
  <img src="datasets-img/mcap.jpg"
       alt="MCAP"
       height="300">
</p>

<h3 align="center"><strong>01. MCAP</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>Foxglove 开源的机器人日志容器格式与读写库，序列化无关、可流式写入并带索引，解决多传感器多话题日志统一归档问题。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>格式与序列化解耦，同一条消息可用 protobuf、JSON、ROS msg 或 FlatBuffers 等任意编码并分别索引；支持流式写入而不做二次压缩重排，断电或崩溃后文件仍可读，适合长时间采集；官方提供 C++、Go、Python、TypeScript、Swift、Rust 六种语言库与 CLI（查看、合并、切分），已注册 IANA 媒体类型 application/vnd.mcap；规格文档与 Kaitai 结构化描述公开，第三方可自行实现解析器。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，Linux/macOS/Windows 主机即可，pip install mcap 或包管理器安装 CLI；写入端通常跑在机器人工控机上，建议配 SSD 承接高码率相机与 LiDAR 数据。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/foxglove/mcap">mcap</a></td>
    </tr>
  </tbody>
</table>

<a id="project-rerun"></a>

<p align="center">
  <img src="datasets-img/rerun.jpg"
       alt="Rerun"
       height="300">
</p>

<h3 align="center"><strong>02. Rerun</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>用 Rust 实现的多模态机器人数据可视化与查询 SDK，把图像、点云、关节与策略输出按时间轴对齐渲染。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>内置可回溯的时态内存数据库，时间轴任意拖动即可还原某一时刻的完整场景状态；多速率数据自动对齐，关节指令、相机与 LiDAR 可并排比对，不必手工插值；同一份数据既能可视化，也能用 dataframe 或 SQL 查询后直接喂进训练管线；原生支持 MCAP、rrd、LeRobot 等格式，SDK 覆盖 Python、Rust、C++，Rust 内核加 Arrow 列式存储开销低。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，pip install rerun-sdk 即含 Viewer，也可 cargo install rerun-cli；Linux/macOS/Windows 均可，建议带独显的桌面机与 32GB 以上内存；数据源可为仿真日志或 ROS/LeRobot/MCAP 录制的真机数据。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/rerun-io/rerun">rerun</a></td>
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

<a id="project-embodichain"></a>

<p align="center">
  <img src="datasets-img/embodichain.jpg"
       alt="EmbodiChain"
       height="300">
</p>

<h3 align="center"><strong>09. EmbodiChain</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>DexForce 团队推出的 Real2Sim、Gen2Sim、物理仿真、机器人任务执行与神经动力学学习统一开发平台，核心引擎 DexSim 支持 GPU 并行多物理场模拟。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>覆盖刚体、关节机器人、可变形物体与流体，提供 RGB、深度、分割与三维高斯渲染；把可复用原子技能组合为任务程序，同一任务可跨兼容本体与仿真场景执行；支持数据生产、模仿学习与强化学习；单臂倒水、双臂倒水、桌面整理真机成功率分别约 85%、80%、80%。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件平台，支持与 RLinf、LeRobot 等训练框架集成；仿真与训练需 NVIDIA GPU 环境，真机部署需对应机器人本体。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/DexForce/EmbodiChain">EmbodiChain</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://arxiv.org/abs/2612.18550">技术报告</a> · <a href="https://dexforce.github.io/EmbodiChain/main/index.html">开发文档</a>

<a id="project-inspatio-r2s2r"></a>

<p align="center">
  <img src="datasets-img/inspatio-r2s2r.jpg"
       alt="InSpatio-R2S2R"
       height="300">
</p>

<h3 align="center"><strong>10. InSpatio-R2S2R</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>InSpatio 开源的 Real2Sim2Real 完整工程，提供真实机器人工作站重建、仿真数据采集、模型训练到真机部署的全流程。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>利用真实工位标定数据与图像重建 MuJoCo 仿真环境，在 22 类商品上生成 4400 条仿真操作示范，并用材质与光照随机化扩大视觉多样性；开放统一实验条件，可直接比较 VLA、WAM 与 Code-as-Policy 三条路线；双臂 PiPER 真机实验中 π0.5 在分布内/陌生环境/陌生物体成功率 92.0%/88.6%/80.0%。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>真实机器人工作站用于重建与部署，双臂 PiPER 机械臂用于真机实验；训练与仿真需 GPU 环境，依赖 MuJoCo 等仿真工具链。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/inspatio/InSpatio-R2S2R">InSpatio-R2S2R</a></td>
    </tr>
  </tbody>
</table>
配套资料：<a href="https://arxiv.org/abs/2612.21930">技术报告</a> · <a href="https://r2s2r.inspatio.com/">官方项目页</a> · <a href="https://huggingface.co/datasets/inspatio/R2S2R">Hugging Face 仿真数据集</a>

<a id="project-omnicore-robotdriver"></a>

<p align="center">
  <img src="datasets-img/omnicore-robotdriver.jpg"
       alt="OmniCore RobotDriver"
       height="300">
</p>

<h3 align="center"><strong>11. OmniCore RobotDriver</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>ABB 推出的 OmniCore 控制器客户端库，提供原生 C++、Python 接口及官方 ROS 2 驱动，让工业机械臂接入 ROS 2、AI Agent 与机器人学习生态。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>支持通过 EGMC 实时流式传输位置与指令；高频反馈信号可用于精确记录运动数据以训练 AI 模型；Python 接口支持 Agentic AI 将自然语言任务转为机器人指令；覆盖 ABB 工业机器人与协作机器人产品线。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>需配备 OmniCore 控制器的 ABB 工业机器人/协作机器人；软件侧依赖 ROS 2、C++ 或 Python 环境；驱动本体为 ABB 官方产品，具体兼容性与授权按官方要求确认。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/ABB-Robotics/abb_robotics_omnicore_robotdriver_docs">OmniCore RobotDriver 文档</a></td>
    </tr>
  </tbody>
</table>
配套资料：<a href="https://new.abb.com/news/detail/127575/abb-robotics-launches-omnicore-robotdriver">ABB 官方发布</a>
<a id="project-reset"></a>

<p align="center">
  <img src="datasets-img/reset-vla.jpg"
       alt="ReSET"
       height="300">
</p>

<h3 align="center"><strong>12. ReSET</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>ReSET（Resetting Sequential Evidence Testing）是一种轻量级 VLA 失败监测方法，通过持续观察动作序列变化，在机器人彻底失败前触发上层 Robot-Use Agent 介入。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>仅使用回合级成功/失败标签监督，无需逐帧标注；采用自重置 Shiryaev-Roberts 序贯统计量累积异常证据，短暂波动可自行重置以减少误报；在三类 VLA、三个基准的七组实验中，失败识别时效性与稳定性优于多种对照方法；触发 RUA 接管后可改善异常任务的闭环恢复表现。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件监测模块，可独立部署于已有 VLA 策略之上，无需重新训练整个模型；实验覆盖 LIBERO、LIBERO-Plus、VLABench 等仿真基准。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td>暂未核实到官方 GitHub 仓库</td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://arxiv.org/abs/2612.24820">原始论文</a>

<a id="project-ruabench"></a>

<p align="center">
  <img src="datasets-img/ruabench.jpg"
       alt="RUABench"
       height="300">
</p>

<h3 align="center"><strong>13. RUABench</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>RUABench 是面向动态机器人操作的评测框架，提供四种逐步逼近真实执行条件的时间模式，用于对比智能体在离线、时间约束及实时运行条件下的表现。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>覆盖单臂与双臂机器人、平行夹爪与灵巧手；提供统一非阻塞交互接口及运行时间监测机制，便于分析感知、推理与动作执行之间的时间分配；团队发现部分智能体中重复三维空间查询及机器人状态查询的工具调用占比最高达 74.7%；可用于验证状态缓存、异步推理、动作并行执行及动态任务调度等优化方案。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件评测框架，支持仿真与真机环境；面向 RUA 与具身 Agent 开发，依赖 GPU 推理环境。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/RLinf/RUABench">RUABench</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://arxiv.org/abs/2612.25287">原始论文</a>
<a id="project-skydive-robotics"></a>

<p align="center">
  <img src="datasets-img/skydive-robotics.jpg"
       alt="Skydive 相关机器人项目"
       height="300">
</p>

<h3 align="center"><strong>14. Skydive 相关机器人项目</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>围绕 OpenAI Skydive 开展的机器人相关项目汇总，截至 12 月 17 日已收录 174 项，涉及机械臂、人形机器人、灵巧手等多种本体。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>将机器人控制能力封装为通用智能体能够理解的交互界面，减少针对每种机器人重新设计高层决策系统的工作量；典型案例包括北京大学 DAGroup 的 PyRUA-Skydive，通过约 15 Hz 多路摄像头传输与深度信息将屏幕点击转换为三维空间坐标；已有团队在约 66 秒内完成积木装盒、37 秒内将汽水罐放入抽屉；现阶段实时性仍是局限，目标物体持续移动时延迟可能累积。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>涉及机械臂、人形机器人、灵巧手等多种本体；方案以屏幕交互 + 视觉传输 + 模型推理为主，对具体硬件无统一要求。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td>暂未核实到单一官方 GitHub 仓库，项目汇总见 Awesome Skydive Robotics</td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://www.ithome.com/1/043/240.htm">IT 之家报道</a>

---

<a id="data"></a>
<a id="数据训练"></a>

### 🛠️ 4. 数据、训练与遥操作

涵盖强化学习、模仿学习、数据采集、遥操作系统与机器人开发教程。

<a id="data-rl"></a>

#### 学习与训练框架


<a id="project-robot-lab"></a>

<p align="center">
  <img src="datasets-img/robot-lab.jpg"
       alt="robot_lab"
       height="300">
</p>

<h3 align="center"><strong>01. robot_lab</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>基于 Isaac Lab 的强化学习扩展库，把四足、人形与轮式平台的任务与资产打包成现成任务集，面向足式强化学习入门与教学。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>预置大量任务配置，覆盖 AnyMal D、Unitree Go2/B2/A1 等四足与多个平台，改一行配置即可切换机器人；在 Isaac Lab 之上封装观测、奖励与终止条件的模板类，定义新任务只需重写几个函数；直接对接 rsl_rl 与 skrl 两类训练后端，同一任务可对比不同算法；提供训练、导出 ONNX、Sim2Sim（MuJoCo）与 Sim2Real 的完整链路示例。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件；训练机需 Ubuntu 22.04+、NVIDIA 驱动 535 以上与 RTX 级显卡（Isaac Sim 建议 12GB 以上显存、CUDA 12.x）；真机部署目标为 Unitree Go2/G1 等整机，机载侧配边缘计算模块；Sim2Sim 验证无需机器人。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/fan-ziqi/robot_lab">robot_lab</a></td>
    </tr>
  </tbody>
</table>

<a id="project-walk-these-ways"></a>

<p align="center">
  <img src="datasets-img/walk-these-ways.jpg"
       alt="walk-these-ways"
       height="300">
</p>

<h3 align="center"><strong>02. walk-these-ways</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>Unitree Go1 四足 sim-to-real 起步套件，用 Isaac Gym 并行训练步态策略后直上真机。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>基于 Isaac Gym 的大规模并行 PPO，单卡数千环境同时采样，较快即可训出可用步态；域随机化覆盖摩擦、连杆质量、电机强度与外推力，显著提升从仿真迁移到真机的成功率；仓库自带真机部署脚本与遥控接口，策略网络可在 Go1 机载计算单元上实时推理；论文与配置全部开源，便于逐步调整 reward、PD 增益与随机化幅度。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>训练端为 Ubuntu + NVIDIA 显卡（RTX 3090/4090 级）、32GB 内存；真机端需 Unitree Go1 整机、遥控器与通信线缆，另配一台运行部署脚本的 Ubuntu 笔记本。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/improbable-ai/walk-these-ways">walk-these-ways</a></td>
    </tr>
  </tbody>
</table>

<a id="project-pbhc"></a>

<p align="center">
  <img src="datasets-img/pbhc.jpg"
       alt="PBHC"
       height="300">
</p>

<h3 align="center"><strong>03. PBHC</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>KungfuBot 系列官方实现，用物理驱动的人形全身控制让人形复现太极、武术等高动态动作，面向动作重定向与策略训练研究者。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>多阶段动作处理流水线，把视频、LAFAN、AMASS 等来源统一成 SMPL 格式，再滤波、修正并重定向到 Unitree G1，可选 Mink 或 PHC 两套重定向管线；基于 HumanoidVerse 的强化学习动作模仿框架，IsaacGym 训练、MuJoCo 做 sim2sim 验证；提供动作分析工具（插值、轨迹分析、可视化）与示例动作，方便逐帧排查重定向质量；同一动作集可批量训练多个策略，并在 MuJoCo 中逐条对比成功率。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，运行环境为 Isaac Gym Preview 4 + MuJoCo，Linux + NVIDIA GPU；目标本体为 Unitree G1 人形整机，动作来源可用普通视频或公开动捕数据集；仓库不提供机器人结构件、电路或 BOM。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/telehuman/pbhc">pbhc</a></td>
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


<a id="project-gello"></a>

<p align="center">
  <img src="datasets-img/gello.jpg"
       alt="GELLO"
       height="300">
</p>

<h3 align="center"><strong>01. GELLO</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>低成本通用机械臂遥操作接口，可为多种 follower 机械臂提供直观示教。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>单臂仅需 6 个 Dynamixel 舵机与打印件，成本远低于工业力反馈主手；保持笛卡尔位姿映射，操作者自然拖动即可示教，官方支持 Franka、UR5、AR4、FR3 等 7 种机械臂；提供 Python SDK 与 ROS 2 接口，输出关节轨迹可与 LeRobot 数据格式对接；机构仅需打印与螺丝装配，半天即可完成一台，便于多台并行采集。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>6 个 Dynamixel XM430-W350 级总线舵机、U2D2 串口转接器、12V 电源、3D 打印连杆与握把、M2.5 螺丝与轴承套件；结构件 PETG 打印，重量轻，可单手持握操作。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/wuphilipp/gello_mechanical">gello_mechanical</a></td>
    </tr>
  </tbody>
</table>

<a id="project-koch-v1-1"></a>

<p align="center">
  <img src="datasets-img/koch-v1-1.jpg"
       alt="Koch v1.1"
       height="300">
</p>

<h3 align="center"><strong>02. Koch v1.1</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>LeRobot 生态较早的低成本主从机械臂方案，适合模仿学习入门与复现。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>主从双臂各 6 个 Dynamixel XL330 总线舵机，物料成本低，是 LeRobot 入门教程常见硬件；舵机总线串联，单个 USB 控制板即可驱动全部关节，接线极简；官方提供 teleoperate、record、train（ACT 等）与 eval 全流程脚本，一条命令跑通闭环；打印件紧凑便于桌面部署，社区衍生出腕部相机与柔性夹爪等改进。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>主从各 6 个 Dynamixel XL330-M077-T 总线舵机（共 12 个）、USB 串口控制板、5V 电源、2 个 USB 相机（腕部与俯视）、PLA 3D 打印结构件与螺丝轴承套件。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/jess-moss/koch-v1-1">koch-v1-1</a></td>
    </tr>
  </tbody>
</table>

<a id="project-human2humanoid"></a>

<p align="center">
  <img src="datasets-img/human2humanoid.jpg"
       alt="human2humanoid"
       height="300">
</p>

<h3 align="center"><strong>03. human2humanoid</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>人形机器人全身加双灵巧手的实时遥操作系统，用教师-学生蒸馏得到可部署策略（OmniH2O）。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>教师-学生蒸馏：以 913 维全身遥操作观测训练特权教师策略，再蒸馏出只依赖 VR 可观测量的学生策略，配 DAgger 迭代纠偏；全身与双灵巧手统一遥操作，输入支持 VR 头显、RGB 人体姿态估计（HybrIK）与稀疏关键点；提供 AMASS 到 H1 本体的三步重定向流程：写前向运动学、拟合 SMPL 体型、梯度拟合关键点；训练基于 legged_gym 框架，4096 并行环境可在单张 24GB 显卡上跑通。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>Unitree H1 EDU 整机 + ZED mini 双目相机 + Jetson Orin NX 16GB 机载计算 + 2 个 Inspire 五指灵巧手 + 腕部电机，遥操作可用 Apple Vision Pro 等头显；训练需一台 NVIDIA 工作站与 AMASS 数据集。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/lecar-lab/human2humanoid">human2humanoid</a></td>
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
<a id="project-robowrist-1k"></a>

<p align="center">
  <img src="datasets-img/robowrist-1k.jpg"
       alt="RoboWrist-1K"
       height="300">
</p>

<h3 align="center"><strong>08. RoboWrist-1K</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>BitRobot 联合 Grounded Superintelligence 发布的人类第一人称双手操作数据集，覆盖约 1000 小时真实双手工作过程，通过六路头部相机及左右手腕相机同步采集。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>约 10 万条片段、覆盖 1000 多项真实任务；六路头部相机 + 左右腕部相机全同步，保留抓取、工具接触及局部遮挡等接触视角细节；每条数据提供真实尺度头部位姿、每只手 21 个三维关键点、MANO 手部参数及带时间戳的任务步骤描述；CC BY 4.0 许可，实际访问需申请审核。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>采集端为六摄像头 RoboCap 装置加两个腕部相机；数据以视频 + 三维标注形式发布，使用端需自行解决动作重定向与接触状态推断。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td>暂未核实到官方 GitHub 仓库</td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://huggingface.co/datasets/BitRobot/RoboWrist-1K">Hugging Face 数据集</a>

<a id="project-xrzero-g1"></a>

<h3 align="center"><strong>09. XRZero-G1</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>自变量 XRZero-G1 开源的 100 小时无本体数据预览集，配套数据回放工具与技术报告，面向无本体数据采集与跨本体策略训练。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>提供 UMI Viewer、LeRobot v3 格式转换工具及示例操作轨迹；团队对时间错位、轨迹跳变及动作标注进行自动检查，将视觉与运动数据同步偏差控制在 30 Hz 下小于 3 帧（100 毫秒以内）；支持单臂、双臂与移动操作的无本体人类示范采集；技术报告覆盖便携 VIO 采集保真度、数据自动清洗、触觉迁移与固定预算 UMI DAgger。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>采集端为头戴式视觉惯性接口加两个手持夹爪，支持头部与腕部视角、夹爪状态及可选触觉/六维力信号；部署目标包括 QUANTA X1 Pro、QUANTA X2、TeleTwin Desktop 等平台。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/X-Square-Robot/XRZero-G1">XRZero-G1</a></td>
    </tr>
  </tbody>
</table>

配套资料：<a href="https://huggingface.co/datasets/X-Square-Robot/XRZero-G1-Data-Preview-100h">100 小时数据预览集</a> · <a href="https://github.com/X-Square-Robot/XRZero-G1/blob/main/docs/">技术报告 PDF</a>

#### 教程与知识库


<a id="project-ros-motion-planning"></a>

<p align="center">
  <img src="datasets-img/ros-motion-planning.jpg"
       alt="ROS 运动规划算法集"
       height="300">
</p>

<h3 align="center"><strong>01. ROS 运动规划算法集</strong></h3>

<table width="100%">
  <tbody>
    <tr>
      <td><strong>摘要</strong></td>
      <td>把二十余种全局与局部规划算法封装成 ROS 插件，配可一键切换的 Gazebo 场景，供 AGV 工程师选型与课堂做算法对比实验。</td>
    </tr>
    <tr>
      <td><strong>特点</strong></td>
      <td>全局规划器覆盖 GBFS、Dijkstra、A*、JPS、D*、LPA*、D* Lite、Theta*、Hybrid A*、RRT、RRT*、Informed RRT*、RRT-Connect、Voronoi 以及 ACO、GA、PSO 等进化算法；局部规划器含 PID、LQR、DWA、APF、RPP、MPC 与 TEB，全部走 nav_core 插件接口，改 XML 即换算法；每个算法都带独立 Gazebo 世界与 RViz 配置，同一地图下可直观比较路径长度、平滑度与耗时；提供 Docker 镜像与实机接入说明，仿真调好的插件可原样下放到差速或阿克曼底盘。</td>
    </tr>
    <tr>
      <td><strong>硬件<br>方案</strong></td>
      <td>纯软件，需 Ubuntu 20.04 + ROS Noetic（Desktop-Full）与相关依赖，也可直接用官方 Docker 镜像；实机阶段需差速轮或阿克曼底盘（带编码器与 IMU）+ 2D 激光雷达 + i5 级工控机或树莓派 4。</td>
    </tr>
    <tr>
      <td><strong>GitHub<br>链接</strong></td>
      <td><a href="https://github.com/ai-winter/ros_motion_planning">ros_motion_planning</a></td>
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
