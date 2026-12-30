---
lang: ko
title: "VURT-X"
description: "VCANUS 제조 셀 통합 제어 플랫폼"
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
  sub_heading: "제조 셀 통합 제어 플랫폼"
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
## VURT-X — 제조 셀 통합 제어 플랫폼

**VURT-X**는 로봇과 측정기, 모션 장치를 3D 화면에서 **직접 제어하는** 플랫폼입니다. **로봇 한 대로도 씁니다** — 경로를 구성해 바로 실행하고, 자세와 상태를 화면에서 확인합니다. 장치가 늘어나면 같은 화면에서 한 셀로 묶어 순서와 조건을 함께 관리합니다.

장치마다 따로 쓰던 프로그램을 옮겨 다니지 않습니다. 시퀀스를 작성해 시뮬레이션으로 검증한 뒤 같은 화면에서 실행합니다.

가공 · 측정 · 운반이 한 사이클 안에 들어갑니다.

<img src="/assets/images/gen/services/vurtx-screen.webp" alt="VURT-X 화면 — 로봇 11대 셀의 3D 뷰와 시퀀스." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## 현장에서 반복되는 일

셀을 사용하는 곳과 구축하는 곳에서 같은 일이 반복됩니다.

- **준비에 쓰이는 시간** — 도면에 이미 있는 위치까지 품종이 바뀔 때마다 다시 교시합니다. 미세 조정에 쓸 시간이 줄어듭니다.
- **나뉘어 있는 도구** — 경로를 생성하는 곳, 로봇을 운전하는 곳, 측정값을 정리하는 곳이 서로 다른 프로그램입니다.
- **보이지 않는 현황** — 현장에 가야 설비가 어떤 자세로 무엇을 하고 있는지 확인할 수 있습니다.

품종이 바뀌면 경로를 다시 생성하고, 장비를 새로 개발하면 운영 소프트웨어를 다시 개발합니다. 동일 작업을 반복 수행하는 라인이라도 시간이 지나면서 정확도가 저하될 수 있어 보정이 필요합니다.

---

## VURT-X의 6가지 핵심 기능

- **경로 구성 · 장치 직접 제어** — 형상에서 생성한 측정 경로를 가져오거나 화면에서 자세를 지정해 직접 구성하고, 코드를 만들어 올리는 과정 없이 바로 실행합니다. 여러 이동을 하나의 경로로 묶어 멈추지 않고 이어 갈 수 있습니다
- **실시간 디지털 트윈** — 로봇만이 아니라 장비 · 센서 · 카메라의 상태와 결과까지 현장을 실시간으로 보여 줍니다
- **통합 작업 환경** — 3D 모델 등록부터 씬 구성, 시퀀스 작성, 시뮬레이션, 운영까지 한 프로그램에서
- **단위 동작 조합** — 장비가 제공하는 단위 동작을 순서 · 조건으로 조합해 셀 하나로 운영합니다. 가공 · 측정 · 운반이 한 사이클 안에 들어가고, 제조사가 달라도 조합하는 방식은 같습니다
- **동시 작업 · 합류** — 한 구간을 갈래로 나누어 장비마다 동시에 수행하고, 모든 갈래가 끝난 뒤 다음으로 넘어갑니다
- **로봇 정확도 보정** (Option) — 셀 구성 시 기준 원점과 평면을 설정하고, 로봇마다 다른 기구 보정값을 경로 계산에 반영합니다. 적용 범위는 문의해 주십시오

<img src="/assets/images/gen/ko/services/vurtx-workspace-flow.svg" alt="등록부터 운영까지 한 프로그램 안에서 — 셀 구성, 시퀀스 작성, 시뮬레이션 검증, 운영 네 단계." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## 경로를 구성하고 로봇을 직접 움직입니다

