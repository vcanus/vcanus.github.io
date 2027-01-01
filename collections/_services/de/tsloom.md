---
lang: de
title: "TSLoom"
description: "Eine industrielle Workflow-Plattform für den Betrieb — zusammengesetzt aus praxiserprobten Nodes"
date: 2023-12-15
weight: 1
header_transparent: false
fa_icon: false
icon: "assets/images/icons/tsloom-icon.svg"
thumbnail: "/assets/images/gen/services/tsloom-thumb.webp"
image: "/assets/images/gen/services/tsloom-hero.webp"

hero:
  enabled: true
  heading: "TSLoom"
  sub_heading: "Von der Erfassung über die Beurteilung bis zur Pflege der Modelle — aus praxiserprobten Nodes zusammengesetzt und auf der Linie betrieben"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/tsloom-hero.webp"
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

**TSLoom erfasst Daten aus der Fertigung, analysiert sie, erkennt Auffälligkeiten, bevor sie zutage treten, und gibt das Ergebnis als Live-Ansichten und Prüfberichte aus.** Veraltet ein Modell, bemerkt TSLoom dies und trainiert es neu.

Jeder dieser Bausteine lässt sich von Grund auf selbst entwickeln. Nodes zu verbinden, die bereits in der Produktion laufen, geht jedoch schneller, ist einfacher und führt häufiger zum richtigen Ergebnis.

**Sie beschaffen kein gesondertes Analysewerkzeug und kein gesondertes Dashboard-Werkzeug.** Erfassung, Beurteilung, Ansichten und Prüfberichte liegen in einem Produkt; kommt ein Prozess hinzu, wird er an derselben Stelle aufgebaut.

![Eine Arbeitsfläche führt von der Erfassung bis zum Prüfbericht](/assets/images/gen/services/tsloom-pipeline.svg)

---

## Das Problem in der Fertigung — Daten sammeln sich an, Entscheidungen folgen nicht

Die meisten Werke kommen an derselben Stelle nicht weiter. Die Kette reißt an **drei Stellen** — beim Erfassen der Daten, bei ihrer Analyse und bei der Rückführung des Ergebnisses in die Fertigung.

| | |
|---|---|
| **Die Daten** | Sie werden bereits beim Eingang gemittelt und verdichtet; was dazwischen geschehen ist, gelangt nicht in die Aufzeichnung |
| **Die Analyse** | Jeder neue Prozess beginnt erneut mit einer Spezifikation, und eine geänderte Anlage oder ein geändertes Produkt macht die Abstimmung hinfällig. Auch ein abgestimmtes Modell verliert mit der Zeit an Genauigkeit |
| **Die Anbindung** | Zu MES und FDC, die Sie bereits betreiben, besteht keine Verbindung; die Werte werden daher von Hand übertragen — und worauf die Entscheidung beruhte, wird nicht festgehalten |

Wo die Kette reißt, ist von Werk zu Werk verschieden — einem kleineren Hersteller fehlt die zuständige Person, ein großer tut sich schwer, Prozess für Prozess auszuweiten, und Halbleiter- und Displayfertigung benötigen Auflösung und Rückverfolgbarkeit.

---

## Es bleibt nicht beim Zusammensetzen — es betreibt die Linie

Werkzeuge, mit denen sich Workflows aus Nodes zusammensetzen lassen, gibt es seit Jahren. Diese Werkzeuge **übergeben Ihnen jedoch ein Modell** und enden dort; es an die Anlage anzubinden, die Ansichten zu erstellen und die Aufzeichnungen zu führen, bleibt Ihre Aufgabe. TSLoom unterscheidet sich darin, dass **das, was Sie aufbauen, zum Betrieb wird.**

