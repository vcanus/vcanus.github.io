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

**VURT-X** steuert Roboter, Messgeräte und Bewegungsachsen unmittelbar aus einem 3D-Bildschirm. **Ein einzelner Roboter genügt** — Bahn aufbauen, ausführen, Pose und Zustand am Bildschirm verfolgen. Kommen Geräte hinzu, bilden sie auf demselben Bildschirm eine Zelle, deren Reihenfolge und Bedingungen gemeinsam verwaltet werden.

Sie wechseln nicht mehr zwischen einem eigenen Programm je Gerät. Sequenz schreiben, in der Simulation prüfen und vom selben Bildschirm ausführen.

Bearbeiten, Messen und Handhaben liegen in einem Zyklus.

<img src="/assets/images/gen/services/vurtx-screen.webp" alt="VURT-X: 3D-Ansicht einer Zelle mit elf Robotern samt Sequenzbaum." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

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

<img src="/assets/images/gen/services/vurtx-robot-control.webp" alt="VURT-X Bedienfeld — die Pose wird über Gelenkwinkel oder XYZ-Koordinaten gesetzt." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**Durchgehende Bahnbewegung** — mehrere Bewegungen lassen sich zu einer Bahn bündeln und ohne Halt zwischen den Punkten fahren. Gebraucht wird das auf Abschnitten, die einer Bahn gleichmäßig folgen müssen. Der unterstützte Umfang hängt vom Robotermodell ab.

Eine Bearbeitungs- oder Messmaschine mit eigenem Programm lässt dieses als einen Sequenzschritt rufen, und Spanner und Vorrichtungen ohne Steuerung fahren direkt über VURT-X. Alle drei kommen in einer Zelle zusammen vor.

<img src="/assets/images/gen/de/services/vurtx-control-layers.svg" alt="Was VURT-X bei Modulen und bei Maschinen übernimmt" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## Einzelbewegungen zu einem Zyklus verbunden

Die Einzelbewegungen jeder Maschine werden nach Reihenfolge und Bedingung verbunden. Drehen, Greifen, Spannen, Tür öffnen, ein Bearbeitungsprogramm aufrufen, in Messstellung fahren und scannen liegen **in einer Sequenz**. Die Art des Kombinierens bleibt über Fabrikate hinweg gleich.

<img src="/assets/images/gen/de/services/vurtx-unit-actions.svg" alt="Einzelbewegungen zu einem Zyklus verbunden — wie die Einzelbewegungen jeder Maschine in eine Sequenz kommen." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

- **Ein Zyklus für einen kombinierten Prozess** — Schritte für Bearbeiten, Messen und Handhaben gehen gemeinsam hinein. Arbeiten verschiedener Art werden nicht getrennt aufgebaut.
- **E/A-Aktionen ebenso** — eine über SPS-Signale geführte Spannvorrichtung, ein Futter oder eine Vorrichtung geht als ein Schritt „Signal schreiben" hinein; die Sequenz wartet auf das Rückmeldesignal und setzt erst dann fort, mit einer Wartegrenze daneben.
- **Parallele Zweige mit Zusammenführung** — ein Abschnitt teilt sich in mehrere Zweige, jedem Zweig werden eigene Geräte zugewiesen, und erst wenn jeder Zweig fertig ist, geht es weiter.

Wir verfügen über die Technik, einem bewegten Objekt zu folgen und es zu messen oder zu bearbeiten, ohne die Linie anzuhalten.

<img src="/assets/images/gen/services/vurtx-sequence.webp" alt="Eine Sequenz mit drei Abschnitten — Ausschleusen, Messen und Entgraten." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## Module und Maschinen

**Module** — VURT-X sendet Posen und Signale unmittelbar an sie. Zusammengeführt ergeben sie eine Maschine.

- **Knickarmroboter** — folgen einer Bahn durch Bearbeitungs-, Mess- und Handhabungsposen
- **Achsen und Drehtische** — verändern die Lage des Werkstücks
- **Greifer und Werkzeuge** — nehmen das Werkstück auf und legen es ab
- **Spanner und Vorrichtungen** — halten und lösen auf ein Signal
- **Kameras und Sensoren** — begleitend für Ausrichtung und Zustand

**Maschinen** — sie haben eine eigene Steuerung und ein eigenes Programm, das als ein Schritt der Sequenz aufgerufen wird.

- **Laser- und Bearbeitungsanlagen** — das Programm der Steuerung wird aufgerufen
- **3D-Messgeräte und Scanner** — nehmen die Messpose ein und senden die Werte
- **Transportroboter** — bringen das Werkstück in die Zelle und aus ihr heraus

