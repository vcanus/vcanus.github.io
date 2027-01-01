---
lang: ja
layout: list
title: "製品"
description: "時系列と画像、形状と動作 — 扱う対象ごとに製品があります。同じ構造の上にあるため、必要なだけ組み合わせられます。"
permalink: "/services/"
header_transparent: false

hero:
  enabled: true
  heading: "製品"
  sub_heading: "時系列と画像、形状と動作 — 扱う対象ごとに製品があります。同じ構造の上にあるため、必要なだけ組み合わせられます。"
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
      - text: "お問い合わせ"
        url: "/contact"
        external: false
        fa_icon: false
        size: large
        outline: true
        style: "light"

# 제품 묶음 이름 — 묶음은 _data/lines.yml 의 group (홈의 services.groups 와 같은 말)
groups:
  data: "データを扱う製品"
  motion: "装置を動かす製品"

grid:
  collection: "services"
  sort_by: "weight" # "date", "weight"
  columns: 3
  prevent_click: false

intro:
  enabled: false
  align: left
  image: false
  heading: "フルサービスのエージェンシー"
  sub_heading: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut eget sapien in elit semper accumsan. Pellentesque accumsan ut tortor eu varius. Sed id tincidunt massa, ut egestas orci."
  buttons:
    enabled: false
    list:
      - text: "会社概要"
        url: "/about/"
        external: false
        fa_icon: false
        size: normal

outro:
  enabled: true
  align: left
  image: false
  heading: "データドリブンの専門性で、複雑な課題を解決します。"
  sub_heading: "構想からデプロイまで、お客様のビジョンをインテリジェントなソリューションへと形にします。"
  buttons:
    enabled: true
    list:
      - text: "お問い合わせはこちら"
        url: "/contact"
        external: false
        fa_icon: false
        size: normal
---