- **Alles liegt in einem Produkt** — kein gesondertes BI-Werkzeug, kein gesondertes Berichtswerkzeug ist zu beschaffen. Erfassung, Beurteilung, Ansichten und Aufzeichnungen liegen im selben Produkt; es ist nichts miteinander zu verbinden
- **Was Sie aufbauen, geht in Betrieb** — der Workflow, den Sie auf der Arbeitsfläche validiert haben, ist derselbe, der die Linie betreibt. Eine gesonderte Produktionskopie gibt es nicht
- **Auch höhere Anforderungen werden abgedeckt** — Schwingung und Akustik werden unverändert im kHz-Bereich übernommen, und die Variablen, die die Anlage ausgibt, werden weder gemittelt noch verdichtet. Beurteilt wird schnell neben der Maschine statt über die Cloud, und auch in einem abgeschotteten Netz bleibt das System vollständig
- **Die Genauigkeit bleibt erhalten** — TSLoom erkennt die Drift selbst, trainiert neu, misst gegen die eingesetzte Version und wechselt nur, wenn die neue besser ist

TSLoom nimmt auf einem einzelnen Rechner der PC-Klasse **700.000 Punkte pro Sekunde** auf — genug für **rund ein Dutzend Anlagen.** Wechseln Sie auf Anlagen mit höherer Spezifikation, bleibt die Empfangsseite unverändert, und **wenn Sie mehr Kapazität benötigen, skalieren Sie über mehrere Rechner.**

Werden Erfassung, Echtzeitverarbeitung, Ansichten und Aufzeichnungen getrennt beschafft und miteinander verbunden, **braucht jede Nahtstelle eine Person, und an jeder Nahtstelle treten Störungen auf.** Innerhalb eines Produkts gibt es keine Nahtstellen.

## Sechs Bereiche in einem Produkt, die ineinandergreifen

> Zusammensetzen. Anbinden. Beurteilen. Darstellen. Die Modelle aktuell halten. Überall betreiben.

![Erfassung, Analyse, Beurteilung, Ansichten und Aufzeichnungen liegen auf einer gemeinsamen Grundlage](/assets/images/gen/services/tsloom-architecture.svg)

### 1. Zusammensetzen von Workflows

**Aufgebaut durch das Verbinden von Nodes. Den ersten Entwurf kann die KI schreiben.**

Den Weg von der Erfassung bis zur Beurteilung legen Sie als Nodes auf einer Arbeitsfläche an. Diese Nodes laufen bereits in der Praxis; die Arbeit besteht daher im **Auswählen und Verbinden**, nicht im Entwickeln.

- Nodes auf einer Arbeitsfläche verbinden, aus einer Bibliothek praxiserprobter Nodes und einem Marktplatz
- Die KI entwirft den Workflow für Sie — **optional** (erfordert ein Sprachmodell)
- Fehlt ein Node? Schreiben und testen Sie ihn im Browser-Editor

![Eine TSLoom-Arbeitsfläche mit einem Workflow zur Analyse des Anlagenzustands](/assets/images/gen/services/tsloom-workflow-canvas.jpg)

### 2. Anbindung und Daten

**TSLoom liest von den Anlagen und tauscht Daten mit den Systemen aus, die Sie bereits betreiben.**

SPS, CNC, Bewegungssteuerungen, Roboter, DAQ, Vision-Kameras und Messtechnik kommen auf dieselbe Weise an, gleich wo sie stehen. Die Aufnahme von Zeitreihen läuft mit **700.000 Punkten pro Sekunde oder mehr auf einem Rechner der PC-Klasse** — mit höherer Ausstattung oder weiteren Rechnern wächst sie mit.

Nach außen verbindet sich TSLoom bidirektional mit **FDC, EDS, VM, APC, MES und ERP**, die Sie bereits betreiben, und **erweitert deren Funktionen.** Prognose- und Beurteilungsergebnisse verlassen den Workflow als HTTP-Dienst, sodass die Prozessregelung (APC) sie übernehmen und in das Rezept einfließen lassen kann. Wo Ihr MES einen Prozess noch nicht erreicht, deckt eine integrierte MES-Schicht allein diesen Teil ab.

![Anlagen, Geräte und Sensoren kommen auf dieselbe Weise an, gleich wo sie stehen](/assets/images/gen/services/tsloom-multisource.svg)

