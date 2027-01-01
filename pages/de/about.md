---
lang: de
layout: basic
title: "Über uns"
date: 2018-11-28T15:15:34+10:00
header_transparent: false
permalink: "/about/"
description: "Aus Daten werden intelligente Lösungen"
image: "/assets/images/gen/content/content-5.webp"

hero:
  enabled: false
  heading: "Über VCANUS"
  sub_heading: "Aus Daten werden intelligente Lösungen"
  background_image: false
  background_image_blend_mode: false
  full_height_mobile: false
  buttons:
    enabled: false
    list:
      - text: "Jetzt kaufen"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
# 본문 첫 문단을 큰 글씨로
lead_paragraph: true

# 연혁 노선 — 기록은 _data/history.yml
history:
  enabled: true
  heading: "Meilensteine"

# 연혁 아래의 작은 링크 (눈에 띄지 않게 한 줄)
related:
  text: "Grußwort des CEO"
  url: "/team/"

# 끝의 문의 띠 (버튼 글자는 i18n.yml 의 ui.contact)
outro:
  heading: "Vom Konzept bis zur Umsetzung entwickeln wir intelligente Lösungen gemeinsam mit Ihnen."
  button_url: "/contact/"
---

VCANUS entwickelt Produkte, in denen Erfassung, Vorverarbeitung, Beurteilung und Gerätesteuerung als Nodes bereitstehen. Die benötigten Funktionen werden ausgewählt und verbunden und laufen anschließend unverändert im Betrieb; auch bei einer Ausweitung des Umfangs muss die ursprüngliche Konfiguration nicht neu entworfen werden.


## Kernkompetenzen

Unsere Kompetenzen gliedern sich danach, was das jeweilige Produkt verarbeitet.

### 1. Zeitreihen – von der Erfassung bis zur Beurteilung
- **Hochauflösende Datenerfassung und -verarbeitung**: Signale von SPS, CNC, DAQ-Systemen, Robotern und Messgeräten werden ohne Aggregation unverändert übernommen. Ein einzelner Rechner der PC-Klasse verarbeitet und analysiert 32 Kanäle mit 20 kHz in Echtzeit und nimmt 700.000 Punkte pro Sekunde oder mehr auf. ([TSLoom](/services/tsloom/))
- **Prognose und Diagnose**: Anomalien werden erkannt, indem ausschließlich der Normalzustand gelernt wird; bei Prozessen mit verzögerter Messung werden die Ergebnisse vorab prognostiziert. Die Grundlage jeder Beurteilung bleibt dokumentiert.
- **Modellbetrieb**: Die Leistung der eingesetzten Modelle wird fortlaufend bewertet; nur eine Version, die die vergleichende Prüfung bestanden hat, kommt für den Austausch in Betracht.

### 2. Bilder – von der Beurteilung bis zur Interpretation
- **Messung, Ausrichtung und Anomalieerkennung**: Beurteilt wird anhand von Bildern einwandfreier Teile, sodass die Prüfung beginnen kann, bevor Fehlerbeispiele gesammelt wurden. ([DeepVi](/services/deepvi/))
- **Klassifikation, Detektion und Segmentierung**: Modelle werden mit Daten aus dem Betrieb trainiert; die Trainingskonfiguration wird im Workflow geändert, ohne Code anzupassen.
- **Vision-Language-Modelle**: Ohne zusätzliches Training wird ein Bild als Beschreibung übernommen und mit vorab festgelegten Bedingungen abgeglichen.

### 3. Form und Bewegung – von der Messung bis zur Steuerung
- **Bahngenerierung**: Bearbeitungs- und Messbahnen werden aus der Konstruktionsgeometrie erzeugt und vor der Fertigung am Bildschirm geprüft. ([ViaLoom](/services/vialoom/))
- **Formerzeugung und Vergleich**: Aus den gemessenen Punkten wird eine 3D-Form erzeugt und ihre Abweichung von der Konstruktion berechnet.
- **Integrierte Zellensteuerung**: Roboter, Messgeräte und Bewegungseinheiten werden unmittelbar aus der 3D-Ansicht gesteuert; Einzelbewegungen werden zu einer Sequenz zusammengeführt. ([VURT-X](/services/vurtx/))
- **Digitaler Zwilling in Echtzeit**: Der Zustand von Anlagen und Sensoren wird in Echtzeit dargestellt; Sequenzen werden vor der Ausführung per Simulation geprüft.

