---
lang: ja
layout: home
permalink: "/"
title: "VCANUS"
description: "データイノベーター"
header_transparent: true
meta_title: "データイノベーター"

hero:
  enabled: true
  heading: "データから制御まで。<br>AI を組み立て、拡張する。"
  sub_heading: "収集と分析、判定から装置制御まで — データと分野に合った製品を提供します。"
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
  heading: "製品"
  sub_heading: "データを扱う製品と、装置を動かす製品を取り揃えています。一つだけでも、組み合わせても使えます。"
  limit: 4
  columns: 2
  sort: "weight" # 'date'
  view_more_button_text: "すべての製品を見る"
  view_more_button_link: "/services"
  prevent_click: false
 
intro:
  enabled: true
  align: left
  image: "/assets/images/gen/content/where-data-meets-progress-thumbnail.webp"
  heading: "必要な機能はすでに製品の中にあります"
  sub_heading: "収集・前処理・判定・制御がノードとして揃っており、組み合わせを決めるだけです。範囲を広げるときも最初の構成をそのまま使います。"
  features:
    enabled: true
    list:
      - text: "揃った機能を組み合わせる — 収集から制御までノードとして用意されています"
        fa_icon: "fas fa-cubes"
      - text: "広げてもそのまま — 範囲が大きくなっても最初の構成を作り直しません"
        fa_icon: "fas fa-expand"
      - text: "AI は選択 — ルールだけでも、AI を加えても運用します"
        fa_icon: "fas fa-sliders"
  buttons:
    enabled: true
    list:
      - text: "すべての製品を見る"
        url: "/services"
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
  heading: "ソリューション"
  sub_heading: "データとAIで現場の課題をどのように解決しているかをご覧ください。"
  limit: 3
  columns: 3
  sort: "weight" # 'date'
  view_more_button_text: "すべてのソリューションを見る"
  view_more_button_link: "/projects"
  prevent_click: false

outro:
  enabled: true
  align: center
  image: false
  heading: "どこから始めるかを一緒に決めます"
  sub_heading: "何を集め、どこまで自動化するか — 現在の構成を見て段階をご提案します。"
  features:
    enabled: false
    list: []
  buttons:
    enabled: true
    list:
      - text: "お問い合わせはこちら"
        url: "/contact"
        external: false
        size: "large"
        outline: false
        style: "primary"

posts:
  enabled: true
  heading: "最新記事"
  sub_heading: "データとAIに関する最新のインサイト、ニュース、イノベーションをお届けします。"
  limit: 3
  columns: 3
  sort: "weight" # 'date'
  view_more_button_text: "すべての記事を見る"
  view_more_button_link: "/blog"
  prevent_click: false
---