*Zum Umfang der Anbindung — diese Systeme unterscheiden sich je nach Produkt und Standort; daher wird **ein Anbindungs-Node für Ihre Schnittstelle entwickelt**, und diese Arbeit gehört zum Projekt. Ihr Umfang beträgt einen Node, und bereits laufende Workflows bleiben unberührt.*

### 3. Prognose und Diagnose

**Früh erkennen. Begründen, warum.**

Eine Sammlung früherer Ausfälle ist nicht erforderlich. Die Modelle **lernen, wie der Normalzustand aussieht,** und melden Abweichungen davon. Wo der Qualitätsmesswert erst nach Stunden vorliegt, prognostizieren sie das Ergebnis, bevor es eintrifft.

- Anomalieerkennung — trainiert allein mit Normaldaten, bewertet fortlaufend, passt Schwellenwerte an
- Betriebsereignisse und Zeiten — Zustandsübergänge und verstrichene Zeit, zur Diagnose der Maschine selbst
- Prozess- und Qualitätsprognose — der Messwert wird prognostiziert, bevor er gemessen wird (virtuelle Messtechnik); der tatsächliche Messwert fließt zurück und korrigiert die nächste Prognose
- Beurteilungskontext — Regelverzeichnis, Beurteilungsverlauf, Anlagenstruktur, physikalische Einheiten
- Ursachenanalyse — mögliche Ursachen **in Rangfolge**, jeweils mit einem Weg zur Überprüfung, anschließend Hinweise zur Abhilfe — **optional** (erfordert ein Sprachmodell)
- Kombinierte Beurteilung — Zeitreihen und Bilder werden in einem Workflow gemeinsam beurteilt

**Sie können beginnen, ohne einen einzigen Sensor nachzurüsten.** Die Prozessdaten und Betriebsereignisse, die Ihre Steuerungen bereits ausgeben, genügen, um Verschleiß, Verstopfung und Leckage früh zu erkennen — Zustandsübergänge und verstrichene Zeit verändern sich, bevor es die Signalform tut.

**Analysiert wird in Zahlen, erklärt wird anhand der Anlage.** Die Workflow-Nodes beurteilen anhand der Daten; ein Sprachmodell kommt hinzu, um das Ergebnis auf die Anlage und die Physik zu beziehen. Daraus wird ein Satz: „Trocknerzone 3 lag 3,3 °C über ihrem Grenzwert, während die Liniengeschwindigkeit sank; die Verweilzeit stieg dadurch auf das 1,6-Fache. Diese beiden Variablen machen 70 % des Beitrags zur Dickenabweichung dieses Durchlaufs aus. Als Erstes ist zu vermuten, dass die längere Verweilzeit mehr Lösemittel austreibt — prüfen Sie dies anhand des Gewichtsverlusts über die Trocknungsstrecke. Senken Sie Zone 3 versuchsweise um 2 °C und beobachten Sie, ob die Abweichung der nächsten Rolle kleiner wird, bevor Sie die Geschwindigkeit wieder anheben.“ — die Beiträge stammen von den Nodes; sie auf die Anlage zu beziehen und in **eine Hypothese mit einem Weg zur Überprüfung** zu überführen, ist Aufgabe des Sprachmodells. Es legt keine Ursache fest. **Die Maschine zu bewegen, bleibt Menschen vorbehalten.**

Das Sprachmodell kann auf Ihren eigenen Servern liegen. Verzichten Sie darauf, **bleibt der Beurteilungskontext dennoch erhalten** — Regeln und Verlauf stehen weiterhin zum Nachlesen bereit.

**Die Restnutzungsdauer (RUL) läuft auf derselben Node-Struktur — nicht „noch so viele Tage“, sondern wie dringend gehandelt werden muss.**

![Anomaliewert und Alarmschwelle in einem Widget](/assets/images/gen/services/tsloom-dashboard.jpg)

*Nicht eine einzelne Zahl, sondern ihre Grundlage — Schwellenwert, Betriebsmodus, Clusterbildung.*

