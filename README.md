# Pottery-kiln-firing-schedule-planner

**Ofenglut Brennplaner** – eine Web-App, mit der du Brennpläne für den Elektroofen erstellst und den Brand live verfolgst. Für Steingut und Steinzeug, passend zu Wandstärke und Glasur.

*Web app for planning pottery kiln firings (user interface and guide in German).*

![Brennplan mit Kurve, Segmenten und Kennwerten](docs/bilder/01-brennplan.png)

## Was die App kann

- **Brennplan erstellen** für Schrühbrand, Glasurbrand und Einbrand, abhängig von Tonart, Wandstärke und Glasur
- **PID-Programm (C / T)** ausgeben und eingeben, die Umrechnung in °C/h läuft in beide Richtungen
- **Live-Brennverlauf** mit Soll, Ist, Abweichung und Prognose
- **Brandarchiv** für fertige Brände, mit Export als CSV oder JSON
- **Ton-Rechner** für gedrehte Gefäße: Tongewicht, Größe und Füllvolumen nach dem Brand aus dem Querschnitt
- **Datensicherung**: alle Pläne, Brände, Suchen und Gefäßformen in einer Datei sichern und wiederherstellen
- **Orton-Kegel** 022 bis 13 als Bild und Tabelle
- **Stromverbrauch und Kosten** schätzen
- **KI-Suche** nach Ton und Glasur mit Brennkurve und Materialeigenschaften (optional, braucht einen eigenen API-Schlüssel)

## Starten

Die App ist eine einzige Datei. Du musst nichts installieren.

1. Oben auf dieser Seite auf **Code → Download ZIP** klicken und die Datei entpacken.
2. `index.html` doppelklicken. Sie öffnet sich im Browser.

Internet brauchst du nur für die KI-Suche und die Schriftarten. Ohne Verbindung zeigt die App Ersatzschriften.

---

## Anleitung

### 1. Brennplan erstellen

<img src="docs/bilder/02-eingaben.png" alt="Eingabefelder für Ton und Glasur" width="300" align="right">

Trag links deine Ware ein:

1. **Tonart** wählen und den **Brennbereich** vom Tonhersteller eintragen.
2. **Wandstärke** an der dicksten Stelle angeben. Dickere Ware wird langsamer aufgeheizt.
3. **Brandart** wählen: Schrühbrand, Glasurbrand oder Einbrand.
4. **Glasurtyp** wählen. Endtemperatur, Haltezeit und Abkühlung werden vorgeschlagen und lassen sich ändern.
5. Wenn du nach Kegel brennst, wähl den **Orton-Kegel**. Er setzt die Endtemperatur.
6. Unter **Ofen** die maximale Leistung und den Strompreis eintragen.

Rechts siehst du sofort die Kurve, die Dauer, den passenden Kegel und den geschätzten Verbrauch. Die gestrichelte Linie zeigt den **Quarzsprung bei 573 °C**.

In der Tabelle **Segmente** kannst du Rate, Ziel und Haltezeit von Hand anpassen. Achtung: Eine Änderung links im Formular erzeugt den Plan neu.

Mit **Speichern** legst du den Plan ab, mit **Im Live-Verlauf verwenden** geht es weiter zum Brand.

<br clear="right">

### 2. PID-Regler programmieren

![PID-Programm mit C- und T-Werten](docs/bilder/03-pid.png)

Unter dem Brennplan stehen die Werte für deinen Regler:

| Wert | Bedeutung |
|---|---|
| C1 | Starttemperatur |
| T1 | Zeit von C1 bis C2 |
| C2 | nächste Temperatur |
| T2 | Zeit von C2 bis C3, und so weiter |

- Zwei gleiche C-Werte hintereinander sind eine **Haltezeit**.
- Änderst du hier einen Wert, rechnet die App die Segmente in °C/h um, und umgekehrt.
- Die Zeit gibt es in Minuten oder als Stunden:Minuten.
- Die **Endkennung** steht beim letzten T, zum Beispiel `-121` oder `0`. Welchen Wert dein Regler erwartet, steht in seiner Anleitung.

### 3. Brand live verfolgen

![Live-Brennverlauf mit Messwerten und Prognose](docs/bilder/04-live.png)

