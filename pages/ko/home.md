---
lang: ko
layout: home
permalink: "/"
title: "VCANUS"
description: "Data Innovator"
header_transparent: true
meta_title: "Data Innovator"

hero:
  enabled: true
  heading: "데이터에서 제어까지.<br>AI 를 조립해 확장합니다."
  sub_heading: "수집과 분석, 판정에서 장비 제어까지 — 데이터와 분야에 맞는 제품이 있습니다."
  text_color: "#FFFFFF"
  background_color: "#1d2830"
  background_gradient: true
  background_image: "/assets/images/gen/home/ai-data-innovation-large.webp"
  background_image_blend_mode: overlay # "overlay", "multiply", "screen"
  fullscreen_mobile: true
  fullscreen_desktop: false
  height: "660px"
  buttons:
    enabled: false

services:
  enabled: true
  heading: "우리의 제품"
  sub_heading: "데이터를 다루는 제품과 장비를 움직이는 제품을 갖추었습니다. 하나만 쓸 수도, 함께 쓸 수도 있습니다."
  limit: 4
  columns: 2
  sort: "weight" # 'date'
  view_more_button_text: "전체 제품 보기"
  view_more_button_link: "/services"
  prevent_click: false
 
intro:
  enabled: true
  align: left
  image: "/assets/images/gen/content/where-data-meets-progress-thumbnail.webp"
  heading: "까다로운 현장에서 검증했습니다"
  sub_heading: "공개된 기준 자료로 성능을 확인했고, 검증에 쓴 구성을 그대로 실행해 드립니다."
  features:
    enabled: true
    list:
      - text: "공개 기준 자료로 검증 — 쓴 알고리즘은 모두 정식 노드 구성으로 재현할 수 있습니다"
        fa_icon: "fas fa-clipboard-check"
      - text: "사내망에서 완결 — 외부 연결 없이 공장 안에서 끝납니다"
        fa_icon: "fas fa-shield-halved"
      - text: "AI 는 선택 — 규칙만으로도, AI 를 더해서도 운영합니다"
        fa_icon: "fas fa-sliders"
  buttons:
    enabled: true
    list:
      - text: "기술 자료 보기"
        url: "/blog/2026-12-24-tsloom-tech/"
        external: false
        fa_icon: ""
        size: large
        outline: false
        style: "primary"

partners:
  enabled: false
  limit: 5
  sort: "weight" # 'date'

projects:
  enabled: true
  heading: "우리의 솔루션"
  sub_heading: "데이터와 AI로 실제 문제를 어떻게 해결하는지 살펴보세요."
  limit: 3
  columns: 3
  sort: "weight" # 'date'
  view_more_button_text: "전체 솔루션 보기"
  view_more_button_link: "/projects"
  prevent_click: false

outro:
  enabled: true
  align: center
  image: false
  heading: "현장에 맞는 구성부터 함께 봅니다"
  sub_heading: "어떤 설비에서 무엇을 모으고, 어디까지 자동화할지 — 지금 상태를 보고 단계를 제안해 드립니다."
  features:
    enabled: false
    list: []
  buttons:
    enabled: true
    list:
      - text: "문의하기"
        url: "/contact"
        external: false
        size: "large"
        outline: false
        style: "primary"

posts:
  enabled: true
  heading: "최신 게시물"
  sub_heading: "데이터와 AI에 관한 최신 인사이트, 뉴스, 혁신 소식을 확인하세요."
  limit: 3
  columns: 3
  sort: "weight" # 'date'
  view_more_button_text: "전체 게시물 보기"
  view_more_button_link: "/blog"
  prevent_click: false
---
