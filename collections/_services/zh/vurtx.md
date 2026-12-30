---
lang: zh
title: "VURT-X"
description: "VCANUS 制造单元运营平台"
date: 2019-10-03
weight: 3
header_transparent: false
fa_icon: false
icon: "assets/images/icons/vurtx-icon.svg"
thumbnail: "/assets/images/gen/services/vurtx-thumb.webp"
image: "/assets/images/gen/services/vurtx-hero.webp"

hero:
  enabled: true
  heading: "VURT-X"
  sub_heading: "制造单元运营平台"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/vurtx-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: false
    list:
      - text: "立即购买"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "primary"
---
## VURT-X — 制造单元运营平台

**VURT-X** 将机器人、测量机、运动装置与控制器汇聚于同一画面，**构成一个单元并在同一画面中运行**。无需在各装置的独立程序之间切换，在 3D 画面中构成单元、编写序列、通过仿真验证后，即可从同一画面执行。

加工、测量与搬运收纳于一个循环之内。

<img src="/assets/images/gen/services/vurtx-screen.webp" alt="VURT-X 画面 — 11 台机器人单元的 3D 视图与序列。" style="display:block; width:100%; height:auto; border-radius:6px; margin:0 auto;">

---

## 现场反复出现的工作

使用单元的一方与构建单元的一方，都在重复同样的工作。

- **耗费在准备上的时间** — 图纸中已有的位置，每当品种变更时都要重新示教，留给精细调整的时间因此减少。
- **彼此分离的工具** — 生成路径的地方、运行机器人的地方、整理测量值的地方，分属不同的程序。
- **看不见的运行状况** — 必须到现场才能确认设备处于何种姿态、正在做什么。

品种变更则重新生成路径，新开发装置则重新开发运行软件。即便是重复同一作业的产线，随着时间推移精度也可能下降，需要进行补正。

---

## VURT-X 的六项核心功能

- **路径构建与即时执行** — 可导入基于形状生成的测量路径，也可在画面中指定姿态直接构建，无需生成并上传代码即可执行，并可将多段移动合并为一条路径不停顿地行进
- **实时数字孪生** — 不仅是机器人，设备、传感器与相机的状态和结果都实时呈现现场
- **一体化作业环境** — 从 3D 模型登记到场景构成、序列编写、仿真与运行，均在同一程序中完成
- **单位动作组合** — 将装置提供的单位动作按顺序与条件组合，使加工、测量与搬运收纳于同一循环。即使厂商不同，组合方式仍然一致
- **并行作业与汇合** — 将一个区间分为若干分支由各装置同时执行，待所有分支结束后再进入下一步
- **机器人精度补正**（选配） — 在构成单元时设定基准原点与平面，并将各台机器人不同的机构补正值纳入路径计算。适用范围请垂询

<img src="/assets/images/gen/zh/services/vurtx-workspace-flow.svg" alt="从登记到运行，都在同一程序中 — 构成单元、编写序列、仿真验证、运行四个阶段。" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## 机器人由本系统直接驱动，控制器的本职保持不变

VURT-X **将姿态与路径直接发送给机器人**。系统计算逆运动学后发往机器人控制器，部分机型经由 PLC 发送。无需生成并上传代码。控制器负责的单位动作实时插补、互锁与安全保持原样。

<img src="/assets/images/gen/zh/services/vurtx-control-layers.svg" alt="按装置种类划分的 VURT-X 承担方式" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

**连续路径运动** — 可将多段移动合并为一条路径，在点与点之间不停顿地连续行进。用于需要沿路径匀速行进的区间。支持范围因机器人机型而异。

自带程序的加工机与测量机，其程序以序列中的一个步骤调用；没有控制器的夹具与治具由 VURT-X 直接控制。三种方式在同一单元内并用。

---

## 将单位动作组合为一个循环

将装置提供的单位动作按顺序与条件加以组合。旋转、抓取、夹紧、开门、调用加工程序、测量姿态直至扫描，**全部收纳在一条序列之中**。即使厂商不同，组合方式仍然一致。

<img src="/assets/images/gen/zh/services/vurtx-unit-actions.svg" alt="将单位动作组合为一个循环 — 各装置的单位动作与一条序列的关系。" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

- **复合工序一个循环** — 将加工、测量与搬运步骤一并纳入，不同种类的作业无需分别构成。
- **I/O 动作同样如此** — 由 PLC 信号统管的夹具、卡盘与治具动作，作为写信号的一个步骤纳入；等待确认信号后再进入下一步骤，并一并指定等待的时限。
- **并行作业与汇合** — 将一个区间分为若干分支，为每个分支指定负责装置，待所有分支结束后再进入下一步。

本公司掌握在不停线的情况下跟随移动对象进行测量与加工的技术。

---

## 构成单元的装置

- **多轴机器人** — 沿路径移动至加工、测量与搬运姿态
- **搬运机器人** — 将对象物搬入搬出单元
- **3D 测量机与扫描仪** — 取得测量姿态并发送测量值
- **激光与加工装置** — 将控制器自身的程序作为序列中的一个步骤调用
- **载台与回转轴** — 变更对象物的姿态
- **相机与传感器** — 配合用于对位与状态确认

即使装置更换，**现场所见的画面与操作方式依然相同**。轴的名称与符号、动作极限等因机型而异的部分，由产品一侧吸收。清单之外的装置种类，通过通用连接接入。

---

## 适用领域

- **加工与后处理** — 去毛刺、研磨、涂布等沿路径作业
- **测量与检查** — 搭载 3D 扫描仪并移动至测量姿态的作业
- **物流与搬运** — 取放、包装、贴标、运送
- **多品种小批量** — 品种频繁变更、需反复重新生成路径的生产

在路径与需求都频繁变更的现场，效果尤为显著。

---

## 致装置制造商

快速构成单元，发生变更时快速修正。

- **汇集模块构成单元** — 选择装置种类与台数构成一个单元，编写序列并即刻验证。
- **快速响应变更** — 需求发生变更时，修正序列即可从下一次执行起生效。
- **无需重新开发运行软件** — 画面与序列编写、仿真、运行均已齐备。

---

## 导入方式

- **以浏览器打开** — 现场 PC 无需单独安装。只要知道地址，在办公室也能查看同一画面。
- **在厂内服务器运行** — 产品在厂内服务器上运行。可为每台装置指定负责人，角色权限分为四级。
- **从一个单元起步** — 一台机器人与一台测量机即可构成单元。增设装置后会一并显示。

从装置选型与布局、3D 模型登记到初期序列构成，我们将全程协同。导入范围与许可将依单元构成在洽谈中确定。

---

## 与前后工序相连

- **[ViaLoom](/services/vialoom/)** — 导入基于形状生成的测量路径，转为序列步骤。
- **[TSLoom](/services/tsloom/)** — 自动保存测量值，判定与报告由 TSLoom 承担。

三款产品均为 VCANUS 自主技术。三款产品之间无需另行开发连接程序。安装、权限与品目登记等初期设定仍属必要。