1. **Brennplan** auswählen und auf **Plan übernehmen** klicken.
2. **Startzeitpunkt** und **Starttemperatur** eintragen. Kennst du den Start nicht, lass das Feld leer. Die App schätzt ihn aus der Temperatur.
3. Während des Brands die **aktuelle Temperatur** eintragen und auf **Messwert hinzufügen** klicken. Für frühere Werte gibst du die Uhrzeit mit an.

Du siehst Soll und Ist, die Abweichung, den Verzug, das voraussichtliche Ende und ab wann du den Ofen öffnen kannst.

> Die App liest den Ofen nicht aus und steuert ihn nicht. Die Messwerte trägst du selbst ein.

### 4. Fertigen Brand speichern

![Brandarchiv mit gespeichertem Brand](docs/bilder/05-archiv.png)

Gib unter **Verlauf speichern** einen Namen und Notizen zum Ergebnis ein. Der Brand erscheint danach im **Brandarchiv**. Dort kannst du ihn ansehen, drucken oder als CSV (Excel) und JSON exportieren.

Mit **Neuen Brand beginnen** startest du den nächsten.

### 5. Orton-Kegel

![Blick ins Schauloch mit drei Kegeln](docs/bilder/06-kegel.png)

Stell die Ofentemperatur ein, und du siehst, wie Leitkegel, Brennkegel und Wächterkegel im Ofen stehen würden. **Aus Brennplan** übernimmt die Werte deines Plans.

Kegel messen Wärmearbeit, also Temperatur und Zeit. Darum zählen auch die Rate der letzten 100 °C und die Haltezeit.

![Tabelle aller Kegel](docs/bilder/07-kegeltabelle.png)

### 6. KI-Suche

![Suche nach Ton und Glasur](docs/bilder/08-ki-suche.png)

1. Ton und Glasuren mit Hersteller und Name eintragen, dazu Wandstärke und Brandart.
2. **Mit KI suchen** sucht im Netz nach Herstellerdaten. **Ohne KI schätzen** rechnet offline mit Richtwerten je Tonart. Das Bild zeigt diese Schätzung.
3. Ergebnis prüfen und mit **In Brennplan übernehmen** in den Planer holen.

Du bekommst auch eine Einschätzung der fertigen Ware, zum Beispiel Wasseraufnahme, Dichtheit und Spülmaschineneignung:

![Eigenschaften der fertigen Ware](docs/bilder/10-eigenschaften.png)

