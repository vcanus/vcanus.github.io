---
layout: post
title: "Process-data resolution and film-thickness prediction — a PECVD synthetic-data study"
date: 2026-12-27T00:00:00+09:00
authors: ["SG Lee"]
categories: ["Product"]
description: "How predictive power changes when only the sampling interval moves — a synthetic-data study modeled on display-panel PECVD"
---

PECVD film thickness is shaped by **nonlinear phenomena that play out in about a second** — arcing, the overlap between gas and RF, pressure hunting. When a system records one instantaneous value per second, such events are **captured or missed depending on where the sample lands.**

This post reports what happens to film-thickness predictive power when **only the sampling interval changes**, in synthetic data modeled on a display-panel PECVD process. The full technical note is embedded below.

> **This is a synthetic-data study.** Process data and film thickness for 1 000 glass substrates were generated with a computational model; these are **not measurements from a real process.** What the note sets out to show is not the performance of any particular system but a principle: the finer the data resolution, the more of the variation process data can explain.

---

## Results at a glance

| Sampling interval | R² | Error (RMSE) |
|---|---|---|
| 0.1 s — EDA class | **0.76** | 49 % of thickness σ |
| 0.25 s — tool controller class | 0.74 | 51 % of σ |
| 1 s instantaneous — FDC class | 0.58 | 64 % of σ · **error up 31 %** |
| 1 s · with dropped samples | 0.44 | 75 % of σ · **error up 52 %** |

Figures are for a 300-glass test set. Because the simulation includes **variation that leaves no trace in the process data** — incoming glass differences, measurement error, equipment state — the ceiling on R² is about 0.9. So 0.76 sits close to that ceiling, and 0.44 misses half of what could be explained.

The gap comes from the **record**, not the model. Arcs that cross the threshold go unrecorded about two times in three at 1 s, and pressure hunting appears as an oscillation at the wrong period. When two glasses in the same state are logged differently depending on sample timing, that difference stays as variation the 1 s data cannot explain.

## The full note

The note below compares waveforms for three phenomena — arcing, gas–RF overlap, pressure hunting — and sets out the study design, the simulation assumptions and the limits. **Hover a chart to read values at each instant.**

<div class="report-embed">
<iframe id="pecvd-report" src="/assets/reports/pecvd-resolution-vm.en.html"
        title="Capturing sub-second nonlinear behavior takes process-data resolution"
        loading="lazy" scrolling="no"
        style="width:100%; border:0; display:block; min-height:600px;"></iframe>
</div>

<p style="margin-top:.5rem;"><a href="/assets/reports/pecvd-resolution-vm.en.html" target="_blank" rel="noopener">Open the note in a new tab</a></p>

<script>
(function () {
  var f = document.getElementById("pecvd-report");
  if (!f) return;

  // Pass the site's light/dark setting into the iframe.
  // The note follows prefers-color-scheme by default, but its data-theme attribute
  // takes precedence, so the site's data-bs-theme is copied onto that attribute.
  // Setting color-scheme on the iframe does not change the child document's media query.
  function syncTheme() {
    try {
      var dark = document.documentElement.getAttribute("data-bs-theme") === "dark";
      var root = f.contentDocument && f.contentDocument.documentElement;
      if (root) root.setAttribute("data-theme", dark ? "dark" : "light");
    } catch (e) { /* cross-origin: leave the note's own behavior alone */ }
  }

  // Grow to the content height so no second scrollbar appears.
  function fit() {
    try {
      var d = f.contentDocument;
      if (d && d.documentElement) f.style.height = d.documentElement.scrollHeight + "px";
    } catch (e) { /* cross-origin: leave it */ }
  }

  f.addEventListener("load", function () {
    syncTheme();
    fit();
    setTimeout(fit, 400);   // once more after the charts draw
  });

  new MutationObserver(function () { syncTheme(); setTimeout(fit, 100); })
    .observe(document.documentElement, { attributes: true, attributeFilter: ["data-bs-theme"] });

  window.addEventListener("resize", fit);
  syncTheme();
})();
</script>

---

## What this means for TSLoom

An existing FDC system typically collects instantaneous values at about a 1 s period and manages the process around step summary values. In TSLoom the proposal is to connect to **high-resolution sources such as the tool controller or EDA (Interface A)**, keep the raw traces, and build step alignment, physics-based feature generation and prediction **as a single workflow** on top of them.

The product itself is described on the [TSLoom product page](/services/tsloom/).
