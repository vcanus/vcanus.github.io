---
layout: list
title: "Products"
description: "Time series and images, geometry and motion — a product for each. They share one structure, so you can combine as many as you need."
permalink: "/services/"
header_transparent: false

hero:
  enabled: true
  heading: "Products"
  sub_heading: "Time series and images, geometry and motion — a product for each. They share one structure, so you can combine as many as you need."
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
  data: "Products that handle data"
  motion: "Products that move equipment"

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
  heading: "Solve complex challenges with our data-driven expertise."
  sub_heading: "We turn your vision into intelligent solutions—from concept to deployment."
  buttons:
    enabled: true
    list:
      - text: "Contact Us Today"
        url: "/contact"
        external: false
        fa_icon: false
        size: normal
---
