# 04 · Bilder und Assets

Gilt für: Figuren, Illustrationen, Requisiten, Hintergründe, Icons, Fotos, Texturen und Musik, sobald sie als Asset in die Engine kommen.

**Hausregel:** Assets dürfen KI-generiert oder menschgemacht sein. KI-Assets durchlaufen aber immer den Pflichtprozess am Ende dieses Kapitels. Ein KI-Bild, das direkt aus dem Generator ins Video wandert, ist Slop.

**Grundsatz:** Ein Asset wird einmal sorgfältig gebaut und dann oft verwendet. Nie wird pro Szene neu generiert.

---

## Generische KI-Ästhetik

Diese Merkmale sind die „Defaults“ der Bildgeneratoren. Sie fallen auch ohne Fehler sofort auf.

### AS-01 · Plastikhaut · [KO]
- **Muster:** Wachsige, porenlose, glänzende Haut; Gesichter wie mit Beauty-Filter; zu schön, alterslos und symmetrisch.
- **Stattdessen:** In Illustrationen: Gesichter aus dem festen Figurenmodell. In Fotos: keine KI-Personen (siehe RE-01).

### AS-02 · HDR-Glanz · [KO]
- **Muster:** Übersättigte Farben, leuchtende Lichter, hochgedrehter Kontrast; jede Fläche gleich detailreich und scharf, kein Fokuspunkt.
- **Stattdessen:** Farben auf die Marken-Tokens zurückführen. Ein Fokuspunkt, ruhiger Rest.

### AS-03 · Licht-Defaults · [W]
- **Muster:** Goldene Stunde in jeder Szene, warmes Gegenlicht ohne Grund, Hintergrundunschärfe (Bokeh), wo keine Kamera sie erzeugen würde.
- **Stattdessen:** Licht ist Teil der Formsprache und wird dort festgelegt. In flacher Illustration meist: kein simuliertes Licht.

### AS-04 · Stockfoto-Komposition · [W]
- **Muster:** Motiv exakt mittig, frontal, statisch; Person lächelt in die Kamera.
- **Stattdessen:** Komposition nach Raster und Bildaussage, Figuren in Handlung statt in Pose.

### AS-05 · Generator-Stile · [KO]
- **Muster:** Der Pixar- oder Knete-3D-Look; der „Ghibli-Filter“; isometrische 3D-Icons; **Corporate Memphis** (flache Menschen mit langen, biegsamen Gliedmaßen, kleinen Köpfen, ohne Gesicht, in bunten Farben, seit etwa 2017 allgegenwärtig in Tech-Firmen); der typische malerische Midjourney-Look.
- **Warum Slop:** Diese Stile sind die Mitte der Trainingsdaten. Wer sie nutzt, sieht aus wie alle.
- **Stattdessen:** Ein eigener, im Markenhandbuch festgelegter Zeichenstil. KI darf zuarbeiten, das Ergebnis wird auf diesen Stil gebracht.

---

## Artefakte

### AS-06 · Anatomie und Objekte · [KO]
- **Muster:** Falsche Anzahl Finger, verschmolzene Hände, Zähne als Fläche, ungleiche Pupillen, asymmetrischer Schmuck; Objekte, die ineinanderlaufen; Dinge ohne Funktion (Stuhl mit drei Beinen in falscher Perspektive, Kabel, die im Nichts enden).
- **Stattdessen:** Prüfung in 100 % Vergrößerung. Hände und Objekte im Zweifel von Hand nachzeichnen.

### AS-07 · Pseudo-Schrift im Bild · [KO]
- **Muster:** Kauderwelsch, das wie Schrift aussieht: auf Schildern, Buchrücken, Bildschirmen, Tassen, Plakaten.
- **Stattdessen:** Generierte Schrift immer entfernen. Text im Bild entsteht nur im Code-Rendering, in unserer Schrift.

### AS-08 · Physik und Licht · [KO]
- **Muster:** Schatten in verschiedene Richtungen; Spiegelungen, die nicht passen; Perspektive, die innerhalb eines Bildes bricht.
- **Stattdessen:** Prüfen, korrigieren oder verwerfen.

