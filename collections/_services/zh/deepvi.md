---
lang: zh
title: "DeepVi"
description: "工业视觉平台 — 从判定到解读"
date: 2019-10-03
weight: 2
header_transparent: false
fa_icon: false
icon: "assets/images/icons/deepvi-icon.svg"
thumbnail: "/assets/images/gen/services/deepvi-thumb.webp"
image: "/assets/images/gen/services/deepvi-hero.webp"

hero:
  enabled: true
  heading: "DeepVi"
  sub_heading: "从判定到解读 — 测量与 AI 在同一处协同工作的工业视觉平台"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false # "overlay", "multiply", "screen"
  background_image: "/assets/images/gen/services/deepvi-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: true
    list:
      - text: "试用 DeepVi Beta"
        url: "https://www.deepvi.app/?utm_source=vcanus_home&utm_medium=product_hero"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "light"
---

**DeepVi** 涵盖从相机图像采集到判定的全过程，可**在现场立即开始**。分类、检测与分割已备有**现成的训练配置** — 装入数据即可开始 — 尺寸测量也在同一画面之中。**它不止于判定** — 将所见内容读取为属性并与书面条件比对的解读工作，也在同一平台内完成。直至模型维护的六个阶段，都在同一产品内运行。

<img src="/assets/images/gen/services/deepvi-overview.svg" alt="DeepVi 概览 — 分析图像的三种方法、六个阶段、模型维护" style="display:block; width:100%; height:auto; max-width:1100px; margin:1.5rem auto; border-radius:10px;">

## 当前存在的问题

- **人员** — 最了解检查标准的人在现场，模型却要交给外部制作。
- **数据** — 训练需要缺陷样本。缺陷本就少见，新品种更没有积累。
- **时间** — 设备和品种一变，准确度就会下降。很难判断何时该重新训练。
- **测量被搁在一边** — 测量设备与 AI 检查是两套独立的系统，结果只能由人工核对。

## 分析图像的三种方法

区别在于**判定依据什么** — 参考图像、训练得到的模型，还是视觉语言模型。DeepVi 三者兼备，可**根据产品与工序选择并组合**。

### 1. 基于参考图像 — 合格品就是基准

与**合格品的参考图像**比较后作出判定。**测量、对位与异常检测**属于这一类。

- **相机标定** — 拍摄标定板，输入规格，通过质量检查，得到标定结果。像素由此换算为实际尺寸。必须通过质量检查才能使用。标定结果按版本保存，并指定其中一个用于现场
- **Align** — 以基准标记校正位置与旋转。**偏移量以数值给出**，全部测试图像都须达到阈值才算通过。文字、反光等干扰对位的区域可指定为排除区域
- **检查工具** — 测量距离、角度、半径与模板区域，按标称值及上下限判定 OK/NG。标称值可取自参考图像，也可直接输入
- **读码** — DataMatrix、QR 与条形码在同一处读取
- **配方** — 测量配置按版本管理。预验证全部通过后，才视为已验证的配方

- **异常检测** — **仅凭合格品图像即可开始**。无需收集缺陷样本
- **按面积判定** — 汇总缺陷的面积与位置，按其占允许面积的比例判定。与测量采用相同的公差概念
- **与对位配合** — 在同一工作流中先对位再查找异常，因此即使工件摆放歪斜，也按同一基准判定
<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-inspection.jpg" alt="检查配方 — 每个测量项都设有标称值与公差，并判定 OK/NG" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-anomaly.jpg" alt="异常检测 — 按允许面积对全部工件进行判定" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 2. 基于训练模型 — 以现场数据训练

由**以现场数据训练的模型**作出判定。**分类、检测与分割**属于这一类。

- **立即开始，边用边改** — 分类、检测与分割已备有**现成的训练配置**。选定数据集即可运行；训练轮数、批大小、学习率与早停在画面上调整。配置本身也可**在工作流中调整，无需修改代码** — 添加或更换节点即可改变构成。

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-training.jpg" alt="训练 — 在现成配置的基础上，于画面中调整训练轮数、批大小、学习率与早停" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-models.jpg" alt="模型管理 — 训练完成的模型连同版本、数据集与状态一并列入清单" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>
- **分类、检测、分割** — 辨别是什么，找出在哪里，提取出边界。提供与用途相符的模型系列，系列仍在持续增加

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-detection.jpg" alt="检测 — 在相机视频流中找出目标，并记录预处理、推理与后处理的耗时" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-segmentation.jpg" alt="分割 — 提取缺陷边界，并记录置信度与处理时间" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 3. 基于视觉语言模型 — 与书面条件比对

这里不做训练，而是直接调用**视觉语言模型**（VLM）。第 2 类的模型以现场数据训练后使用；视觉语言模型则**无需训练，直接使用**。它将所见内容转为描述，并与**预先写下的条件**比对。

- **读取为属性** — 视觉语言模型读取图像，并将其分解为**各部位的状态**。以人为例：头部、眼镜、上衣、下装、鞋、携带物品
- **可以部署在现场** — 在自有服务器上运行还是使用**外部服务**，在部署时决定。部署在内部时，图像不会离开工厂。
- **不拖慢检查** — 解读与检查分开处理，不会阻塞检查流程。
- **以“没有”为条件** — “未佩戴安全帽的人”可**直接写成条件本身**。共三种：必须有、必须没有，以及外观特征
- **修订历史** — 条件予以保存并跟踪其变更。条件修改后，即按新条件重新比对

