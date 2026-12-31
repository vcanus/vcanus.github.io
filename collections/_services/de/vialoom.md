---
lang: de
title: "ViaLoom"
description: "VCANUS Integrierte CAM-Plattform für Bearbeitung und Messung"
date: 2026-12-31
weight: 4
header_transparent: false
fa_icon: false
icon: "assets/images/icons/vialoom-icon.svg"
thumbnail: "/assets/images/gen/services/vialoom-thumb.webp"
image: "/assets/images/gen/services/vialoom-hero.webp"

hero:
  enabled: true
  heading: "ViaLoom"
  sub_heading: "Von der Geometrie zur Bahn. Von der Messung zur Geometrie."
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/vialoom-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: false
    list: []
---
## ViaLoom — Integrierte CAM-Plattform für Bearbeitung und Messung

**ViaLoom** erzeugt aus der Konstruktionsgeometrie Bearbeitungsbahnen und Messbahnen und berechnet aus den gemessenen Punkten wieder Geometrie und Abweichung. Das Erzeugen der Bahn und das Messen liegen in einem Programm.

---

## Die Arbeit, die sich immer wiederholt

Die Bearbeitungsbahn entsteht im CAM, die Messung in der Software des Messgeräts, die Roboterbewegung in einem weiteren Programm. Dasselbe Konstruktionsmodell wird dreimal aufbereitet, das Koordinatensystem dreimal ausgerichtet.

Der Vergleich des Messergebnisses mit der Konstruktion erfolgt überwiegend von Hand. Die gemessenen Punkte zu einer Geometrie zusammenzuführen, sie dem Original zu überlagern und zu berechnen, wo und wie weit sie abweicht, wiederholt sich bei jeder Messung.

Ist ein Sensor am Roboter montiert, wird der Aufbau der Bahn schwieriger. Ein Sensor liefert nur innerhalb seines Messbereichs Werte und muss zur Fläche in einer festgelegten Richtung stehen. Welche Flächen in welcher Stellung und wie oft überfahren werden müssen, damit alles erfasst ist, unterscheidet sich von Geometrie zu Geometrie.

Und bevor tatsächlich bearbeitet oder gemessen wird, lässt sich kaum feststellen, ob das Werkzeug die Konstruktionsfläche verletzt oder der Roboterarm eine Vorrichtung berührt.

---

## Die sechs Kernfunktionen von ViaLoom

- **Erzeugung der Bearbeitungsbahn** — erzeugt aus der Konstruktionsgeometrie die Bahn des Zerspanungswerkzeugs. Vom Schruppen bis zum Schlichten, bis hin zu den 5-Achs-Stellungen, in denen das Werkzeug geneigt werden muss. Laserbearbeitungsbahnen liegen auf derselben Bahnstruktur
- **Erzeugung der Messbahn** — erzeugt die Bahn aus den zu messenden Flächen und legt Blickrichtung und Abstand des Sensors passend zum Messverfahren fest. Die Sensorstellung wird aus der Flächennormalen berechnet; ist der Sensor an einem Roboter oder einer mehrachsigen Maschine montiert, wird dessen Stellung mitberechnet
- **Verifikation in der Simulation** — der Materialabtrag entlang der Bahn wird am Bildschirm nachvollzogen. Abschnitte, in denen das Werkzeug die Konstruktionsfläche verletzt oder auf ein Hindernis trifft, und Stellungen, die der Roboter nicht erreicht, werden vor der Produktion gefunden
- **Von der Messung zur Geometrie** — erzeugt aus den vom Sensor erfassten Punkten eine dreidimensionale Geometrie. Liegt die Originalkonstruktion vor, wird zugleich die Differenz dazu berechnet und gezeigt, wo und wie weit das Teil abweicht
- **Stellungsbestimmung** — berechnet aus der Differenz zwischen Messergebnis und Konstruktionsgeometrie die unbekannten Größen zurück: wie der Sensor montiert ist, wie die Zelle tatsächlich steht — oder, sind diese bekannt, in welcher Stellung sich das Messobjekt gerade befindet. Die Bahnberechnung setzt diese Größen voraus; weichen sie von der Wirklichkeit ab, verschiebt sich die gesamte Messung mit
- **Ein Arbeitsplatz** — Bearbeitung und Messung werden am selben Bildschirm und im selben Arbeitsbaum bearbeitet. Modellimport (STEP · IGES · STL · CATPart), Einrichten des Koordinatensystems sowie Werkzeug- und Sensorbibliothek sind beiden gemeinsam

