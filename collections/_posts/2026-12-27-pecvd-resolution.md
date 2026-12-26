---
layout: post
published: false        # 대외 공개 전 — 게시 여부는 확인 후 결정(2026-12-27)
title: "공정 데이터 분해능과 막두께 예측 — PECVD 합성 데이터 시험"
date: 2026-12-27T00:00:00+09:00
authors: ["SG Lee"]
categories: ["Product"]
description: "같은 공정에서 표본 간격만 바꾸면 예측 설명력이 어떻게 달라지는가 — 디스플레이 패널 PECVD 를 모사한 합성 데이터 시험"
---

PECVD 막두께는 아크, 가스와 RF 의 겹침 시간, 압력 헌팅처럼 **1 초 안팎에서 일어나는 비선형 현상**의 영향을 받습니다. 1 초마다 순간값 하나를 기록하는 방식에서는 이런 현상이 표본 시각에 따라 **기록되기도 하고 누락되기도 합니다.**

이 글은 디스플레이 패널 PECVD 공정을 모사한 합성 데이터에서 **표본 간격만 달리하여** 막두께 예측 설명력이 어떻게 변하는지 시험한 결과입니다. 아래에 기술 자료 전문을 싣습니다.

> **합성 데이터 시험입니다.** 글라스 1 000 장의 공정 데이터와 막두께를 계산 모형으로 생성했으며, **실제 공정 측정값이 아닙니다.** 이 자료가 보이려는 것은 특정 시스템의 성능이 아니라 「데이터 분해능이 높을수록 공정 데이터로 설명할 수 있는 변동이 커진다」는 원리입니다.

---

## 결과 요약

| 표본 간격 | R² | 오차(RMSE) |
|---|---|---|
| 0.1 초 — EDA 수준 | **0.76** | 막두께 σ 의 49 % |
| 0.25 초 — 장비 제어기 수준 | 0.74 | σ 의 51 % |
| 1 초 순간값 — FDC 수준 | 0.58 | σ 의 64 % · **오차 31 % 증가** |
| 1 초 · 표본 누락 포함 | 0.44 | σ 의 75 % · **오차 52 % 증가** |

시험셋 300 장 기준입니다. 모사에 **공정 데이터에 남지 않는 변동**(유입 글라스 차이, 측정 오차, 장비 상태 변화)을 포함했으므로 R² 의 상한은 약 0.9 입니다. 즉 0.76 은 상한에 가까운 값이고, 0.44 는 설명 가능한 변동의 절반을 놓친 값입니다.

차이가 나는 까닭은 모델이 아니라 **기록**에 있습니다. 문턱을 넘는 아크는 1 초 기록에서 세 번 중 두 번이 남지 않고, 압력 헌팅은 다른 주기의 진동으로 나타납니다. 같은 상태의 글라스가 표본 시각에 따라 다르게 기록되면, 그만큼은 1 초 데이터로 설명할 수 없는 변동으로 남습니다.

## 전문

아래 자료에는 현상별 사례 셋(아크 · 가스와 RF 의 겹침 · 압력 헌팅)의 파형 비교, 시험 설계, 모사 가정과 한계가 들어 있습니다. **차트에 마우스를 올리면 시각별 값을 볼 수 있습니다.**

<div class="report-embed">
<iframe id="pecvd-report" src="/assets/reports/pecvd-resolution-vm.html"
        title="짧은 시간의 비선형 현상을 포착하려면 데이터 분해능이 필요합니다"
        loading="lazy" scrolling="no"
        style="width:100%; border:0; display:block; min-height:600px;"></iframe>
</div>

<p style="margin-top:.5rem;"><a href="/assets/reports/pecvd-resolution-vm.html" target="_blank" rel="noopener">자료를 새 탭에서 열기</a></p>

<script>
(function () {
  var f = document.getElementById("pecvd-report");
  if (!f) return;

  // 사이트의 밝게·어둡게 설정을 iframe 안으로 넘긴다.
  // 자료는 기본적으로 OS 설정(prefers-color-scheme)을 따르지만 data-theme 속성이
  // 그보다 우선하므로, 사이트의 data-bs-theme 를 그 속성으로 옮겨 준다.
  // iframe 의 color-scheme 으로는 자식 문서의 미디어 쿼리가 바뀌지 않는다.
  function syncTheme() {
    try {
      var dark = document.documentElement.getAttribute("data-bs-theme") === "dark";
      var root = f.contentDocument && f.contentDocument.documentElement;
      if (root) root.setAttribute("data-theme", dark ? "dark" : "light");
    } catch (e) { /* 같은 출처가 아니면 자료의 기본 동작에 맡긴다 */ }
  }

  // 내용 높이에 맞춰 늘린다 — 스크롤이 두 겹으로 생기지 않게.
  function fit() {
    try {
      var d = f.contentDocument;
      if (d && d.documentElement) f.style.height = d.documentElement.scrollHeight + "px";
    } catch (e) { /* 같은 출처가 아니면 그대로 둔다 */ }
  }

  f.addEventListener("load", function () {
    syncTheme();
    fit();
    setTimeout(fit, 400);   // 차트가 그려진 뒤 한 번 더
  });

  new MutationObserver(function () { syncTheme(); setTimeout(fit, 100); })
    .observe(document.documentElement, { attributes: true, attributeFilter: ["data-bs-theme"] });

  window.addEventListener("resize", fit);
  syncTheme();
})();
</script>

---

## TSLoom 에서는

기존 FDC 는 대개 1 초 안팎의 주기로 순간값을 수집하고 스텝 요약값을 중심으로 관리합니다. TSLoom 에서는 장비 제어기나 **EDA(Interface A) 같은 고해상도 데이터 원천**과 연동해 원형 trace 를 보관하고, 그 위에서 스텝 정렬 · 공정 원리 특징 생성 · 예측을 **하나의 워크플로우로** 구성하는 방안을 제안합니다.

제품 소개는 [TSLoom 제품 페이지](/services/tsloom/)에 있습니다.