### 4. Zusammensetzbare Ansichten und Berichte

**Ansichten werden so zusammengesetzt wie Workflows. Ein gesondertes BI-Werkzeug benötigen Sie nicht.**

Sie wählen nicht aus einem festen Satz von Widgets — **Sie setzen das Widget selbst aus Grundelementen zusammen.** Setzen Sie Messpunkte auf eine Prozesszeichnung und binden Sie Daten an sie.

**Daten werden direkt an die Ausgabe des Workflows gebunden.** Nichts wird verschoben oder umgeformt, um es auf ein Board zu bringen.

- Echtzeitdiagramme über große Zeitreihen, Analysediagramme nach Typ
- Callout — Widgets aus Grundelementen zusammensetzen
- Berichtsformulare bearbeiten, Toleranzen ausweisen, exportieren

![Der Callout-Editor: links Messpunkte auf der Prozesszeichnung, rechts gebundene Daten und Szene](/assets/images/gen/services/tsloom-callout-edit.jpg)

*Die Punkte werden links auf die Zeichnung gesetzt und rechts an eine Tabelle und eine Szene gebunden. Nur Trocknerzone 3 ist markiert.*

### 5. Modellbetrieb

**Auch in sechs Monaten noch zutreffend.**

Die Genauigkeit lässt nach. Maschinen werden geändert, Materialien werden geändert, die Jahreszeiten wechseln. TSLoom **bemerkt das Nachlassen selbst** und trainiert eine neue Version. Was es nicht tut: **diese Version unmittelbar in die Produktion bringen** — sie läuft zunächst auf denselben Daten wie die eingesetzte Version und wird nur dann zum Kandidaten, wenn sie besser abschneidet.

**Beobachten → bemerken → neu trainieren → vergleichen → austauschen → zurücksetzen.** Der Austausch erfolgt automatisch oder nach Freigabe durch Ihre Fachkraft, wählbar je Prozess. Er wird auf den bereits laufenden Node angewendet, und **der Workflow wird nicht neu aufgebaut.**

![Vom Training über Bereitstellung und Leistungsüberwachung bis zum Versionswechsel — ein Kreislauf](/assets/images/gen/services/tsloom-edgeai.svg)

### 6. Bereitstellung, Betrieb und Sicherheit

**Von einer Maschine bis zu vielen Werken — so weit ausgebaut, wie Sie es benötigen.**

Bei einer einzelnen Maschine oder einer Linie **liegen Beurteilung, Training, Ansichten und Aufzeichnungen auf einem Server.** Muss eine Beurteilung schnell erfolgen, **wandert allein das Beurteilen** an die Anlage; bei weiterem Wachstum wachsen Fertigung und Zentrale gleichermaßen.

Wo beurteilt wird, bestimmt die Latenz — **der Hin- und Rückweg der Daten dauert neben der Anlage etwa 1 ms, auf einem Server in der Fertigung wenige ms, über die Cloud einige zehn ms** je nach Netz (die Inferenzzeit kommt hinzu und hängt vom Modell ab). Wo mit dem Prozess Schritt gehalten werden muss, entscheidet die Nähe darüber, ob eine Einführung überhaupt möglich ist.

**Ausbau bedeutet nie, den Workflow neu aufzubauen.** Der Workflow, die Ansichten und die Zugriffsregeln sind in allen drei Fällen dieselben. Installieren Sie alle Komponenten auf Ihren eigenen Servern und betreiben Sie das System ohne ausgehende Verbindung, oder betreiben Sie es in der Cloud.

![Sie wählen lediglich, wo derselbe Workflow läuft](/assets/images/gen/services/tsloom-deployment.svg)

- Edge-Inferenz, Trainingsserver und Betriebsserver getrennt bereitgestellt
- Betrieb On-Premises, in der Cloud oder im abgeschotteten Netz

