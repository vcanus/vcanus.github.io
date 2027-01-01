---
lang: de
title: "DeepVi"
description: "Industrielle Vision-Plattform — von der Beurteilung bis zur Interpretation"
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
  sub_heading: "Von der Beurteilung bis zur Interpretation — eine industrielle Vision-Plattform, in der Messung und KI an einem Ort zusammenarbeiten"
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
      - text: "DeepVi Beta testen"
        url: "https://www.deepvi.app/?utm_source=vcanus_home&utm_medium=product_hero"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "light"
---

**DeepVi** führt von der Bilderfassung mit der Kamera bis zur Beurteilung und ermöglicht es, **sofort in der Fertigung zu beginnen**. Klassifikation, Detektion und Segmentierung bringen **eine bereits vorbereitete Trainingskonfiguration** mit — Daten laden und starten —, und die Maßmessung liegt auf demselben Bildschirm. **Es bleibt nicht bei der Beurteilung** — das Sichtbare als Attribute auszulesen und mit schriftlich festgelegten Bedingungen abzugleichen, geschieht in derselben Plattform. Sechs Stufen, bis hin zur Pflege des Modells, laufen in einem Produkt.

<img src="/assets/images/gen/services/deepvi-overview.svg" alt="DeepVi im Überblick — drei Wege der Bildanalyse, sechs Stufen, Pflege des Modells" style="display:block; width:100%; height:auto; max-width:1100px; margin:1.5rem auto; border-radius:10px;">

## Woran es heute scheitert

- **Menschen** — wer die Prüfkriterien am besten kennt, arbeitet in der Fertigung; das Modell wird dennoch extern vergeben.
- **Daten** — das Training benötigt Fehlerbeispiele. Fehler sind selten, und für ein neues Teil liegen keine vor.
- **Zeit** — die Genauigkeit lässt nach, wenn sich Anlagen und Teile ändern. Den Zeitpunkt für ein erneutes Training zu erkennen, ist schwierig.
- **Messung abseits** — Messmittel und KI-Prüfung sind getrennte Systeme; beide werden daher von Hand abgeglichen.

## Drei Wege, ein Bild zu analysieren

Der Unterschied liegt darin, **worauf sich die Beurteilung stützt** — auf ein Referenzbild, ein trainiertes Modell oder ein Vision-Language-Modell. DeepVi verfügt über alle drei, und Sie **wählen und kombinieren sie passend zu Teil und Prozess.**

### 1. Referenzbildbasiert — ein einwandfreies Teil ist der Maßstab

Beurteilt wird gegen ein **Referenzbild eines einwandfreien Teils**. **Messung, Ausrichtung und Anomalieerkennung** gehören hierher.

- **Kamerakalibrierung** — Kalibriertarget aufnehmen, Spezifikation eingeben, Qualitätsprüfung bestehen, Kalibrierung erhalten. Aus Pixeln werden reale Maße. Die Kalibrierung muss die Qualitätsprüfung bestehen, bevor sie verwendet werden kann. Sie wird in Versionen geführt, von denen eine für die Fertigung bestimmt wird
- **Align** — Lage und Drehung werden anhand von Referenzmarken korrigiert. **Wie weit das Teil abweicht, wird als Zahl ausgegeben**, und jedes Testbild muss den Schwellenwert erfüllen, um zu bestehen. Bereiche, die die Ausrichtung stören, etwa Schrift oder Reflexionen, werden als Ausschlussbereiche markiert
- **Prüfwerkzeuge** — Messung von Abstand, Winkel, Radius und Template-Bereich, mit OK/NG beurteilt gegen einen Nennwert mit oberem und unterem Grenzwert. Der Nennwert wird aus dem Referenzbild übernommen oder direkt eingegeben
- **Code-Lesen** — DataMatrix, QR und Barcodes an derselben Stelle
- **Rezepte** — Messkonfigurationen werden in Versionen geführt. Ein Rezept gilt als verifiziert, sobald es die Vorabvalidierung durchgängig besteht