---

## Aus der Geometrie entsteht die Bahn

Die Zerspanungsbahn reicht vom Schruppen bis zum Schlichten. Sie wird gegen eine Toleranz erzeugt, damit das Werkzeug die Konstruktionsfläche nicht verletzt; Flächen, die das Werkzeug nur geneigt erreicht, werden bis zur 5-Achs-Stellung berechnet. Laserbearbeitungsbahnen liegen auf derselben Bahnstruktur.

Eine Messbahn ist anderer Natur. Ein Sensor liefert erst Werte, wenn er die Fläche aus festgelegtem Abstand und in festgelegter Richtung misst. Daher wird die Sensorstellung aus der Flächennormalen berechnet und der Abstand so bestimmt, dass die Fläche im Messbereich liegt. Ein linienweise messender Sensor fährt die Fläche entlang, ein flächenweise messender hält an jeder Position an. Ist der Sensor an einem Roboter oder einer mehrachsigen Maschine montiert, wird dessen Stellung mitberechnet.

---

## Vor der Produktion am Bildschirm prüfen

Der Materialabtrag entlang der Bahn wird am Bildschirm abgespielt. Abschnitte, in denen das Werkzeug die Konstruktionsfläche verletzt, Abschnitte, in denen der Roboterarm eine Vorrichtung oder ein Spannmittel berührt, und Stellungen, die der Roboter nicht erreicht, werden vor der Produktion gefunden.

Bei einer Messbahn wird zugleich geprüft, wie viel erfasst wird. Flächen, die der Sensor nicht messen kann, und verdeckte Flächen werden farblich unterschieden dargestellt.

---

## Aus gemessenen Punkten entsteht Geometrie

Aus den vom Sensor erfassten Punkten entsteht eine dreidimensionale Geometrie. Liegt die Originalkonstruktion vor, wird zugleich die Differenz dazu berechnet und gezeigt, wo und wie weit das Teil abweicht. In mehreren Durchgängen Gemessenes wird an den überlappenden Bereichen ausgerichtet und zu einer Geometrie zusammengeführt.

---

## Die Messung legt die unbekannten Größen fest

Um eine Bahn zu berechnen, muss bekannt sein, wie der Sensor montiert ist und wie die Zelle tatsächlich steht. Weichen Zeichnung und Wirklichkeit voneinander ab, stimmt die gesamte Bahn nicht.

ViaLoom berechnet diese Größen aus der Differenz zwischen Messergebnis und Konstruktionsgeometrie zurück. Umgekehrt bestimmt es, sind sie bekannt, in welcher Stellung sich das Messobjekt gerade befindet. Was hier bestimmt wird, ist wieder Voraussetzung der Bahnberechnung.

---

## Bearbeitung und Messung an einem Arbeitsplatz

Das Modell wird einmal importiert, das Koordinatensystem einmal eingerichtet. Werkzeug- und Sensorbibliothek, Arbeitsbaum und die Darstellung der Rechenergebnisse sind Bearbeitung und Messung gemeinsam.

Geometrie und Abweichung aus der Messung werden ihrerseits zur Eingabe einer Bearbeitungsbahn. Der Weg von der Geometrie zur Bahn und der Weg von der Messung zur Geometrie treffen an einer Stelle zusammen.

---

## Hier ist der Nutzen am größten

- Wenn Bearbeitung und Messung in derselben Zelle stattfinden
- Wenn Sensor oder Werkzeug an einem Roboter oder einer mehrachsigen Maschine montiert sind und Bahn und Stellung gemeinsam berechnet werden müssen
- Wenn Messergebnisse immer wieder mit der Konstruktion verglichen werden
- Wenn die Geometrie so komplex ist, dass sich eine Bahn von Hand kaum aufbauen lässt