- Seitenzugriff je Rolle, Audit-Verlauf, der nur fortgeschrieben wird, Zugangsberechtigungen in Umfang und Dauer begrenzt
- Sicherheitspakete — Steuerungsnetz, IT-Protokolle des Werks, Reaktionsstufen (beobachten, blockieren, isolieren)

![Rollenbasierte Zugriffskontrolle und Audit-Protokolle](/assets/images/gen/services/tsloom-security.svg)

---

## Ergebnisse, die Sie selbst überprüfen können

Diese Ergebnisse stammen aus öffentlichen Evaluierungsdatensätzen. Die Anomalieerkennung übertrifft das beste gemeldete Ergebnis des Wettbewerbs. Felddaten gehören dem Kunden; wir bewahren sie nicht auf, daher werden diese Ergebnisse nicht veröffentlicht.

| Datensatz | Ergebnis |
|---|---|
| **Anomalieerkennung** — DCASE 2020 Task 2 (fan) | Mittlere AUC **0,837** über die Maschinen-IDs. Offizielle Baseline 0,658, bestes gemeldetes Wettbewerbsergebnis 0,823 |
| **Prognose** — öffentliche Run-to-Failure-Datensätze (XJTU-SY, FEMTO) | Daten von Maschinen, die tatsächlich bis zum Ausfall betrieben wurden. **In den meisten Fällen zeigte sich das Anzeichen deutlich vor Ablauf der halben Lebensdauer** |

Jeder in dieser Validierung verwendete Algorithmus **wird als Produktiv-Node ausgeliefert**; wir können dasselbe Ergebnis daher mit Ihren Daten reproduzieren.

---

## Was sich ändert

![Die Spanne zwischen dem ersten Anzeichen und dem Ausfall ist Ihre Zeit zum Handeln](/assets/images/gen/services/tsloom-earlywarning.svg)

| | Vorher | Nachher |
|---|---|---|
| **Die Daten** | Beim Eingang gemittelt und verdichtet | Volle Signalauflösung — **700.000 Punkte pro Sekunde** |
| **Der Aufbau** | Ein Entwicklungsprojekt je Prozess, beginnend mit einer Spezifikation | Praxiserprobte Nodes verbinden; Ihre eigenen Fachkräfte können ihn anschließend ändern |
| **Prozessanomalien** | Die Ursache wird gesucht, nachdem die Linie steht | Die Abweichung vom Normalzustand wird früh erkannt, und es bleibt Zeit zum Handeln |
| **Prozessergebnisse** | Auf die Messung warten, bevor reagiert wird | Das Ergebnis prognostizieren und die Bedingungen vorab anpassen |
| **Ursachenanalyse** | Eine Hypothese aus Zahlen und Diagrammen | Anlagenstruktur und Physik werden einbezogen, Ursachen in Rangfolge mit je einem Weg zur Überprüfung |
| **Modelle aktuell halten** | Jemand muss es bemerken, und der Austausch erfolgt von Hand | Nachlassen automatisch erkannt, erneutes Training folgt, Austausch automatisch oder nach Freigabe |
| **Ansichten und Berichte** | Ein Analysewerkzeug beschaffen, dann die Anbindung entwickeln | Boards, Widgets und Prüfberichte aus derselben Plattform |
| **Bestehende Systeme** | Ein neues System kollidiert mit dem, was Sie bereits betreiben | Es wird an Ihre bestehenden Systeme angebunden und erweitert sie (MES, FDC, EDS, VM, APC und dergleichen) |
| **Systemtopologie** | Eine geänderte Topologie bedeutet einen Neuaufbau | Auf einem Rechner beginnen und so weit ausbauen wie nötig — der Workflow bleibt derselbe |

**Ihre bestehende Analytik bleibt, wo sie ist.** FDC, VM, PdM und RCA werden nicht herausgelöst; darüber kommen **Auflösung, Algorithmen, Interpretation und Pflege** hinzu.

---

## Einsatzbereiche

Worauf sich eine Beurteilung bezieht, ist je nach Prozess verschieden — ein Los Wafer, ein einzelnes Teil, eine einzelne Charge oder ein Abschnitt eines durchlaufenden Materials. Alle vier werden abgedeckt.

