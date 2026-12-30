---
layout: home
permalink: "/"
title: "VCANUS"
description: "Data Innovator"
header_transparent: true
meta_title: "Data Innovator"

hero:
  enabled: true
  heading: "From Data to Control.<br>AI, Assembled to Grow."
  sub_heading: "From acquisition and analysis to judgment and device control — a product for each kind of data and domain."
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
  heading: "Our Products"
  sub_heading: "Products that handle data, and products that move equipment. Use one on its own, or use them together."
  limit: 4
  columns: 2
  sort: "weight" # 'date'
  view_more_button_text: "View All Products"
  view_more_button_link: "/services"
  prevent_click: false
 
intro:
  enabled: true
  align: left
  image: "/assets/images/gen/content/where-data-meets-progress-thumbnail.webp"
  heading: "Proven where it matters"
  sub_heading: "We verified performance on public reference datasets, and we will run that same setup on your data."
  features:
    enabled: true
    list:
      - text: "Verified on public reference data — every algorithm we used is reproducible as a standard node setup"
        fa_icon: "fas fa-clipboard-check"
      - text: "Self-contained on your own network — nothing leaves the plant"
        fa_icon: "fas fa-shield-halved"
      - text: "AI is optional — run on rules alone, or add AI where it pays"
        fa_icon: "fas fa-sliders"
  buttons:
    enabled: true
    list:
      - text: "Read the technical write-up"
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
  heading: "Our Solutions"
  sub_heading: "Explore how we solve real-world challenges with data and AI."
  limit: 3
  columns: 3
  sort: "weight" # 'date'
  view_more_button_text: "View All Solutions"
  view_more_button_link: "/projects"
  prevent_click: false

outro:
  enabled: true
  align: center
  image: false
  heading: "Let's start with what your floor actually needs"
  sub_heading: "Which equipment, which signals, how far to automate — we look at where you are and propose the steps."
  features:
    enabled: false
    list: []
  buttons:
    enabled: true
    list:
      - text: "Talk to us"
        url: "/contact"
        external: false
        size: "large"
        outline: false
        style: "primary"

posts:
  enabled: true
  heading: "Latest Posts"
  sub_heading: "Stay updated with our latest insights, news, and innovations in data and AI."
  limit: 3
  columns: 3
  sort: "weight" # 'date'
  view_more_button_text: "View All Posts"
  view_more_button_link: "/blog"
  prevent_click: false
---
