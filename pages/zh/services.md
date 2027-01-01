---
lang: zh
layout: list
title: "产品"
description: "时序数据与图像、形状与动作 — 每类对象都有相应产品。它们构建在同一结构之上，可按需组合。"
permalink: "/services/"
header_transparent: false

hero:
  enabled: true
  heading: "产品"
  sub_heading: "时序数据与图像、形状与动作 — 每类对象都有相应产品。它们构建在同一结构之上，可按需组合。"
  text_color: "#FFFFFF"
  background_color: false
  background_gradient: true
  background_image: "/assets/images/gen/home/home-8-large.webp"
  background_image_blend_mode: overlay # "overlay", "multiply", "screen"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: "500px"
  buttons:
    enabled: false
    list:
      - text: "联系我们"
        url: "/contact"
        external: false
        fa_icon: false
        size: large
        outline: true
        style: "light"

# 제품 묶음 이름 — 묶음은 _data/lines.yml 의 group (홈의 services.groups 와 같은 말)
groups:
  data: "处理数据的产品"
  motion: "驱动设备的产品"

grid:
  collection: "services"
  sort_by: "weight" # "date", "weight"
  columns: 3
  prevent_click: false

intro:
  enabled: false
  align: left
  image: false
  heading: "全方位服务机构"
  sub_heading: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut eget sapien in elit semper accumsan. Pellentesque accumsan ut tortor eu varius. Sed id tincidunt massa, ut egestas orci."
  buttons:
    enabled: false
    list:
      - text: "关于我们"
        url: "/about/"
        external: false
        fa_icon: false
        size: normal

outro:
  enabled: true
  align: left
  image: false
  heading: "以数据驱动的专业能力，攻克复杂挑战。"
  sub_heading: "从概念到部署，我们将您的构想转化为智能解决方案。"
  buttons:
    enabled: true
    list:
      - text: "立即联系我们"
        url: "/contact"
        external: false
        fa_icon: false
        size: normal
---
