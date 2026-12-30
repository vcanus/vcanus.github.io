---
lang: de
title: "VURT-X"
description: "VCANUS Plattform zur integrierten Steuerung von Fertigungszellen"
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
  sub_heading: "Plattform zur integrierten Steuerung von Fertigungszellen"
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
## VURT-X — Plattform zur integrierten Steuerung von Fertigungszellen

**VURT-X** führt Roboter, Messgeräte, Bewegungsachsen und Steuerungen auf einem Bildschirm zusammen, sodass eine Zelle **aufgebaut und an derselben Stelle betrieben** wird. Statt zwischen einem eigenen Programm je Gerät zu wechseln, bauen Sie die Zelle in 3D auf, schreiben die Sequenz, prüfen sie in der Simulation und führen sie vom selben Bildschirm aus.

Bearbeiten, Messen und Handhaben liegen in einem Zyklus.

<img src="/assets/images/gen/services/vurtx-screen.webp" alt="VURT-X: 3D-Ansicht einer Zelle mit elf Robotern samt Sequenzbaum." style="display:block; width:100%; height:auto; border-radius:6px; margin:0 auto;">

---

## Was sich in der Fertigung wiederholt

Dieselbe Arbeit wiederholt sich dort, wo Zellen betrieben werden, und dort, wo sie gebaut werden.

- **Zeit für das Einrichten** — Positionen, die die Zeichnung längst enthält, werden bei jedem Variantenwechsel erneut geteacht. Für die eigentliche Feinabstimmung bleibt weniger Zeit.
- **Getrennte Werkzeuge** — die Bahn erzeugen, den Roboter fahren und die Messwerte zusammenführen geschieht jeweils in einem anderen Programm.
- **Kein Blick auf die Anlage** — erst vor Ort ist zu erkennen, in welcher Stellung die Anlage steht und was sie gerade tut.

Ändert sich die Variante, wird die Bahn neu erzeugt; entsteht eine neue Maschine, wird die Betriebssoftware neu entwickelt. Auch eine Linie, die stets dieselbe Arbeit verrichtet, kann mit der Zeit an Genauigkeit verlieren und braucht dann eine Kalibrierung.

---

## Die sechs Kernfunktionen

- **Bahnaufbau und direkte Gerätesteuerung** — eine aus der Geometrie erzeugte Messbahn wird übernommen oder am Bildschirm über Posen selbst aufgebaut und ausgeführt, ohne zuvor Code zu erzeugen und zu übertragen. Mehrere Bewegungen lassen sich zu einer Bahn ohne Halt bündeln
- **Echtzeit-Digitalzwilling** — nicht nur Roboter: Zustand und Ergebnisse von Anlagen, Sensoren und Kameras zeigen die Zelle in Echtzeit
- **Integrierte Arbeitsumgebung** — 3D-Modelle einpflegen, Szene aufbauen, Sequenz schreiben, simulieren und betreiben in einem Programm
- **Kombinierbare Einzelbewegungen** — die Einzelbewegungen jeder Maschine werden nach Reihenfolge und Bedingung zu einer Sequenz verbunden, sodass Bearbeiten, Messen und Handhaben in denselben Zyklus fallen und die Art des Kombinierens über Fabrikate hinweg gleich bleibt
- **Parallele Zweige mit Zusammenführung** — ein Abschnitt teilt sich in Zweige auf eigenen Geräten, und erst wenn jeder Zweig fertig ist, geht es weiter
- **Kalibrierte Robotergenauigkeit** (Option) — Nullpunkt und Bezugsebene werden beim Aufbau der Zelle gesetzt, und die von Roboter zu Roboter verschiedenen mechanischen Kalibrierwerte gehen in die Bahnberechnung ein. Zum Umfang für Ihre Zelle sprechen Sie uns bitte an

<img src="/assets/images/gen/de/services/vurtx-workspace-flow.svg" alt="Von der Anlage bis zum Betrieb, in einem Programm — Zelle aufbauen, Sequenz schreiben, in Simulation prüfen, betreiben." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## Die Bahn aufbauen und den Roboter direkt bewegen

VURT-X **sendet Posen und Bahnen direkt an den Roboter**. Die Rückwärtskinematik wird berechnet und an die Robotersteuerung geschickt. Es entsteht kein Code zum Erzeugen und Hochladen. Echtzeitinterpolation der Einzelbewegung, Verriegelung und Sicherheit bleiben bei der Steuerung.

<img src="/assets/images/gen/de/services/vurtx-control-layers.svg" alt="Was VURT-X je nach Geräteart übernimmt" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

**Durchgehende Bahnbewegung** — mehrere Bewegungen lassen sich zu einer Bahn bündeln und ohne Halt zwischen den Punkten fahren. Gebraucht wird das auf Abschnitten, die einer Bahn gleichmäßig folgen müssen. Der unterstützte Umfang hängt vom Robotermodell ab.

Eine Bearbeitungs- oder Messmaschine mit eigenem Programm lässt dieses als einen Sequenzschritt rufen, und Spanner und Vorrichtungen ohne Steuerung fahren direkt über VURT-X. Alle drei kommen in einer Zelle zusammen vor.

---

## Einzelbewegungen zu einem Zyklus verbunden

