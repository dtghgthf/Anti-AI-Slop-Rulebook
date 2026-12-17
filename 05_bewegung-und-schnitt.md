# 05 · Bewegung, Kamera und Schnitt

Gilt für: alle code-gerenderten Videos (16:9 und Social) sowie animierte Elemente in anderen Formaten.

**Grundsatz:** Jede Bewegung erzählt etwas. Sie zeigt einen Zustand, lenkt den Blick oder unterstreicht das gesprochene Wort. Bewegung, die nur Leere füllen soll, ist Slop.

---

### BW-01 · Lineare Bewegung und Standard-Easing · [KO]
- **Muster:** Konstante Geschwindigkeit (wirkt mechanisch) oder überall dieselbe symmetrische Standardkurve („ease-in-out“, „Easy Ease“). Laut School of Motion das erste Zeichen ungeübter Animation.
- **Stattdessen:** Jede Bewegung nutzt eine **benannte Kurve aus der Bewegungssprache** des Markenhandbuchs. Im Code keine Roh-Kurven (siehe Token-Linter in 09).

### BW-02 · Pauschales Federn · [W]
- **Muster:** Jedes Element federt beim Erscheinen nach, alles hüpft elastisch.
- **Stattdessen:** Überschwingen nur, wenn es etwas erzählt: eine Figur in Bewegung, ein kleiner Erfolg, eine Überraschung. Ruhige Inhalte bewegen sich ruhig.

### BW-03 · PowerPoint-Einblendung · [W]
- **Muster:** Jedes Element fährt mit gleicher Dauer und gleichem Versatz von unten ein und blendet dabei auf. Eine feine Federkurve ändert daran nichts: Von unten plus Aufblenden bleibt das Muster, auch wenn die Kurve aus unserer Bewegungssprache stammt.
- **Stattdessen:** Elemente kommen so, wie es zu ihnen passt, und im Rhythmus der Sprache. Manches ist einfach da.

### BW-04 · Deko-Bewegung · [KO]
- **Muster:** Dauerhaft pulsierende, schwebende oder rotierende Elemente; Partikel; Endlosschleifen ohne Bedeutung.
- **Stattdessen:** Was sich nicht verändert, steht still. Lebendigkeit entsteht durch Figuren und Sprache, nicht durch Wackeln.
- **Ausnahme:** Das bewusst festgelegte „Grundleben“ von Figuren (Atmen, Blinzeln), siehe BW-11.

### BW-05 · Schwebekamera · [W]
- **Muster:** Langsamer Zoom oder Drift auf jedem Standbild; ständiger Push-in; eine Kamera, die schwerelos durch den Raum gleitet. KI-Video wirkt laut mehreren Analysen genau dadurch „floaty“.
- **Stattdessen:** Kamerabewegung nur mit Anlass (neuer Fokus, Szenenwechsel) und innerhalb der Grenzen der Bewegungssprache.

### BW-06 · Retention-Editing · [KO]
- **Muster:** Zoom-Schnitte alle 1–3 Sekunden, Wackel-Effekte, Glitch, RGB-Versatz, Lichtlecks, Blitzer. Typisch für automatisierte „Faceless“-Kanäle.
- **Stattdessen:** Schnitte setzen auf Sinneinheiten und Sprechpausen. Aufmerksamkeit entsteht durch den Inhalt.

### BW-07 · Übergangs-Zoo · [KO]
- **Muster:** In einem Video kommen viele verschiedene Übergänge vor: Wischen, Drehen, Würfel, Zoom, Morph.
- **Stattdessen:** Wenige festgelegte Übergänge aus der Bewegungssprache, immer auf Sprechpausen gesetzt. Der harte Schnitt ist oft der beste.

### BW-08 · Typo-Gewitter · [KO]
- **Muster:** Schreibmaschinen-Effekt; Wort-für-Wort-Karaoke-Untertitel mit gelber Markierung, Pop-Animation und Emoji (der sogenannte Hormozi-Stil); Kinetic Typography, bei der jedes Wort fliegt.
- **Stattdessen:** Text erscheint im Sprechrhythmus, ruhig, in unserer Typografie. Untertitel siehe FO-02.

### BW-09 · Timing ohne Sprache · [KO]
- **Muster:** Ein Bild erscheint, bevor oder nachdem das Wort fällt; eine Bewegung hat keinen Bezug zum Gesagten.
- **Stattdessen:** **Audio zuerst.** Alle Zeitpunkte kommen aus der echten Aufnahme (Wortzeiten), nie geschätzt.

### BW-10 · Keine Ruhe · [W]
- **Muster:** Jede Sekunde ist bespielt. Keine Pause, kein Moment zum Nachdenken.
- **Stattdessen:** Ruhe einplanen, besonders nach Fragen an den Zuschauer. Pausen werden nicht mit Effekten gefüllt.

### BW-11 · Leblose oder mechanische Figuren · [W]
- **Muster:** Figuren stehen starr wie Puppen; oder sie atmen und blinzeln in exakt gleichem Takt (Loop-Leben); Lippen schließen sich nicht bei b, p und m; Körperhaltung passt nicht zum Gesagten.
- **Stattdessen:** Grundleben mit natürlicher Unregelmäßigkeit. Haltung und Mimik folgen dem Inhalt. Die Körperhaltung erzählt mit.

### BW-12 · Einheits-Dauern · [W]
- **Muster:** Jede Animation dauert gleich lang; kleine Elemente brauchen so lange wie große Szenenwechsel.
- **Stattdessen:** Dauer nach Gewicht und Bedeutung staffeln, aus festen Stufen der Bewegungssprache.

### BW-13 · Technische Unsauberkeit · [KO]
- **Muster:** Ruckeln durch falsche Bildrate; fehlende Bewegungsunschärfe bei schnellen Wegen; Elemente, die zwischen Szenen springen oder kurz aufblitzen; Aliasing an Kanten.
- **Stattdessen:** Vorschau in voller Bildrate prüfen; Szenenübergänge Bild für Bild kontrollieren.

### BW-14 · Stock-Intros · [KO]
- **Muster:** Partikel-Logo-Reveal, Countdown, Lichtstrahlen, Template-Stinger aus Vorlagenbibliotheken.
- **Stattdessen:** Ein eigenes, ruhiges Intro-Ritual aus unserer Formsprache, in jedem Video gleich.