- **Anomalieerkennung** — **beginnt allein mit Bildern einwandfreier Teile.** Fehlerbeispiele müssen nicht gesammelt werden
- **Flächenbasierte Beurteilung** — Fläche und Lage der Fehler werden zusammengefasst und als Verhältnis zu einer zulässigen Fläche beurteilt. Derselbe Toleranzgedanke wie bei der Messung
- **Zusammen mit der Ausrichtung** — ein Workflow richtet zuerst aus und sucht dann nach Anomalien; ein schief liegendes Teil wird daher nach demselben Maßstab beurteilt
<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-inspection.jpg" alt="Prüfrezept — jede Messung hat einen Nennwert und eine Toleranz und wird mit OK/NG beurteilt" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-anomaly.jpg" alt="Anomalieerkennung — jedes Teil wird gegen eine zulässige Fläche beurteilt" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 2. Trainierte Modelle — mit Ihren eigenen Daten trainiert

Beurteilt wird durch **ein Modell, das mit Daten aus Ihrer Fertigung trainiert wurde**. **Klassifikation, Detektion und Segmentierung** gehören hierher.

- **Jetzt beginnen, im Verlauf anpassen** — Klassifikation, Detektion und Segmentierung bringen **eine bereits vorbereitete Trainingskonfiguration mit.** Datensatz wählen, und das Training läuft; Epochen, Batchgröße, Lernrate und Early Stopping werden am Bildschirm angepasst. Die Konfiguration selbst wird **im Workflow umgestellt, ohne Code anzupassen** — Nodes hinzufügen oder austauschen, um sie anders aufzubauen.

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-training.jpg" alt="Training — Epochen, Batchgröße, Lernrate und Early Stopping werden am Bildschirm auf einer vorbereiteten Konfiguration angepasst" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-models.jpg" alt="Modellverwaltung — trainierte Modelle sammeln sich in einer Liste mit Version, Datensatz und Status" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>
- **Klassifikation, Detektion, Segmentierung** — bestimmen, was es ist, finden, wo es ist, die Kontur extrahieren. Modellfamilien passend zur Aufgabe, weitere kommen hinzu

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-detection.jpg" alt="Detektion — Ziele werden im Kamerastream gefunden; die Zeiten für Vorverarbeitung, Inferenz und Nachverarbeitung werden aufgezeichnet" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-segmentation.jpg" alt="Segmentierung — Fehlerkonturen werden extrahiert; Konfidenz und Verarbeitungszeit werden aufgezeichnet" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 3. Vision-Language-Modelle — abgeglichen mit den Bedingungen, die Sie festgehalten haben

Hier wird nichts trainiert: Ein **Vision-Language-Modell (VLM)** wird aufgerufen, wie es ist. Die Modelle aus Teil 2 werden mit Ihren Daten angelernt; ein Vision-Language-Modell wird **ohne Anlernen verwendet**. Es nimmt das Sichtbare als Beschreibung auf und gleicht es mit **den Bedingungen ab, die Sie festgehalten haben.**

- **Als Attribute ausgelesen** — das Vision-Language-Modell liest das Bild und zerlegt es in **den Zustand jedes einzelnen Bereichs**. Bei einer Person: Kopf, Brille, Oberteil, Unterteil, Schuhe, mitgeführte Gegenstände
- **Es kann in Ihrer Fertigung stehen** — ob es auf Ihren eigenen Servern oder bei einem **externen Dienst** läuft, wird bei der Bereitstellung entschieden. Bleibt es im Haus, verlassen die Aufnahmen das Werk nicht.
- **Es verlangsamt die Prüfung nicht** — die Interpretation wird getrennt von der Prüfung verarbeitet und blockiert den Prüfablauf nicht.
- **Abwesenheit als Bedingung** — „eine Person ohne Schutzhelm“ wird **als die Bedingung selbst** geschrieben. Drei Arten: muss vorhanden sein, darf nicht vorhanden sein und wie es aussieht
- **Änderungsverlauf** — Bedingungen werden gespeichert und nachverfolgt. Wird eine Bedingung geändert, läuft der Abgleich erneut gegen sie

<img src="/assets/images/gen/services/deepvi-interpretation.svg" alt="Vision-Language-Analyse — Ziele werden gefunden und verfolgt, ein repräsentatives Einzelbild wird gewählt, als Attribute ausgelesen und dann mit den schriftlich festgelegten Bedingungen abgeglichen" style="display:block; width:100%; height:auto; max-width:980px; margin:1.5rem auto;">

