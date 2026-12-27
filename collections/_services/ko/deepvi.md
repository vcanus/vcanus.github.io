---
lang: ko
title: "DeepVi"
description: "산업용 비전 플랫폼 — 판정에서 해석까지"
date: 2019-10-03
weight: 2
header_transparent: false
fa_icon: false
icon: "assets/images/icons/deepvi-icon.svg"
thumbnail: "/assets/images/gen/services/deepvi-thumb.webp"
image: "/assets/images/gen/services/deepvi-hero.webp"

hero:
  enabled: true
  heading: "DeepVi"
  sub_heading: "판정에서 해석까지 — 계측과 AI 를 함께 다루는 산업용 비전 플랫폼"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false # "overlay", "multiply", "screen"
  background_image: "/assets/images/gen/services/deepvi-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: true
    list:
      - text: "DeepVi 베타 시작하기"
        url: "https://www.deepvi.app/?utm_source=vcanus_home&utm_medium=product_hero"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "light"
---

**DeepVi** 는 카메라 영상 수집부터 판정까지를 현장에서 **바로 시작하는** 플랫폼입니다. 분류 · 검출 · 분할은 **기본 학습 구성이 준비되어 있어** 데이터를 넣고 시작하면 되고, 치수를 재는 계측도 같은 화면 안에 있습니다. **판정에서 멈추지 않습니다** — 보이는 것을 속성으로 풀어 조건과 대조하는 해석까지 같은 플랫폼 안에 있습니다. 이미지 수집부터 모델 유지까지 여섯 단계가 한 제품 안에서 이어집니다.

<img src="/assets/images/gen/ko/services/deepvi-overview.svg" alt="DeepVi 전체 구조 — 영상을 분석하는 세 가지 방법, 여섯 단계, 모델 유지" style="display:block; width:100%; height:auto; max-width:1100px; margin:1.5rem auto; border-radius:10px;">

## 현장의 문제

- **사람** — 검사 기준을 가장 잘 아는 사람은 현장에 있는데, 모델은 외부에 맡기게 됩니다.
- **데이터** — 학습을 시작하려면 불량 샘플이 필요합니다. 불량은 드물고, 새 품목에는 쌓인 것이 없습니다.
- **시간** — 설비와 품목이 바뀌면 정확도가 떨어집니다. 다시 학습할 시점을 알기 어렵습니다.
- **따로 놓인 계측** — 계측 장비와 AI 검사가 별개라 결과를 사람이 맞춰 봐야 합니다.

## 영상을 분석하는 세 가지 방법

**무엇에 기대어 판정하느냐**가 다릅니다 — 참조 영상이냐, 학습한 모델이냐, 시각 언어 모델이냐. 셋을 모두 갖추고 **제품과 공정에 맞게 선택해 조합합니다.**

### 1. 참조 영상 기반 — 정상품 영상이 곧 기준입니다

기준이 되는 **정상품 영상**과 비교해 판정합니다. **계측 · 정렬 · 이상 탐지**가 여기 속합니다.

- **카메라 보정** — 보정판 촬영 → 사양 입력 → 품질 검사 → 보정값. 픽셀이 실제 치수가 됩니다. 품질 검사를 통과해야 쓸 수 있습니다. 버전으로 두고 현장용 하나를 지정
- **정렬(Align)** — 기준 표식으로 위치 · 회전 보정. **얼마나 틀어졌는지를 수치로** 내고, 시험 이미지 전부가 기준을 넘겨야 통과. 글자 · 반사처럼 정렬에 방해되는 곳은 제외 영역으로 지정
- **검사 도구** — 거리 · 각도 · 반지름 · 템플릿 영역 측정 → 공칭값과 상하한으로 OK/NG. 공칭값은 기준 이미지에서 가져오거나 직접 입력
- **코드 판독** — DataMatrix · QR · 바코드를 같은 자리에서
- **레시피** — 측정 구성을 버전으로 관리. 사전 검증을 전수 통과해야 검증된 레시피

- **이상 탐지** — **정상 이미지만으로 시작합니다.** 불량 샘플 수집 불필요
- **면적 기준 판정** — 결함의 면적과 위치를 모아 허용 면적 대비 비율로 판정. 계측과 같은 공차 개념
- **정렬과 함께** — 한 워크플로우 안에서 위치를 먼저 맞추고 이상을 찾으므로, 대상이 틀어져도 같은 기준
<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-inspection.jpg" alt="검사 레시피 — 측정 항목마다 공칭값과 공차를 두고 OK/NG 를 판정합니다" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-anomaly.jpg" alt="이상 탐지 — 허용 면적 기준으로 전수 판정" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 2. 학습 모델 기반 — 현장 데이터로 학습시킵니다

현장 데이터로 **모델을 학습시켜** 판정합니다. **분류 · 검출 · 분할**이 여기 속합니다.