### 4. Mess- und Prüftechnik
- **3D-Formmessung**: Hochauflösende 3D-Digitalisierung mit optischen Scannern ZEISS ATOS und 3D-Profilsensoren.
- **3D-Verschiebungs- und Dehnungsmessung**: Vollfeldmessung von 3D-Verschiebung und Dehnung mit ZEISS ARAMIS.
- **Formprüfung vor Ort**: Roboter- und AMR-basierte Messung direkt in der Produktion; mittels Daten-Stitching und Registrierung wird die vollständige Form großer Objekte geprüft. (RoboScan)
- **Hochgeschwindigkeits-Bildverarbeitung**: Hochgeschwindigkeits-Bildverarbeitung mit FPGA-basierten Framegrabbern (Gidel).


## Warum VCANUS
- **Vorhandene Funktionen werden kombiniert**: Die Funktionen von der Erfassung bis zur Steuerung liegen als Nodes vor; sie werden ausgewählt und verbunden, nicht neu entwickelt.
- **Die Konfiguration bleibt bei größerem Umfang bestehen**: Ob mit einer einzelnen Anlage begonnen oder auf mehrere Werke erweitert wird – die ursprüngliche Konfiguration wird nicht neu entworfen.
- **KI ist optional**: Der Betrieb ist allein mit Regeln möglich; KI kann dort ergänzt werden, wo sie benötigt wird.
- **Menschen entscheiden, die Grundlage wird dokumentiert**: Die angewandten Kriterien, die Werte zu diesem Zeitpunkt und der Verlauf der Maßnahmen bleiben gemeinsam erhalten.
- **Wir ergänzen das Bestehende**: Unsere Produkte werden bidirektional mit bereits betriebenen Systemen verbunden und erweitern deren Funktionen.
- **Bewährte Expertise**: Unsere Produkte sind in Fertigung, Robotik und Industrieautomation im Einsatz und in Betrieb.


## Produkte

Jedes der vier Produkte kann einzeln oder gemeinsam mit den anderen eingesetzt werden.

| Produkt | Beschreibung | Gegenstand |
|---|---|---|
| [TSLoom](/services/tsloom/) | Industrielle Workflow-Plattform | Zeitreihen – Anlagensignale und Prozessdaten |
| [DeepVi](/services/deepvi/) | Industrielle Vision-Plattform | Bilder – Messung, Prüfung, Interpretation |
| [VURT-X](/services/vurtx/) | Plattform zur integrierten Steuerung von Fertigungszellen | Bewegung – Roboter, Messgeräte, Bewegungseinheiten |
| [ViaLoom](/services/vialoom/) | Integrierte CAM-Plattform für Bearbeitung und Messung | Form – Bearbeitungs- und Messbahnen |


## Über die Fertigung hinaus

Der Aufbau der Produkte ist nicht an eine bestimmte Branche gebunden. Er wird in den folgenden Bereichen in gleicher Weise angewendet.
- **Luftfahrt- und Flugdaten**: Anhand öffentlicher Flugdaten haben wir ein Beispiel aufgebaut, das Flugzeugpositionen in Echtzeit empfängt und Routenabweichungen sowie auffällige Zustände diagnostiziert.
- **Sicherheits- und Schutzüberwachung**: Bedingungen wie fehlende Schutzausrüstung, unbefugtes Betreten und Verweilen werden anhand von Videobildern beurteilt und dokumentiert; derselbe Aufbau dient der Sicherheitsüberwachung.
- **Medizinische Bildgebung**: Detektion, Klassifikation und Segmentierung werden auf die Analyse medizinischer Bilder angewendet.