Welches Gerät es auch ist — **Bildschirm und Bedienung bleiben in der Fertigung dieselben**. Achsnamen und Vorzeichen, Bewegungsgrenzen und was sonst je Typ abweicht, nimmt das Produkt auf. Eine Art, die nicht aufgeführt ist, wird über die allgemeine Anbindung verbunden.

---

## Anwendungsfelder

- **Bearbeiten und Nachbearbeiten** — Entgraten, Polieren, Auftragen und andere bahngeführte Arbeiten
- **Messen und Prüfen** — mit einem 3D-Scanner in Messstellungen fahren
- **Logistik und Handhabung** — Pick-and-place, Verpacken, Etikettieren, Transportieren
- **Hohe Variantenzahl, kleine Losgrößen** — Fertigung, in der das Teil oft wechselt und Bahnen oft neu erzeugt werden

Am größten ist der Nutzen dort, wo sich Bahnen und Anforderungen laufend ändern.

<img src="/assets/images/gen/services/vurtx-applications.webp" alt="Anwendungsfelder — Entgrat- und Polierbahnen, Messen, eine kleine Zelle aus zwei Werkzeugmaschinen und einem Roboter, vier Roboter verschiedener Hersteller." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**Große Bauteile, die sich schwer bewegen lassen, bleiben liegen.** Bei langen, schweren Objekten wie Blättern oder Flügeln fährt ein Messkopf auf einem mobilen Roboter am Bauteil entlang und misst es abschnittsweise. Halteposition und Messpose werden in 3D geprüft.

<img src="/assets/images/gen/services/vurtx-mobile-measurement.webp" alt="Ein mobiler Roboter mit Messkopf misst ein Rotorblatt abschnittsweise — 3D-Ansicht" style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## Für den Maschinenbau

Von Modulen zur Maschine, von Maschinen zur Zelle. Bei einer einzelnen Maschine zu bleiben ist eine vollwertige Lösung.

- **Module ergeben eine Maschine, Maschinen ergeben eine Zelle** — Module wie Roboterarm, Achsen, Greifer und Sensoren werden zu einer Maschine zusammengeführt, Maschinen dann zu einer Zelle. Die Sequenz wird je Maschine sofort geprüft.
- **Bei einer einzelnen Maschine zu bleiben ist in Ordnung** — Module eintragen, und Bedienbild, Sequenzeditor und 3D-Ansicht stehen bereit. Das gilt auch, wenn Sie nur eine einzelne Maschine bauen und liefern.
- **Keine Bediensoftware mehr neu entwickeln** — Oberfläche, Sequenzerstellung, Simulation und Betrieb sind vorhanden. Die Entwicklung von Grund auf je Maschine entfällt.
- **Schnell auf Änderungen reagieren** — ändert sich eine Kundenanforderung, passen Sie die Sequenz an, und der nächste Durchlauf übernimmt sie. Änderungen nach der Lieferung ebenso.

---

## Wie eingeführt wird

- **Im Browser geöffnet** — auf dem Fertigungs-PC wird nichts installiert. Mit der Adresse allein steht derselbe Bildschirm auch im Büro zur Verfügung.
- **Läuft im Werk** — das Produkt läuft im Werk. Messwerte und Aufzeichnungen verlassen es nicht. Geräten lässt sich je ein Verantwortlicher zuweisen, und die Rollen gibt es in vier Stufen.
- **Beginnend mit einer einzelnen Maschine** — ein eingetragener Roboter genügt, um eine Bahn aufzubauen und auszuführen. Kommen Geräte hinzu, bilden sie auf demselben Bildschirm eine Zelle.

Bei Geräteauswahl und Anordnung, beim Einpflegen der 3D-Modelle und bei der ersten Sequenz arbeiten wir mit Ihnen zusammen. Umfang und Lizenzierung werden im Gespräch nach dem Aufbau der Zelle festgelegt.

---

## Anschluss nach vorn und nach hinten

- **[ViaLoom](/services/vialoom/)** — eine aus der Geometrie erzeugte Messbahn wird übernommen und zu Sequenzschritten.
- **[TSLoom](/services/tsloom/)** — Messwerte werden automatisch abgelegt; Bewertung und Prüfbericht sind Sache von TSLoom.

Alle drei Produkte sind eigene Technik von VCANUS. Zwischen ihnen muss kein Anbindungsprogramm entwickelt werden. Installation, Berechtigungen und das Anlegen der Artikel gehören weiterhin zur Einrichtung.