- **바로 시작하고, 바꿔 가며 씁니다** — 분류 · 검출 · 분할은 **기본 학습 구성이 준비되어 있습니다.** 데이터셋을 고르면 그대로 시작하고, 에폭 · 배치 크기 · 학습률 · 조기 종료 같은 설정은 화면에서 조정합니다. 구성 자체도 **코드를 고치지 않고 워크플로우에서** 노드를 더하거나 바꿔 다르게 구성합니다.

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-training.jpg" alt="학습 — 기본 구성 위에서 에폭 · 배치 크기 · 학습률 · 조기 종료를 화면에서 조정합니다" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-models.jpg" alt="모델 관리 — 학습한 모델이 버전과 데이터셋, 상태와 함께 목록으로 쌓입니다." style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>
- **분류 · 검출 · 분할** — 무엇인지 가려내고, 어디에 있는지 찾고, 경계까지 추출합니다. 용도에 맞는 모델 계열 제공, 계열은 계속 추가

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-detection.jpg" alt="검출 — 카메라 영상에서 대상을 찾아내고 전처리 · 추론 · 후처리 시간을 함께 남깁니다" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-segmentation.jpg" alt="분할 — 결함의 경계를 추출하고 신뢰도와 처리 시간을 함께 남깁니다" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 3. 시각 언어 모델 기반 — 서술한 조건과 대조해 결론까지 냅니다

학습하지 않고 **시각 언어 모델(VLM)** 을 불러 씁니다 — 2번의 모델은 현장 데이터로 가르쳐 쓰지만, 시각 언어 모델은 **가르치지 않고 그대로** 씁니다. 보이는 것을 서술로 받아 **적어 둔 조건**과 대조합니다.

- **속성으로 풀어냅니다** — 시각 언어 모델이 이미지를 읽어 **부위별 상태**로 나눕니다. 사람이라면 머리 · 안경 · 상의 · 하의 · 신발 · 소지품
- **현장에 둘 수 있습니다** — 사내 서버에 둘지 **외부 서비스**를 쓸지 배포 때 정합니다. 사내에 두면 영상이 공장 밖으로 나가지 않습니다.
- **검사를 늦추지 않습니다** — 해석은 검사와 따로 처리되어 검사 흐름을 막지 않습니다.
- **없음을 조건으로** — 「안전모를 쓰지 않은 사람」처럼 **미착용을 그대로 조건**으로 지정. 있어야 함 · 없어야 함 · 생김새 세 가지
- **개정 이력** — 조건을 저장하고 이력 관리. 조건이 바뀌면 곧 다시 대조

<img src="/assets/images/gen/ko/services/deepvi-interpretation.svg" alt="시각 언어 모델 기반 분석 — 대상을 찾아 이어 보고, 대표 장면을 골라 속성으로 풀어낸 뒤 서술한 조건과 대조합니다." style="display:block; width:100%; height:auto; max-width:980px; margin:1.5rem auto;">

> **역할 분담** — 기준 영상으로 되는 일에 모델을 쓰지 않고, 모델이 할 일을 서술에 맡기지 않습니다. 알려진 치수는 계측이 보증하고, 알려지지 않은 외관은 이상 탐지가 덮고, 말로만 적어 둔 조건은 시각 언어 모델이 받습니다. 하나로 다 하려 하지 않고 **맞는 방법을 선택해** 적용합니다.

## 여섯 단계가 하나의 고리로 이어집니다

| 단계 | 하는 일 |
|---|---|
| 데이터 저장소 | 웹에서 대량 업로드 · 폴더 관리. 데이터셋은 원본을 참조하므로 늘어나도 용량은 그대로 |
| 데이터셋 | 분류 · 검출 · 분할 라벨링을 한 도구에서. AI 보조 분할 · 자동 라벨링, 표준 포맷 주고받기 |
| 학습 | 노드별 실행 · 일시정지 · 재개, 파라미터 조정. 손실 그래프와 평가 지표를 한 화면에서 |
| 정렬 · 검사 | 위 1번의 계측 판정 구성 |
| 추론 | 카메라 스트림 또는 파일로 판정. 결과 · 좌표 · 시각 · 처리 시간을 남겨 이력 조회 |
| 리뷰 | 결과 검토 · 재라벨링. 승인 · 사유를 남긴 거부 · 폐기가 이력으로 |

- 리뷰에서 고친 데이터는 데이터셋에 다시 쌓여 다음 학습에 사용됩니다 — **오검출이 더 나은 학습 데이터가 되는 고리**
- 판정 결과(OK/NG · 클래스 · 좌표 · 이상 점수)를 조건으로 **설비 제어 · 데이터 기록 · 알림**을 워크플로우에서 실행

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-labeling.jpg" alt="데이터셋 — 분류 · 검출 · 분할 라벨링을 한 도구에서. 경계를 이루는 점까지 직접 다듬습니다" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-review.jpg" alt="리뷰 — 판정 결과를 검토해 승인 · 거부. 고친 것이 다음 학습 데이터가 됩니다" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