**API-Schlüssel:** Für „Mit KI suchen“ brauchst du einen eigenen Schlüssel aus der [Anthropic Console](https://console.anthropic.com/). Jede Suche kostet Geld, je nach Modell und Websuche meist einige Cent.

- Der Schlüssel wird unverschlüsselt in deinem Browser gespeichert und nur an Anthropic geschickt.
- Trag ihn nicht an fremden oder gemeinsam genutzten Computern ein.
- Schreib ihn nie in die Datei `index.html`, wenn du sie weitergibst.

### 7. Helles und dunkles Design

Der Knopf oben rechts wechselt zwischen **Automatisch**, **Tageslicht** und **Glutnacht**.

![Dunkles Design Glutnacht](docs/bilder/09-glutnacht.png)

### 8. Alles sichern und wiederherstellen

![Datensicherung mit geöffneter Vorschau](docs/bilder/11-sicherung.png)

Die Karte **Datensicherung** findest du unten im Tab **Brennplan erstellen**.

1. **Alles sichern** lädt eine Datei mit allen Plänen, Bränden, Suchen, Gefäßformen und Einstellungen herunter.
2. **Wiederherstellen** öffnet so eine Datei und zeigt zuerst, was darin steckt. Erst **Jetzt wiederherstellen** übernimmt die Daten.

- Gespeicherte Pläne, Brände, Suchen und Formen werden ergänzt, nichts wird gelöscht. Was schon da ist, kommt nicht doppelt.
- Gibt es einen Plan oder eine Form mit gleichem Namen, aber anderen Werten, bleiben beide. Der Eintrag aus der Datei heißt dann „… (Sicherung)“.
- Liegt derselbe Brand oder dieselbe Suche in zwei Ständen vor, bleibt der zuletzt gespeicherte.
- Mit dem Häkchen ersetzt du auch den aktuellen Plan, den laufenden Brand, die Form im Ton-Rechner und die Einstellungen.
- Der API-Schlüssel ist nicht in der Datei. Trag ihn auf einem neuen Rechner neu ein.

### 9. Ton-Rechner für gedrehte Gefäße

![Querschnitt einer Schale mit Tongewicht und Füllvolumen](docs/bilder/12-ton-rechner.png)

Der Rechner ermittelt aus dem Querschnitt, wie viel weichen Ton du brauchst und wie groß das Gefäß nach dem Brand ist.

1. **Vorlage** wählen, zum Beispiel Becher, Müslischale, Teller oder Vase.
2. Festlegen, ob die Größenangaben für **feucht gedreht** oder **fertig gebrannt** gelten. Mit „fertig gebrannt“ gibst du die Wunschgröße ein und siehst, wie groß du drehen musst.
3. **Form anpassen**: Punkte am rechten Rand ziehen oder Höhe und Durchmesser in die Tabelle eintragen. Ein Doppelklick in die Zeichnung setzt einen neuen Punkt.
4. **Wandstärke**, **Bodenstärke** und bei Bedarf den **Fußring** eintragen.
5. **Trocken- und Brennschwindung** aus dem Datenblatt deines Tons übernehmen. Steht dort nur die Gesamtschwindung, trag sie bei Brennschwindung ein und setz die Trockenschwindung auf 0.
6. **Zugabe** fürs Abdrehen und das Gewicht von Henkeln ergänzen.

Du bekommst das Gewicht des weichen Tons, alle Abmessungen feucht und gebrannt sowie das Füllvolumen nach dem Brand, randvoll und bis zu deiner Füllhöhe. Die gestrichelte Linie zeigt die jeweils andere Größe.

Die **Dichte** des weichen Tons ist mit 2,0 g/cm³ vorbelegt. Genauer wird es, wenn du einen Würfel von 5 × 5 × 5 cm wiegst und die Gramm durch 125 teilst.

---

## Wo deine Daten liegen

Pläne, Brände, Suchen und Gefäßformen speichert die App **nur in deinem Browser** (localStorage). Das heißt:

- Ein anderer Browser oder ein anderes Gerät sieht sie nicht.
- Wenn du die Website-Daten im Browser löschst, sind sie weg.
- Verschiebst du `index.html`, kann der Browser die Daten getrennt behandeln.

Sichere deine Daten deshalb regelmäßig über **Alles sichern** (siehe Abschnitt 8).

## Grenzen und Sicherheit

- Alle Werte sind **Richtwerte**. Angaben der Hersteller von Ton, Glasur und Ofen haben Vorrang.
- **Stromverbrauch** und **Abkühlzeit** sind Modellwerte. Beim Verbrauch sind etwa ±30 % Abweichung möglich.
- Schafft der Ofen eine Rate nicht, warnt die App. Die angezeigte Dauer berücksichtigt das nicht.
- **Tongewicht und Füllvolumen** hängen von Schwindung, Tondichte und Zugabe ab. Die Vorgaben sind Richtwerte, nimm besser die Werte aus dem Datenblatt deines Tons.
- Die **Kegeltemperaturen** sind Richtwerte. Maßgeblich ist die aktuelle Tabelle von Orton.
- Ob ein Gefäß für Lebensmittel geeignet ist, kann die App nicht feststellen. Das klärt nur die Herstellerangabe oder ein Labortest.
- Lass den Ofen während des Brands nicht unbeaufsichtigt und verlass dich nicht allein auf die App.
- Teste einen neuen Plan zuerst mit Probestücken.

## Technik

Eine HTML-Datei mit CSS und JavaScript, ohne Build-Schritt. Von außen lädt sie die Schriftarten (Google Fonts) und bei der KI-Suche das Anthropic-SDK (jsDelivr).

## Lizenz

Copyright (C) 2026 LOXZ

Dieses Programm ist freie Software unter der **GNU General Public License, Version 3** (GPLv3). Du darfst es nutzen, verändern und weitergeben, wenn du weitergegebene Fassungen unter derselben Lizenz und mit Quellcode bereitstellst. Es gibt keine Gewährleistung. Maßgeblich ist der vollständige Text in der Datei [LICENSE](LICENSE).