> **Arbeitsteilung** — wo ein Referenzbild genügt, wird kein Modell eingesetzt, und einer schriftlichen Beschreibung wird nicht die Arbeit eines Modells übertragen. Bekannte Maße werden durch Messung abgesichert, unbekanntes Erscheinungsbild wird durch Anomalieerkennung abgedeckt, und Bedingungen, die nur in Worten vorliegen, gehen an das Vision-Language-Modell. Statt ein einziges Verfahren alles leisten zu lassen, wird für jede Aufgabe **das passende Verfahren gewählt**.

## Sechs Stufen, die sich zu einem Kreislauf schließen

| Stufe | Was sie leistet |
|---|---|
| Speicher | Massen-Upload und Ordnerverwaltung im Web. Datensätze referenzieren die Originale; weitere Datensätze erhöhen den Speicherbedarf daher nicht |
| Datensatz | Labeling für Klassifikation, Detektion und Segmentierung in einem Werkzeug. KI-gestützte Segmentierung und automatisches Labeling, Standardformate für Import und Export |
| Training | Ausführen, Pausieren und Fortsetzen je Node, Parameter anpassen. Loss-Kurven und Bewertungskennzahlen auf einem Bildschirm |
| Align · Prüfung | Die Messkonfiguration aus Teil 1 oben |
| Inferenz | Beurteilt wird aus einem Kamerastream oder aus Dateien. Ergebnis, Koordinaten, Zeitstempel und Verarbeitungszeit werden aufgezeichnet und sind durchsuchbar |
| Review | Ergebnisse werden geprüft und neu gelabelt. Freigaben, Ablehnungen mit Begründung und Verwerfungen gehen alle in den Verlauf ein |

- Im Review korrigierte Daten fließen in den Datensatz zurück und werden für den nächsten Trainingslauf verwendet — **ein Kreislauf, in dem eine Fehlbeurteilung zu besseren Trainingsdaten wird**
- Die Beurteilung (OK/NG, Klasse, Koordinaten, Anomaliewert) steuert als Bedingung im Workflow **Anlagensteuerung, Datenprotokollierung und Alarme**

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-labeling.jpg" alt="Datensatz — Labeling für Klassifikation, Detektion und Segmentierung in einem Werkzeug, bis zu den Punkten, die eine Kontur bilden" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-review.jpg" alt="Review — Ergebnisse werden geprüft und freigegeben oder abgelehnt; was Sie korrigieren, wird zu den nächsten Trainingsdaten" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

## Das Modell hält seine Genauigkeit selbst aufrecht

- **Bewertung** — das Modell in der Produktion wird fortlaufend gegen geprüfte Ergebnisse bewertet. Recall und Precision werden **je Klasse** ausgewiesen; so wird auch sichtbar, wenn der Gesamtwert gut aussieht, aber ein Fehlertyp übersehen wird.
- **Automatisches erneutes Training** — startet von selbst, sobald ein Abschnitt unterhalb des festgelegten Schwellenwerts anhält
- **Kandidatenvergleich** — das Ergebnis geht nicht unmittelbar in die Produktion; es wird zum Kandidaten. Er wird **auf denselben Bildern mit dem aktuellen Modell verglichen** und nur übernommen, wenn er besser ist
- **Rollback-Überwachung** — auch nach der Übernahme wird überwacht. Sinkt die Genauigkeit, wird auf das vorherige Modell zurückgesetzt.
- **Verlauf** — jeder Wechsel wird mit Zeitpunkt, Auslöser, Ergebnis und Begründung aufgezeichnet
- **Manuelle Steuerung** — automatische Übernahme und automatisches erneutes Training lassen sich jeweils anhalten. Eine Übernahme erst nach einem Freigabeschritt wird ebenfalls unterstützt

<img src="/assets/images/gen/services/deepvi-monitoring.jpg" alt="Modellüberwachung — der Recall erholt sich über die Generationen; Übernahmen und erneutes Training bleiben im Verlauf" style="display:block; width:100%; height:auto; max-width:760px; margin:1.5rem auto; border-radius:8px;">

## Bereitstellung und Betrieb