## 모델이 스스로 성능을 유지합니다

- **채점** — 리뷰한 결과로 운영 중인 모델을 계속 채점. 재현율 · 정밀도를 **클래스별로** 보므로, 전체는 괜찮은데 특정 불량만 놓치는 상황도 드러납니다.
- **자동 재학습** — 정해 둔 기준 아래 구간이 이어지면 자동 시작
- **후보 비교** — 결과는 바로 투입되지 않고 후보가 됩니다. 기존 모델과 **같은 이미지로 비교**해 더 나을 때만 승격
- **되돌림 감시** — 승격 뒤에도 감시. 성능이 떨어지면 이전 모델로 되돌립니다.
- **이력** — 모든 전환을 시각 · 사건 · 결과 · 사유와 함께 기록
- **수동 전환** — 자동 승격과 재학습을 각각 정지 가능. 승인을 거쳐 올리는 방식도 지원

<img src="/assets/images/gen/services/deepvi-monitoring.jpg" alt="모델 모니터링 — 세대가 바뀌며 재현율이 회복되고, 승격과 재학습이 이력으로 남습니다" style="display:block; width:100%; height:auto; max-width:760px; margin:1.5rem auto; border-radius:8px;">

## 시스템 구성 · 운영

- **추론은 설비 옆에서, 학습은 중앙에서** — 현장에는 판정만 두고 학습 · 모델 관리는 서버에서
- **온프레미스 · 클라우드 · 폐쇄망** — 전부 사내에 설치해 영상이 공장 밖으로 나가지 않게 구성
- **역할별 권한 · 이력** — 화면 권한을 역할로 나누고 승인 · 거부 · 모델 전환을 이력으로
- **NPU 가속** — 추론 전용 엣지 장비에 NPU 를 얹어 같은 장비에서 더 많은 카메라를 처리합니다. 해석에 쓰는 시각 언어 모델은 **여러 NPU 에 나눠 실행해** 응답을 앞당깁니다.
- **함께 쓰는 설비 연동** — 판정 결과를 설비 제어 · 데이터 기록 · 알림으로 바로 연결

## 무엇이 달라지나

| 지금 | DeepVi |
|---|---|
| AI 검사를 하려면 모델을 다룰 사람이 필요합니다 | 기본 학습 구성이 준비되어 있어 데이터를 넣고 시작합니다 |
| 불량 샘플이 쌓여야 학습을 시작합니다 | 정상 이미지만으로 시작합니다 |
| 치수 검사와 AI 검사가 따로 놓여 있습니다 | 한 워크플로우 안에서 함께 판정합니다 |
| 모델이 나빠져도 성능 저하를 파악하기 어렵습니다 | 리뷰한 결과로 운영 중에 계속 채점합니다 |
| 재학습은 사람이 날을 잡아야 합니다 | 기준 아래로 내려가면 자동으로 시작합니다 |
| 모델을 바꾸면 되돌리기 어렵습니다 | 같은 이미지로 비교하고, 나빠지면 되돌립니다 |
| 라벨링 · 학습 · 검사가 도구마다 흩어집니다 | 여섯 단계가 한 제품 안에서 이어집니다 |
| 판정 결과를 사람이 다시 옮깁니다 | 결과가 그대로 설비 제어 · 기록 · 알림이 됩니다 |
| 말로 적어 둔 조건은 사람이 눈으로 확인합니다 | 속성으로 풀어 자동으로 대조합니다 |
| 영상이 외부로 나갑니다 | 현장 서버에 설치해 공장 안에서 끝납니다 |

## 적용 분야

- **반도체 · 디스플레이** — 칩 · 패키지 외관 결함, 본딩 상태, 리드 핀의 치수 · 평탄도, 패널의 점 · 선 결함과 이물
- **전자 조립** — 기판 조립 검사, 커넥터 핀 검사, 납땜 상태
- **기계 · 금속 가공** — 가공물의 형상 · 위치 측정, 조립 상태 확인
- **산업 안전** — 보호 장비 착용 확인, 지정 복장 준수 점검
- **스마트팜 · 물류** — 생육 정량화, 품목 분류, 추적 · 카운팅 · 라인 통과 · 체류 감지

## 함께 쓰는 제품

- **[TSLoom](/services/tsloom/)** — 설비 신호 · 공정 데이터와 영상 판정을 한 워크플로우에. 판정 근거를 공정 맥락과 함께 남깁니다.
- **[VURT-X](/services/vurtx/)** — 검출한 좌표를 로봇 동작으로 연결합니다.

## 다음 단계

가진 이미지로 먼저 확인해 보시는 것을 권합니다.

- **클라우드 베타** — 올려서 라벨링 · 학습 · 판정까지 그대로
- **현장 설치** — 폐쇄망 포함 상담

어떤 설비의 무엇을 보고 싶은지 알려 주시면, 세 가지 방법 중 어느 쪽이 맞는지부터 함께 보겠습니다.