VURT-X는 **로봇에 자세와 경로를 직접 보냅니다**. 역기구학을 계산해 로봇 제어기로 보냅니다. 코드를 만들어 올리는 과정이 없습니다. 제어기가 맡은 단위 동작의 실시간 보간과 인터록, 안전은 그대로 둡니다.

<img src="/assets/images/gen/services/vurtx-robot-control.webp" alt="VURT-X 컨트롤 패널 — 관절 각도와 XYZ 좌표를 입력해 자세를 지정합니다." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**연속 경로 모션** — 여러 이동을 하나의 경로로 묶어, 점과 점 사이에서 멈추지 않고 이어 갑니다. 경로를 일정하게 따라가야 하는 구간에 씁니다. 지원 범위는 로봇 기종에 따라 다릅니다.

자체 프로그램을 가진 가공기와 측정기는 그 프로그램을 시퀀스 한 스텝으로 호출하고, 제어기가 없는 클램프 · 지그는 VURT-X가 직접 제어합니다. 한 셀 안에서 세 방식이 함께 쓰입니다.

<img src="/assets/images/gen/ko/services/vurtx-control-layers.svg" alt="모듈과 장비에 따라 VURT-X 가 맡는 방식" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## 단위 동작을 조합해 한 사이클로

장비가 제공하는 단위 동작을 순서와 조건으로 조합합니다. 회전, 집기, 클램프 조임, 문 열기, 가공 프로그램 호출, 측정 자세, 스캔까지 **하나의 시퀀스 안에 들어갑니다**. 제조사가 달라도 조합하는 방식은 같습니다.

<img src="/assets/images/gen/ko/services/vurtx-unit-actions.svg" alt="단위 동작을 조합해 한 사이클로 — 장비별 단위 동작과 한 시퀀스의 관계." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

- **복합 공정 한 사이클** — 가공 · 측정 · 운반 스텝을 함께 넣습니다. 서로 다른 종류의 작업을 별도로 구성하지 않습니다.
- **I/O 동작도 같은 방식** — PLC 신호로 묶인 클램프 · 척 · 지그 동작을 신호 쓰기 한 스텝으로 넣고, 확인 신호를 기다린 뒤 다음 스텝으로 넘어갑니다. 대기 제한 시간도 함께 지정합니다.
- **동시 작업과 합류** — 한 구간을 여러 갈래로 나누어 갈래마다 담당 장비를 지정하고, 모든 갈래가 끝난 뒤 다음으로 넘어갑니다.

라인을 정지시키지 않고 이동 중인 대상을 추종하며 측정하고 가공하는 기술을 갖추고 있습니다.

<img src="/assets/images/gen/services/vurtx-sequence.webp" alt="하나의 시퀀스에 들어간 불량 제거 · 측정 · 디버링 세 구간." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## 모듈과 장비

**모듈** — VURT-X가 자세와 신호를 직접 보내 움직입니다. 모아서 장비 하나가 됩니다.

- **다축 로봇** — 가공 · 측정 · 핸들링 자세로 경로를 따라갑니다
- **스테이지 · 회전축** — 대상물의 자세를 변경합니다
- **그리퍼 · 툴** — 대상물을 쥐고 놓습니다
- **클램프 · 지그** — 신호로 고정하고 풉니다
- **카메라 · 센서** — 정렬과 상태 확인에 함께 사용합니다

**장비** — 자체 제어기와 프로그램을 가집니다. 시퀀스 한 스텝으로 호출합니다.

- **레이저 · 가공 장비** — 제어기의 프로그램을 호출합니다
- **3D 측정기 · 스캐너** — 측정 자세를 잡고 측정값을 전송합니다
- **운반 로봇** — 대상물을 셀 안팎으로 운반합니다

장치가 바뀌어도 **현장에서 확인하는 화면과 조작 방식은 같습니다**. 축 이름과 부호, 동작 한계처럼 기종마다 다른 부분은 제품이 흡수합니다. 목록에 없는 종류는 범용 연동으로 연결합니다.

