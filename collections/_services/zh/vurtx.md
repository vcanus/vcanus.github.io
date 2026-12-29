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

**VURT-X** 将机器人、测量设备、运动装置和控制器汇集到同一个界面，**先构建单元，再在同一个界面中运营**。无需在各设备各自的程序之间来回切换，而是在 3D 界面中构建单元、编写序列、通过仿真验证，然后从同一个界面执行。

加工、测量与搬运可纳入同一个循环。

**VURT-X 的六项核心功能**

- **路径构建与即时执行** — 可导入基于形状生成的路径，也可在画面中指定姿态直接构建，无需生成并上传代码即可执行
- **实时数字孪生** — 不只是机器人，设备、传感器、相机的状态与结果也实时呈现现场情况
- **一体化作业环境** — 从对象注册到场景构建、序列编写、仿真与控制，均在同一个程序中完成
- **单元动作组合** — 将各设备提供的单元动作按顺序与条件组合，把加工、测量与搬运纳入同一个循环。即使厂商不同，组合的方式也保持一致
- **并行分支与汇合** — 将一个区间拆分为多个分支，由各设备同时执行，所有分支结束后再进入下一步
- **机器人精度补正**（选配） — 在搭建单元时设定基准原点与平面，并将各台机器人不同的机构补正值纳入路径计算。适用范围请咨询我们

---

## 在控制层级中的位置

VURT-X **并不取代设备控制器**。控制器负责的单位动作与实时插补、互锁与安全保持原样。

<img src="/assets/images/gen/zh/services/vurtx-control-layers.svg" alt="VURT-X 在控制层级中的位置" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

配备控制器的设备，其单位动作可作为序列中的一个步骤被调用。没有控制器的设备则由 VURT-X 直接控制。两种方式在同一个单元中并存。

---

## 构成单元的设备

- **多轴机器人** — 工作坐标与关节运动，调用控制器程序
- **搬运机器人** — 物料转运与上下料
- **3D 测量设备与激光设备** — 移动至测量姿态以采集形状
- **平台与运动装置** — 位置与速度控制
- **设备相机** — 对位与确认
- **末端执行器与辅助装置** — 工具、夹爪、信号输入输出
- **通用对接** — 不属于以上类别的设备

即使设备发生更换，**现场看到的界面与操作方式仍然相同**。轴名称、符号、动作限位等各机型之间的差异由产品吸收。

---

## 应用领域

- **加工与后处理** — 去毛刺、研磨、涂覆等沿路径进行的作业
- **测量与检测** — 移动至测量姿态采集形状的作业
- **物流与搬运** — 取放、包装、贴标、转运
- **多品种小批量** — 品种频繁变化、需要反复重新规划路径的生产

---

## 对设备制造方而言

每开发一台新设备，并不需要从零重写运营软件。

- **位置已经预留** — 机器人、搬运、测量、运动、信号与通用对接，各设备类别在产品内各有其位，每个类别的命令约定均已确定。
- **需要添加的是对接层** — 加入新设备时所要编写的，是该设备的一个对接层，并以同类别的既有设备为范本。
- **其余部分随之而来** — 界面与序列编写、仿真、运营与历史记录可直接沿用。

工作量集中到控制对接这一处。

---

## 与前后工序相连

- **[ViaLoom](/services/vialoom/)** — 由形状生成的加工与测量路径，接收后即可执行。
- **[TSLoom](/services/tsloom/)** — 单元产生的测量值与执行记录，移交至设备运营与检测报告。

无需另行采购软件再行拼接，整条链路即可贯通。
