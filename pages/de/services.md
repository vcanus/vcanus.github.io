---
lang: de
layout: list
title: "Produkte"
description: "Zeitreihen und Bilder, Geometrie und Bewegung — für jeden Gegenstand ein Produkt. Sie stehen auf derselben Struktur und lassen sich beliebig kombinieren."
permalink: "/services/"
header_transparent: false

hero:
  enabled: true
  heading: "Produkte"
  sub_heading: "Zeitreihen und Bilder, Geometrie und Bewegung — für jeden Gegenstand ein Produkt. Sie stehen auf derselben Struktur und lassen sich beliebig kombinieren."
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
      - text: "Kontakt"
        url: "/contact"
        external: false
        fa_icon: false
        size: large
        outline: true
        style: "light"

# 제품 묶음 이름 — 묶음은 _data/lines.yml 의 group (홈의 services.groups 와 같은 말)
groups:
  data: "Produkte, die Daten verarbeiten"
  motion: "Produkte, die Anlagen bewegen"

grid:
  collection: "services"
  sort_by: "weight" # "date", "weight"
  columns: 3
  prevent_click: false

intro:
  enabled: false
  align: left
  image: false
  heading: "Eine Full-Service-Agentur"
  sub_heading: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut eget sapien in elit semper accumsan. Pellentesque accumsan ut tortor eu varius. Sed id tincidunt massa, ut egestas orci."
  buttons:
    enabled: false
    list:
      - text: "Über uns"
        url: "/about/"
        external: false
        fa_icon: false
        size: normal

outro:
  enabled: true
  align: left
  image: false
  heading: "Lösen Sie komplexe Herausforderungen mit unserer datengetriebenen Expertise."
  sub_heading: "Wir machen aus Ihrer Vision intelligente Lösungen – vom Konzept bis zum Einsatz."
  buttons:
    enabled: true
    list:
      - text: "Kontaktieren Sie uns"
        url: "/contact"
        external: false
        fa_icon: false
        size: normal
---