| Prozessart | Einheit der Beurteilung | Beispiel |
|---|---|---|
| **Halbleiter und Display** | Los, Wafer, Die | Die Messung liegt Stunden entfernt; daher wird die Dicke allein aus Kammersensoren prognostiziert und das nächste Los korrigiert, bevor es läuft |
| **Diskrete Montage** — Automobil, Elektronik | Teil, Fertigungsauftrag | Die Messpunkte eines Türpaneels liegen auf der Zeichnung, werden gegen die Toleranz beurteilt und als Bericht ausgegeben |
| **Chargenfertigung** — Lebensmittel, Pharma, Chemie | Charge, Kontrollplan | Kontrollmerkmale werden je Charge aufgezeichnet, und eine Abweichung wird bis zur Korrekturmaßnahme und zur Unterschrift weitergeführt |
| **Kontinuierlich und Rolle-zu-Rolle** — Batterie, Werkstoffe | Rolle, Zeitintervall | Die Beladung der Elektrodenbeschichtung driftet zur Toleranzgrenze; daher wird der Düsenspalt vor der nächsten Rolle angepasst |

Unabhängig von der Prozessart trägt derselbe Aufbau auch **Anlagenzustand und Prognostik**, **zusammengeführte Anlagen- und Prozessdaten** sowie **Sicherheitsüberwachung**.

**Halbleiter und Display** — die Anlagendatenerfassung (EDA) läuft üblicherweise mit zehn- bis zwanzigtausend Punkten pro Sekunde; TSLoom nimmt auf einem Rechner der PC-Klasse 700.000 auf. Teilungen und Zusammenführungen von Losen werden als Genealogie festgehalten, um ein Problem zurückzuverfolgen; beurteilt wird auf Substratkoordinaten, und das Ergebnis wird als Bericht ausgegeben; ändert die Prozessregelung (APC) aufgrund einer Prognose eine Bedingung, bleibt dies in einem Verlauf erhalten, der sich nicht löschen lässt — der Messwert steht, sobald er eintrifft, neben der Prognose, sodass sie nachträglich geprüft werden kann. Wichtige Aufzeichnungen tragen eine elektronische Signatur, und wo reale Messtechnik parallel eingesetzt wird, wird ein Kalibrierregister geführt.

---

## Produkte, die damit zusammenarbeiten

| | Wann Sie es ergänzen |
|---|---|
| **VURT-X** | Die Diagnose muss die Anlage bewegen |
| **DeepVi** | Beurteilt wird anhand von Bildern oder Video |

Alle drei teilen **eine Anmeldung, einen Satz Berechtigungen, ein Board.** Eine Zeitreihenbeurteilung um eine visuelle Beurteilung zu ergänzen oder mit der Maschine darauf zu reagieren, erfordert keine zusätzliche Entwicklung. Zusammen bilden sie die **VCANUS Suite** — beginnen Sie mit dem, was Sie benötigen, und ergänzen Sie den Rest später, ohne den Aufbau zu ändern.

---

## Nächste Schritte

Sie müssen nicht alles ändern. Der Workflow, den Sie an einem Prozess erprobt haben, ist derselbe, der zum nächsten übergeht.

| | | |
|---|---|---|
| **1** | **Eignungsprüfung** | Wir klären gemeinsam, was jede Maschine liefern kann und wie weit die Anbindung reicht |
| **2** | **Probelauf** | Mit Ihren eigenen Daten, von der Erfassung bis zur Beurteilung — ein vollständiger Zyklus, unverändert ausgeführt |
| **3** | **Ein Prozess im Betrieb** | Der erprobte Workflow geht in Betrieb, und Sie weiten ihn Prozess für Prozess aus |

Für einen Probelauf — **sales@vcanus.com**

Architektur, Anbindungsumfang, gemessene Leistung und Validierung sind auf Anfrage als gesondertes Dokument erhältlich.