Die Einzelbewegungen jeder Maschine werden nach Reihenfolge und Bedingung verbunden. Drehen, Greifen, Spannen, Tür öffnen, ein Bearbeitungsprogramm aufrufen, in Messstellung fahren und scannen liegen **in einer Sequenz**. Die Art des Kombinierens bleibt über Fabrikate hinweg gleich.

<img src="/assets/images/gen/de/services/vurtx-unit-actions.svg" alt="Einzelbewegungen zu einem Zyklus verbunden — wie die Einzelbewegungen jeder Maschine in eine Sequenz kommen." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

- **Ein Zyklus für einen kombinierten Prozess** — Schritte für Bearbeiten, Messen und Handhaben gehen gemeinsam hinein. Arbeiten verschiedener Art werden nicht getrennt aufgebaut.
- **E/A-Aktionen ebenso** — eine über SPS-Signale geführte Spannvorrichtung, ein Futter oder eine Vorrichtung geht als ein Schritt „Signal schreiben" hinein; die Sequenz wartet auf das Rückmeldesignal und setzt erst dann fort, mit einer Wartegrenze daneben.
- **Parallele Zweige mit Zusammenführung** — ein Abschnitt teilt sich in mehrere Zweige, jedem Zweig werden eigene Geräte zugewiesen, und erst wenn jeder Zweig fertig ist, geht es weiter.

Wir verfügen über die Technik, einem bewegten Objekt zu folgen und es zu messen oder zu bearbeiten, ohne die Linie anzuhalten.

---

## Geräte, aus denen eine Zelle besteht

- **Knickarmroboter** — fahren einer Bahn folgend in Bearbeitungs-, Mess- und Handhabungsstellungen
- **Transportroboter** — bringen Teile in die Zelle und aus ihr heraus
- **3D-Messgeräte und Scanner** — halten eine Messstellung und senden die Messwerte weiter
- **Laser- und Bearbeitungsanlagen** — das eigene Programm der Steuerung wird als ein Sequenzschritt aufgerufen
- **Tische und Rundachsen** — ändern die Lage des Teils
- **Kameras und Sensoren** — kommen für Ausrichtung und Zustandsprüfung hinzu

Wechselt ein Gerät, **bleiben Bildschirm und Bedienschritte für die Fertigung dieselben**. Was sich zwischen Fabrikaten unterscheidet — Achsbenennung, Vorzeichen, Bewegungsgrenzen — nimmt das Produkt auf. Eine Geräteart, die nicht auf der Liste steht, wird über die generische Anbindung angeschlossen.

---

## Anwendungsfelder

- **Bearbeiten und Nachbearbeiten** — Entgraten, Polieren, Auftragen und andere bahngeführte Arbeiten
- **Messen und Prüfen** — mit einem 3D-Scanner in Messstellungen fahren
- **Logistik und Handhabung** — Pick-and-place, Verpacken, Etikettieren, Transportieren
- **Hohe Variantenzahl, kleine Losgrößen** — Fertigung, in der das Teil oft wechselt und Bahnen oft neu erzeugt werden

Am größten ist der Nutzen dort, wo sich Bahnen und Anforderungen laufend ändern.

---

## Für den Maschinenbau

Eine Zelle wird schnell aufgebaut, und ändert sich etwas, wird sie schnell angepasst.

- **Module werden zu einer Zelle zusammengeführt** — Geräteart und Stückzahl wählen, zu einer Zelle zusammenstellen, die Sequenz schreiben und sofort prüfen.
- **Änderungen werden schnell beantwortet** — ändert sich eine Anforderung, wird die Sequenz angepasst und der nächste Lauf übernimmt sie.
- **Betriebssoftware wird nicht neu geschrieben** — Bildschirme, Sequenzerstellung, Simulation und Betrieb sind bereits vorhanden.

---

## Wie eingeführt wird

- **Im Browser geöffnet** — auf dem Fertigungs-PC wird nichts installiert. Mit der Adresse allein steht derselbe Bildschirm auch im Büro zur Verfügung.
- **Auf einem Server im Werk** — das Produkt läuft auf einem Server im Werk. Geräten lässt sich je ein Verantwortlicher zuweisen, und die Rollen gibt es in vier Stufen.
- **Beginnend mit einer Zelle** — ein Roboter und ein Messgerät ergeben bereits eine Zelle. Kommt ein Gerät hinzu, erscheint es daneben.

Bei Geräteauswahl und Anordnung, beim Einpflegen der 3D-Modelle und bei der ersten Sequenz arbeiten wir mit Ihnen zusammen. Umfang und Lizenzierung werden im Gespräch nach dem Aufbau der Zelle festgelegt.

---

## Anschluss nach vorn und nach hinten

- **[ViaLoom](/services/vialoom/)** — eine aus der Geometrie erzeugte Messbahn wird übernommen und zu Sequenzschritten.
- **[TSLoom](/services/tsloom/)** — Messwerte werden automatisch abgelegt; Bewertung und Prüfbericht sind Sache von TSLoom.

Alle drei Produkte sind eigene Technik von VCANUS. Zwischen ihnen muss kein Anbindungsprogramm entwickelt werden. Installation, Berechtigungen und das Anlegen der Artikel gehören weiterhin zur Einrichtung.
