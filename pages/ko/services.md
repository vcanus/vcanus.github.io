---
lang: ko
layout: list
title: "제품"
description: "시계열과 영상, 형상과 동작 — 다루는 대상마다 제품이 있습니다. 같은 구조 위에 있어 필요한 만큼 함께 씁니다."
permalink: "/services/"
header_transparent: false

hero:
  enabled: true
  heading: "제품"
  sub_heading: "시계열과 영상, 형상과 동작 — 다루는 대상마다 제품이 있습니다. 같은 구조 위에 있어 필요한 만큼 함께 씁니다."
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
      - text: "Contact Us"
        url: "/contact"
        external: false
        fa_icon: false
        size: large
        outline: true
        style: "light"

# 제품 묶음 이름 — 묶음은 _data/lines.yml 의 group (홈의 services.groups 와 같은 말)
groups:
  data: "데이터를 다루는 제품"
  motion: "장비를 움직이는 제품"

grid:
  collection: "services"
  sort_by: "weight" # "date", "weight"
  columns: 3
  prevent_click: false

intro:
  enabled: false
  align: left
  image: false
  heading: "A Full Service Agency"
  sub_heading: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut eget sapien in elit semper accumsan. Pellentesque accumsan ut tortor eu varius. Sed id tincidunt massa, ut egestas orci."
  buttons:
    enabled: false
    list:
      - text: "About Us"
        url: "/about/"
        external: false
        fa_icon: false
        size: normal

outro:
  enabled: true
  align: left
  image: false
  heading: "데이터 기반 전문성으로 복잡한 과제를 해결하세요."
  sub_heading: "개념에서 배포까지—여러분의 비전을 지능형 솔루션으로 전환합니다."
  buttons:
    enabled: true
    list:
      - text: "지금 문의하기"
        url: "/contact"
        external: false
        fa_icon: false
        size: normal
---
