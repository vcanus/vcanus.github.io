---
lang: es
layout: list
title: "Productos"
description: "Series temporales e imágenes, geometría y movimiento — un producto para cada objeto. Comparten una misma estructura, de modo que se combinan según haga falta."
permalink: "/services/"
header_transparent: false

hero:
  enabled: true
  heading: "Productos"
  sub_heading: "Series temporales e imágenes, geometría y movimiento — un producto para cada objeto. Comparten una misma estructura, de modo que se combinan según haga falta."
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
      - text: "Contáctenos"
        url: "/contact"
        external: false
        fa_icon: false
        size: large
        outline: true
        style: "light"

# 제품 묶음 이름 — 묶음은 _data/lines.yml 의 group (홈의 services.groups 와 같은 말)
groups:
  data: "Productos que tratan los datos"
  motion: "Productos que mueven los equipos"

grid:
  collection: "services"
  sort_by: "weight" # "date", "weight"
  columns: 3
  prevent_click: false

intro:
  enabled: false
  align: left
  image: false
  heading: "Una agencia de servicio integral"
  sub_heading: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut eget sapien in elit semper accumsan. Pellentesque accumsan ut tortor eu varius. Sed id tincidunt massa, ut egestas orci."
  buttons:
    enabled: false
    list:
      - text: "Acerca de nosotros"
        url: "/about/"
        external: false
        fa_icon: false
        size: normal

outro:
  enabled: true
  align: left
  image: false
  heading: "Resuelva desafíos complejos con nuestra experiencia basada en datos."
  sub_heading: "Convertimos su visión en soluciones inteligentes, desde el concepto hasta la implementación."
  buttons:
    enabled: true
    list:
      - text: "Contáctenos hoy"
        url: "/contact"
        external: false
        fa_icon: false
        size: normal
---