- **Inferenz neben der Maschine, Training in der Zentrale** — in der Fertigung liegt nur das Beurteilen; Training und Modellverwaltung bleiben auf dem Server
- **On-Premises, Cloud, abgeschottetes Netz** — vollständig im Haus installiert, sodass die Aufnahmen das Werk nicht verlassen
- **Berechtigungen und Verlauf je Rolle** — Bildschirmberechtigungen nach Rolle getrennt; Freigaben, Ablehnungen und Modellwechsel bleiben als Verlauf erhalten
- **NPU-Beschleunigung** — eine NPU in einer dedizierten Edge-Box für die Inferenz verarbeitet mit derselben Hardware mehr Kameras. Das für die Interpretation verwendete Vision-Language-Modell wird **auf mehrere NPUs verteilt**, um die Antwort zu beschleunigen.
- **Anlagenanbindung** — die Beurteilung geht unmittelbar in Anlagensteuerung, Datenprotokollierung und Alarme

## Was sich ändert

| Heute | Mit DeepVi |
|---|---|
| KI-Prüfung erfordert jemanden, der mit Modellen umgehen kann | Eine Trainingskonfiguration ist bereits vorbereitet — Daten laden und beginnen |
| Das Training wartet, bis sich Fehlerbeispiele angesammelt haben | Beginnt allein mit Bildern einwandfreier Teile |
| Maßprüfung und KI-Prüfung liegen getrennt | Beide werden in einem Workflow beurteilt |
| Ein Modell lässt nach, und der Rückgang ist schwer zu erkennen | In der Produktion fortlaufend gegen geprüfte Ergebnisse bewertet |
| Das erneute Training wartet, bis jemand es einplant | Startet automatisch, sobald der Schwellenwert unterschritten wird |
| Ein Modellwechsel lässt sich schwer rückgängig machen | Auf denselben Bildern verglichen und zurückgesetzt, wenn es schlechter wird |
| Labeling, Training und Prüfung verteilen sich auf mehrere Werkzeuge | Sechs Stufen laufen in einem Produkt |
| Die Beurteilung wird von Hand übertragen | Die Beurteilung wird zu Anlagensteuerung, Aufzeichnung und Alarm |
| In Worten festgehaltene Bedingungen werden per Augenschein geprüft | Als Attribute ausgelesen und automatisch abgeglichen |
| Aufnahmen verlassen das Gelände | Auf einem Werksserver installiert und im Werk abgeschlossen |

## Anwendungsfelder

- **Halbleiter und Display** — Oberflächenfehler an Chips und Gehäusen, Zustand des Bondings, Maße und Ebenheit von Anschlusspins, Punkt- und Linienfehler sowie Fremdpartikel auf Panels
- **Elektronikmontage** — Bestückungsprüfung von Leiterplatten, Prüfung von Steckverbinder-Pins, Zustand der Lötstellen
- **Zerspanung und Metallbearbeitung** — Form- und Lagemessung an bearbeiteten Teilen, Montagekontrolle
- **Arbeitssicherheit** — Kontrolle der Schutzausrüstung, Einhaltung der Kleidungsvorschriften
- **Smart Farming und Logistik** — Quantifizierung des Wachstums, Sortierung von Artikeln, Verfolgung, Zählung, Erkennung von Linienüberschreitung und Verweilen

## Arbeitet zusammen mit

- **[TSLoom](/services/tsloom/)** — Anlagensignale und Prozessdaten zusammen mit der visuellen Beurteilung in einem Workflow. Die Grundlage einer Beurteilung bleibt zusammen mit ihrem Prozesskontext erhalten.
- **[VURT-X](/services/vurtx/)** — erkannte Koordinaten werden bis zur Roboterbewegung weitergeführt.

## Nächste Schritte

Wir empfehlen, mit Bildern zu beginnen, die Sie bereits haben.

- **Cloud-Beta** — hochladen und Labeling, Training und Beurteilung unverändert ausführen
- **Installation vor Ort** — auch in abgeschotteten Netzen; sprechen Sie uns an

Teilen Sie uns mit, was Sie an welcher Maschine betrachten möchten; wir klären dann zunächst, welcher der drei Ansätze passt.