<img src="/assets/images/gen/services/deepvi-interpretation.svg" alt="基于视觉语言模型的分析 — 找出并跟踪目标，选取代表帧，读取为属性，再与书面条件比对" style="display:block; width:100%; height:auto; max-width:980px; margin:1.5rem auto;">

> **分工** — 参考图像能完成的工作不使用模型，模型该做的工作也不交给文字描述。已知的尺寸由测量保证，未知的外观由异常检测覆盖，仅以文字存在的条件交给视觉语言模型。不强求一种方法包办一切，而是为每项工作**选择合适的方法**。

## 六个阶段连成一个闭环

| 阶段 | 内容 |
|---|---|
| 数据存储 | 通过网页批量上传并按文件夹管理。数据集引用原始数据，因此增加数据集不会增加存储占用 |
| 数据集 | 分类、检测与分割的标注在同一工具中完成。提供 AI 辅助分割与自动标注，支持标准格式的导入与导出 |
| 训练 | 按节点运行、暂停与恢复，并调整参数。损失曲线与评估指标在同一画面中查看 |
| Align · 检查 | 即上文第 1 类中的测量配置 |
| 推理 | 依据相机视频流或文件进行判定。结果、坐标、时间戳与处理时间均予记录，并可查询 |
| 复核 | 检查结果并重新标注。批准、附原因的驳回以及丢弃，均记入历史 |

- 复核中修正的数据回到数据集，用于下一次训练 — **一个让误判变成更好训练数据的闭环**
- 判定结果（OK/NG、类别、坐标、异常分数）作为工作流中的条件，驱动**设备控制、数据记录与报警**

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-labeling.jpg" alt="数据集 — 分类、检测与分割的标注在同一工具中完成，可细化到构成边界的各个点" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-review.jpg" alt="复核 — 检查判定结果并予以批准或驳回；修正的内容成为下一次的训练数据" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

## 模型自行保持准确度

- **评分** — 以复核后的结果对运行中的模型持续评分。召回率与精确率**按类别**查看，因此总体数值正常而某一类缺陷被漏检的情况也能显现出来。
- **自动再训练** — 低于设定阈值的状态持续一段时间后自动开始
- **候选比较** — 训练结果不直接投入运行，而是成为候选。候选与现用模型**在相同图像上比较**，只有更好时才升级为正式模型
- **回滚监视** — 升级之后仍持续监视。准确度下降时，恢复为上一个模型。
- **历史** — 每次切换都连同时间、触发事件、结果与原因一并记录
- **手动控制** — 自动升级与自动再训练可分别停用。也支持经批准后再升级的方式

<img src="/assets/images/gen/services/deepvi-monitoring.jpg" alt="模型监控 — 召回率随模型换代而恢复，升级与再训练均留在历史中" style="display:block; width:100%; height:auto; max-width:760px; margin:1.5rem auto; border-radius:8px;">

## 部署与运维

- **推理在设备旁，训练在中心** — 现场只放置判定部分，训练与模型管理留在服务器上
- **本地部署、云端、物理隔离网络** — 全部安装在内部，图像不会离开工厂
- **按角色划分的权限与历史** — 画面权限按角色划分；批准、驳回与模型切换均保存为历史
- **NPU 加速** — 在推理专用的边缘设备上搭载 NPU，同一硬件可处理更多相机。用于解读的视觉语言模型**分布在多个 NPU 上运行**，以加快响应。
- **设备对接** — 判定结果直接连接到设备控制、数据记录与报警

## 带来的变化

| 现在 | 使用 DeepVi |
|---|---|
| 开展 AI 检查需要懂模型的人员 | 训练配置已经备好 — 装入数据即可开始 |
| 要等缺陷样本积累起来才能开始训练 | 仅凭合格品图像即可开始 |
| 尺寸检查与 AI 检查各自独立 | 在同一工作流中一并判定 |
| 模型性能下降却难以察觉 | 运行中以复核后的结果持续评分 |
| 再训练要等人来安排 | 低于阈值后自动开始 |
| 模型更换后难以撤回 | 在相同图像上比较，变差时回滚 |
| 标注、训练与检查分散在不同工具中 | 六个阶段在同一产品内运行 |
| 判定结果由人工转录 | 判定结果直接成为设备控制、记录与报警 |
| 以文字写下的条件靠人眼确认 | 读取为属性后自动比对 |
| 图像被送往外部 | 安装在工厂服务器上，全程在厂内完成 |

## 适用领域

- **半导体与显示** — 芯片与封装的外观缺陷、键合状态、引脚的尺寸与平整度、面板的点缺陷、线缺陷与异物
- **电子装配** — 电路板组装检查、连接器针脚检查、焊接状态
- **机械与金属加工** — 加工件的形状与位置测量、装配状态确认
- **工业安全** — 防护用具佩戴确认、着装规定的遵守检查
- **智慧农业与物流** — 生长状况量化、物品分拣、跟踪、计数、越线与滞留检测

## 配合使用的产品

- **[TSLoom](/services/tsloom/)** — 设备信号、工艺数据与图像判定在同一工作流中处理。判定依据与其工艺上下文一并保存。
- **[VURT-X](/services/vurtx/)** — 将检测到的坐标传递为机器人动作。

## 下一步

建议先用您现有的图像进行确认。

- **云端 Beta** — 上传后即可直接进行标注、训练与判定
- **现场安装** — 包括物理隔离网络，欢迎垂询

请告知您希望在哪台设备上查看什么，我们将首先一同确认三种方法中哪一种合适。
