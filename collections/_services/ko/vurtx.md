---
lang: ko
title: "VURT-X"
description: "VCANUS 제조 셀 운영 플랫폼"
date: 2019-10-03
weight: 3
header_transparent: false
fa_icon: false
icon: "assets/images/icons/vurtx-icon.svg"
thumbnail: "/assets/images/gen/services/vurtx-thumb.webp"
image: "/assets/images/gen/services/vurtx-hero.webp"

hero:
  enabled: true
  heading: "VURT-X"
  sub_heading: "제조 셀 운영 플랫폼"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/vurtx-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: false
    list:
      - text: "Buy Now"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "primary"
---
## VURT-X — 제조 셀 운영 플랫폼

**VURT-X**는 로봇과 측정기, 모션 장치와 제어기를 한 화면에 모아 **셀 하나를 구성하고 같은 화면에서 운영하는** 플랫폼입니다. 장치마다 따로 쓰던 프로그램을 옮겨 다니지 않고, 3D 화면에서 셀을 구성하고 시퀀스를 작성해 시뮬레이션으로 검증한 뒤 같은 화면에서 실행합니다.

가공 · 측정 · 운반이 한 사이클 안에 들어갑니다.

**VURT-X의 6가지 핵심 기능**

- **경로 구성 및 즉시 실행** — 형상에서 생성한 측정 경로를 가져오거나 화면에서 자세를 지정해 직접 구성하고, 코드를 만들어 올리는 과정 없이 바로 실행합니다
- **실시간 디지털 트윈** — 로봇만이 아니라 장비 · 센서 · 카메라의 상태와 결과까지 현장을 실시간으로 보여 줍니다
- **통합 작업 환경** — 오브젝트 등록부터 씬 구성, 시퀀스 작성, 시뮬레이션, 제어까지 한 프로그램에서
- **단위 동작 조합** — 장비가 제공하는 단위 동작을 순서 · 조건으로 조합해 셀 하나로 운영합니다. 가공 · 측정 · 운반이 한 사이클 안에 들어가고, 제조사가 달라도 조합하는 방식은 같습니다
- **동시 작업 · 합류** — 한 구간을 갈래로 나누어 장비마다 동시에 수행하고, 모든 갈래가 끝난 뒤 다음으로 넘어갑니다
- **로봇 정확도 보정** (Option) — 셀 구성 시 기준 원점과 평면을 설정하고, 로봇마다 다른 기구 보정값을 경로 계산에 반영합니다. 적용 범위는 문의해 주십시오

---

## 제어 층에서 어디에 서는가

VURT-X는 **장비 제어기를 대신하지 않습니다**. 제어기가 맡은 단위 동작과 실시간 보간, 인터록과 안전은 그대로 둡니다.

<img src="/assets/images/gen/ko/services/vurtx-control-layers.svg" alt="제어 층에서 VURT-X 의 자리" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

제어기를 갖춘 장치는 그 제어기의 단위 동작을 시퀀스 한 스텝으로 호출합니다. 제어기가 따로 없는 장치는 VURT-X가 직접 제어합니다. 한 셀 안에서 두 방식이 함께 쓰입니다.

---

## 셀을 이루는 장치

- **다축 로봇** — 작업좌표 · 관절 모션, 컨트롤러 프로그램 호출
- **운반 로봇** — 자재 이송과 로딩 · 언로딩
- **3D 측정기 · 레이저** — 측정 자세로 이동해 형상을 취득
- **스테이지 · 모션 장치** — 위치와 속도 제어
- **장비 카메라** — 정렬과 확인
- **엔드이펙터 · 부가 장치** — 공구 · 그리퍼 · 신호 입출력
- **범용 연동** — 위 종류에 들어맞지 않는 장치

장치가 바뀌어도 **현장에서 확인하는 화면과 조작 방식은 같습니다**. 축 이름과 부호, 동작 한계처럼 기종마다 다른 부분은 제품이 흡수합니다.

---

## 적용 분야

- **가공 · 후처리** — 디버링 · 연마 · 도포처럼 경로를 따라가는 작업
- **측정 · 검사** — 측정 자세로 이동하며 형상을 취득하는 작업
- **물류 · 핸들링** — 픽앤플레이스 · 포장 · 라벨링 · 운반
- **다품종 소량** — 품종이 자주 바뀌어 경로를 자주 새로 생성하는 생산

---

## 장비 제조사에게

새 장비를 개발할 때마다 운영 소프트웨어를 처음부터 다시 개발하지 않습니다.

- **자리가 이미 있습니다** — 로봇 · 운반 · 측정 · 모션 · 신호 · 범용 연동까지 장치 종류별 자리가 제품 안에 나뉘어 있고, 종류마다 주고받는 명령 규약이 정해져 있습니다.
- **추가하는 것은 연동부입니다** — 새 장비를 추가할 때 개발하는 것은 그 장비의 연동부 하나입니다. 같은 종류의 기존 장비를 기준으로 삼습니다.
- **나머지는 그대로 사용합니다** — 화면과 시퀀스 작성, 시뮬레이션, 운영과 이력이 모두 갖추어져 있습니다.

공수가 제어 연동 한 곳에 모입니다.

---

## 전후 공정과 연결됩니다

- **[ViaLoom](/services/vialoom/)** — 형상에서 생성한 측정 경로를 불러와 시퀀스 스텝으로 넣습니다.
- **[TSLoom](/services/tsloom/)** — 셀에서 생성한 측정값과 실행 이력을 설비 운영과 성적서로 전달합니다.

소프트웨어를 별도로 구매해 연결하지 않아도 한 흐름으로 이어집니다.
