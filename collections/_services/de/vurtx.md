---
lang: de
title: "VURT-X"
description: "VCANUS Plattform für den Fertigungszellenbetrieb"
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
  sub_heading: "Plattform für den Fertigungszellenbetrieb"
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
      - text: "Jetzt kaufen"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "primary"
---
## VURT-X — Plattform für den Fertigungszellenbetrieb

**VURT-X** führt Roboter, Messgeräte, Bewegungsachsen und Steuerungen auf einem Bildschirm zusammen, sodass eine Zelle **zusammengestellt und anschließend am selben Ort betrieben** wird. Statt zwischen einem eigenen Programm je Gerät zu wechseln, bauen Sie die Zelle in 3D auf, schreiben die Sequenz, prüfen sie in der Simulation und führen sie vom selben Bildschirm aus.

Bearbeitung, Messung und Handhabung finden in einem Zyklus Platz.

**Die sechs Kernfunktionen von VURT-X**

- **Bahnaufbau und sofortige Ausführung** — eine aus der Geometrie erzeugte Bahn wird übernommen oder am Bildschirm über Posen selbst aufgebaut und ausgeführt, ohne zuvor Code zu erzeugen und zu übertragen
- **Digitaler Zwilling in Echtzeit** — nicht nur Roboter: Zustand und Messwerte von Geräten, Sensoren und Kameras zeigen die Anlage in Echtzeit
- **Integrierte Arbeitsumgebung** — von der Objektregistrierung über den Szenenaufbau, das Erstellen der Sequenz und die Simulation bis zur Steuerung in einem Programm
- **Zusammensetzbare Einzelbewegungen** — die Einzelbewegungen, die jede Maschine bereitstellt, werden nach Reihenfolge und Bedingungen zu einer Sequenz zusammengesetzt, sodass Bearbeiten, Messen und Handhaben im selben Zyklus liegen; die Art des Zusammensetzens bleibt herstellerunabhängig dieselbe
- **Parallele Zweige mit Zusammenführung** — ein Abschnitt teilt sich in Zweige, die gleichzeitig auf ihren eigenen Geräten ablaufen; erst wenn alle Zweige fertig sind, geht es weiter
- **Kalibrierte Robotergenauigkeit** (Option) — beim Aufbau der Zelle werden Ursprung und Bezugsebene eingemessen, und die von Roboter zu Roboter unterschiedlichen mechanischen Korrekturwerte fließen in die Bahnberechnung ein. Zum Umfang im konkreten Fall sprechen Sie uns bitte an

---

## Wo VURT-X in der Steuerungsebene steht

VURT-X **ersetzt die Maschinensteuerung nicht**. Einzelbewegungen, Echtzeitinterpolation, Verriegelungen und Sicherheit bleiben dort, wo sie sind.

<img src="/assets/images/gen/de/services/vurtx-control-layers.svg" alt="Wo VURT-X in der Steuerungsebene steht" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

Ein Gerät mit eigener Steuerung wird angesprochen, indem deren Einzelbewegungen als ein Sequenzschritt aufgerufen werden. Ein Gerät ohne eigene Steuerung wird von VURT-X direkt gesteuert. Beide Wege stehen in derselben Zelle nebeneinander.

---

## Geräte, aus denen eine Zelle besteht

- **Knickarmroboter** — Bahn- und Achsbewegung, Aufruf von Steuerungsprogrammen
- **Transportroboter** — Materialtransport, Be- und Entladen
- **3D-Messgeräte und Lasergeräte** — Anfahren von Messposen zur Formerfassung
- **Achsen und Bewegungsgeräte** — Positions- und Geschwindigkeitsregelung
- **Maschinenkameras** — Ausrichtung und Prüfung
- **Endeffektoren und Zusatzgeräte** — Werkzeuge, Greifer, Signalein- und -ausgänge
- **Allgemeine Anbindung** — Geräte, die in keine der genannten Kategorien fallen

Wechselt ein Gerät, **bleiben der Bildschirm und die Bedienschritte in der Anlage gleich**. Was sich zwischen Fabrikaten unterscheidet — Achsbezeichnungen, Vorzeichen, Bewegungsgrenzen —, nimmt das Produkt auf.

---

## Anwendungsfelder

- **Bearbeitung und Nachbearbeitung** — Entgraten, Polieren, Auftragen und andere bahngeführte Arbeiten
- **Messung und Prüfung** — Anfahren von Messposen zur Formerfassung
- **Logistik und Handhabung** — Pick-and-place, Verpacken, Etikettieren, Transport
- **Hohe Variantenvielfalt, kleine Losgrößen** — Fertigung, in der das Teil häufig wechselt und Bahnen oft neu entstehen

---

## Für den Maschinenbau

Für jede neue Maschine muss die Betriebssoftware nicht von Grund auf neu entstehen.

- **Der Platz ist bereits vorhanden** — Roboter, Transport, Messtechnik, Bewegung, Signale und allgemeine Anbindung haben im Produkt jeweils ihren eigenen Platz, und je Kategorie ist festgelegt, welche Befehle ausgetauscht werden.
- **Hinzu kommt die Anbindung** — eine neue Maschine aufzunehmen bedeutet, eine Anbindung für sie zu schreiben, nach dem Vorbild einer vorhandenen Maschine derselben Kategorie.
- **Der Rest folgt** — Bildschirme, Sequenzerstellung, Simulation, Betrieb und Historie werden unverändert genutzt.

Der Aufwand sammelt sich an einer Stelle: in der Steuerungsanbindung.

---

## Anschluss nach vorn und nach hinten

- **[ViaLoom](/services/vialoom/)** — aus der Geometrie erzeugte Bearbeitungs- und Messbahnen werden so ausgeführt, wie sie ankommen.
- **[TSLoom](/services/tsloom/)** — Messwerte und Ausführungshistorie der Zelle gehen in den Anlagenbetrieb und in Prüfberichte über.

Die Kette hält, ohne dass Software einzeln gekauft und verbunden werden muss.