### AS-09 · Hintergrund-Matsch · [W]
- **Muster:** Sich wiederholende Textur-Kacheln, verschwommene Statisten mit Fehlern, Details, die bei genauem Hinsehen keinen Sinn ergeben.
- **Stattdessen:** Hintergründe reduziert und bewusst gebaut.

### AS-10 · Vektor-Tells · [KO]
- **Muster:** Mit dem Nachzeichner automatisch vektorisierte Blobs statt sauber konstruierter Formen; wackelige oder wechselnde Linienstärken; tausende unnötige Ankerpunkte; nicht trennbare Ebenen, sodass nichts animiert werden kann.
- **Stattdessen:** Assets für die Animation werden sauber aufgebaut: konstante Linienstärke laut Spezifikation, benannte Ebenen, getrennte Teile mit Drehpunkten (rigbar).

---

## Konsistenz und Herkunft

### AS-11 · Figuren-Drift · [KO]
- **Muster:** Eine Figur sieht in jeder Szene ein bisschen anders aus: Proportionen, Frisur, Kleidung, Farben, Gesichtsform. Typisch, wenn Figuren pro Szene neu generiert werden.
- **Stattdessen:** Jede Figur wird **einmal** definiert, mit Modellblatt (Ansichten, Proportionen, Farben) und Rig. In Videos wird sie nur über Posen und Mimiken aus diesem Rig verwendet.

### AS-12 · Stilbruch · [KO]
- **Muster:** Ein Asset flach, eines 3D, eines aquarelliert, eines fotografisch, alles in einem Bild oder einer Serie.
- **Stattdessen:** Ein Stil für alle Assets. Neue Assets werden gegen die freigegebenen Referenzen geprüft.

### AS-13 · Bild-Klischees · [W]
- **Muster:** Händeschütteln; Glühbirne für Ideen; Puzzleteile; Person auf dem Gipfel mit erhobenen Armen; Sonnenaufgang; Zielscheibe mit Pfeil; Treppe mit Pfeil nach oben; Wegweiser an der Gabelung; Sprung über eine Lücke; Rakete; Schachfigur; Pflanze, die aus Münzen wächst; Person am Laptop im Café; lachendes, gemischtes Team vor dem Whiteboard.
- **Achtung:** Themen wie Lernen, Beruf und Veränderung ziehen diese Bilder magnetisch an. Berg, Treppe und Weg sind dort die naheliegendsten Metaphern.
- **Stattdessen:** Eine Metapher nur mit eigener, konkreter Umsetzung, die etwas erklärt. Noch besser ist eine echte Alltagssituation statt einer Metapher.

### AS-14 · Fehlende Herkunft · [KO]
- **Muster:** Ein Asset liegt im Projekt, aber niemand weiß, woher es stammt, mit welchem Werkzeug es entstand oder unter welchen Bedingungen es genutzt werden darf.
- **Stattdessen:** Eintrag im Asset-Register (siehe RE-02), bevor das Asset irgendwo verwendet wird.

---

## Pflichtprozess für KI-Assets

1. **Generieren:** Prompt nennt Stil, Formsprache und Farbbezug aus dem Markenhandbuch. Keine Prompts „im Stil von …“ lebender Künstler oder Marken (RE-04).
2. **Kuratieren:** Aus vielen Varianten eine auswählen. Begründen, warum diese.
3. **Nachbearbeiten:** Nachzeichnen oder sauber vektorisieren; Farben auf die Marken-Tokens setzen; Linien auf die Spezifikation bringen; generierte Schrift entfernen; Ebenen trennen und benennen.
4. **Prüfen:** Gegen AS-01 bis AS-14, einmal in 100 % und einmal in der tatsächlichen Ausgabegröße, neben den freigegebenen Referenz-Assets.
5. **Freigeben:** Ein Mensch aus dem Team gibt frei, nie ein KI-Werkzeug.
6. **Registrieren:** Eintrag im Asset-Register mit Werkzeug und Version, Datum, Prompt, Nutzungsbedingungen des Werkzeugs, Bearbeitungsschritten und Freigabe.

Erst danach darf das Asset in einem Projekt verwendet werden.