---

## 적용 분야

- **가공 · 후처리** — 디버링 · 연마 · 도포처럼 경로를 따라가는 작업
- **측정 · 검사** — 3D 스캐너를 장착하고 측정 자세로 이동하는 작업
- **물류 · 핸들링** — 픽앤플레이스 · 포장 · 라벨링 · 운반
- **다품종 소량** — 품종이 자주 바뀌어 경로를 자주 새로 생성하는 생산

경로도 요구사항도 자주 바뀌는 현장에서 효과가 큽니다.

<img src="/assets/images/gen/services/vurtx-applications.webp" alt="적용 분야 — 디버링 · 연마 경로, 측정, 가공기 2대와 로봇 1대의 작은 셀, 제조사가 다른 로봇 네 대." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**옮기기 어려운 대형 부품은 측정기가 찾아갑니다.** 블레이드나 날개처럼 길고 무거운 대상은 옮기는 대신, 이동 로봇에 측정기를 실어 대상 옆으로 이동하며 구간을 나눠 측정합니다. 정차 위치와 측정 자세를 3D에서 확인합니다.

<img src="/assets/images/gen/services/vurtx-mobile-measurement.webp" alt="풍력 블레이드 옆에서 측정기를 실은 이동 로봇이 구간을 나눠 측정하는 3D 화면" style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## 장비 제조사에게

모듈에서 장비로, 장비에서 셀로 확장됩니다. 장비 한 대에서 멈춰도 됩니다.

- **모듈을 모아 장비를, 장비를 모아 셀을 구성합니다** — 로봇 암과 축, 그리퍼, 센서 같은 모듈을 모아 장비 하나를 구성하고, 장비를 모아 셀을 구성합니다. 장비별 시퀀스를 즉시 검증합니다.
- **장비 한 대에서 멈춰도 됩니다** — 모듈을 등록하면 조작 화면과 시퀀스 편집, 3D 뷰가 바로 갖추어집니다. 장비를 한 대만 제작해 납품하는 경우에도 그대로 씁니다.
- **운영 소프트웨어를 다시 개발하지 않습니다** — 화면과 시퀀스 작성, 시뮬레이션, 운영이 모두 갖추어져 있습니다. 장비마다 처음부터 개발하던 일이 없어집니다.
- **변경에 빠르게 대응합니다** — 고객 요구사항이 변경되면 시퀀스를 수정해 다음 실행부터 반영합니다. 납품 뒤 변경도 같은 방식입니다.

---

## 도입 방식

- **브라우저로 엽니다** — 현장 PC 에 별도 설치가 없습니다. 주소만 알면 사무실에서도 같은 화면을 확인합니다.
- **공장 안에서 운영합니다** — 제품이 공장 안에서 운영됩니다. 측정값과 이력이 공장 밖으로 나가지 않습니다. 장비마다 담당자를 지정할 수 있고, 역할 권한은 네 단계로 나뉩니다.
- **장비 한 대부터** — 로봇 한 대만 등록해도 경로를 구성하고 실행합니다. 장치를 추가하면 같은 화면에서 셀로 묶입니다.

장치 선정과 배치, 3D 모델 등록, 초기 시퀀스 구성까지 함께합니다. 도입 범위와 라이선스는 셀 구성에 따라 상담에서 정합니다.

---

## 전후 공정과 연결됩니다

- **[ViaLoom](/services/vialoom/)** — 형상에서 생성한 측정 경로를 불러와 시퀀스 스텝으로 넣습니다.
- **[TSLoom](/services/tsloom/)** — 측정값을 자동으로 저장하고, 판정과 성적서는 TSLoom 이 맡습니다.

세 제품 모두 비카누스 독자 기술입니다. 세 제품 사이의 연동 프로그램을 별도로 개발하지 않습니다. 설치 · 권한 · 품목 등록 등 초기 설정은 필요합니다.
