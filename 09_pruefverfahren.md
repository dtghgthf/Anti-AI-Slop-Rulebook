# 09 · Prüfverfahren

Wie der Katalog im Alltag wirkt: an welchen Stellen geprüft wird, was automatisch geht und was nur ein Mensch beurteilen kann.
Fertige Prüfwerkzeuge liegen diesem Repo noch nicht bei. Bis dahin gelten die Checklisten von Hand.

---

## Gates im Produktionsablauf

Kein Projekt geht in die nächste Phase, bevor das Gate bestanden ist. Bestanden heißt: alle **[KO]** erfüllt, alle **[W]** behoben oder im Projektstatus begründet.

| Gate | Wann | Geprüft gegen | Wie |
|---|---|---|---|
| **1 · Inhalt** | Briefing steht | 02 (IN) | Generik-Test, Zielgruppe, nächster Schritt, Quellenliste angelegt |
| **2 · Text** | Skript bzw. Posttext steht | 01 (TX), 02 (IN) | Text-Checker, dann laut lesen, dann Frische-Augen-Lesung |
| **3 · Assets** | Neue Assets nötig | 04 (AS), 08 (RE) | Pflichtprozess für KI-Assets, Register-Eintrag |
| **4 · Bild** | Storyboard bzw. Layout steht | 03 (VD), 04 (AS), 07 (FO) | Kontaktbogen aller Schlüsselbilder neben den Referenzen; Token-Linter; Kontrast |
| **5 · Bewegung und Ton** | Vorschau steht | 05 (BW), 06 (TO) | Vorschau einmal mit, einmal ohne Ton; Lautheitsmessung |
| **6 · Abnahme** | Vor Veröffentlichung | alle | Volle Checkliste unten, Frische-Augen-Abnahme |

---

## Automatisch prüfbar (Werkzeuge noch nicht enthalten)

| Prüfung | Grundlage | Regeln |
|---|---|---|
| **Text-Checker:** Phrasen und Muster finden, Treffer mit Regel-ID und Fundstelle ausgeben | `bannliste.yaml`, Bereich `text` | TX, IN-03 bis IN-06, IN-08, FO-01 |
| **Anrede-Prüfung:** du- und Sie-Formen zählen, Mischung melden | Logik im Checker | TX-29 |
| **Token-Linter:** im Code nur Farben, Schriften, Kurven und Dauern aus den Marken-Tokens | `bannliste.yaml`, Bereich `code` | VD-01, VD-02, VD-06, VD-08, VD-15, BW-01 |
| **Kontrast:** alle Text-Hintergrund-Paare der Tokens gegen WCAG AA | Tokens | VD-10 |
| **Typografie:** gerade Anführungszeichen, fehlende geschützte Leerzeichen | Muster | VD-05 |
| **Lautheit:** integrierte Lautheit und True Peak gegen den Zielwert | Messung der fertigen Tonspur | TO-07 |
| **Untertitel:** Untertiteltext gegen das freigegebene Skript | Abgleich | FO-02 |
| **Asset-Register:** jedes verwendete Asset hat einen vollständigen Eintrag | Register | AS-14, RE-02 |

**Umgang mit Treffern:** Jeder Treffer wird behoben oder im Projektstatus als „geprüft, kein Verstoß“ mit kurzer Begründung vermerkt. Treffer werden nicht durch Synonyme „weggeschrieben“ (Prinzip 8).

---

## Nur menschlich prüfbar

- **Substanz:** Sagt das Stück etwas, das die Zielgruppe weiterbringt? (IN-01, IN-10)
- **Echtheit:** Gibt es mindestens ein konkretes Detail aus echter Erfahrung? (TX-28)
- **Timing-Gefühl:** Passt die Bewegung zur Stimme, gibt es Ruhe? (BW-09, BW-10)
- **Stimme:** Klingt es gesprochen oder vorgelesen? (TO-02)
- **Stimmigkeit:** Sieht es aus, als käme es aus unserem Haus? (AS-12, FO-08)

**Frische-Augen-Regel:** Wer produziert hat, sieht die eigenen Defaults nicht mehr. Deshalb nimmt das ganze Team ab: Alle sehen das Stück, freigegeben ist es, wenn niemand einen K.-o.-Einwand hat und **mindestens eine Person außer der produzierenden** die Checkliste durchgegangen ist.

**Referenz-Regel:** Geprüft wird immer neben freigegebenen Referenzbeispielen (die besten bisherigen Stücke). Was schlechter ist als die Referenz, geht nicht raus.

---

## Abnahme-Checkliste (Gate 6)

Für den Projektstatus jedes Stücks kopieren.

**Inhalt**
- [ ] Generik-Test bestanden: unverkennbar unser Ansatz (IN-01)
- [ ] Alle Fakten mit Quelle, keine Neuromythen (IN-02, IN-03)
- [ ] Keine Heilsversprechen, keine Therapie-Anmutung, keine toxische Positivität (IN-04, IN-05)
- [ ] Strukturelle Hindernisse nicht als persönliches Versagen dargestellt (IN-04)
- [ ] Endet mit einem konkreten, kleinen, machbaren Schritt (IN-10)
- [ ] Titel und Hook halten, was sie versprechen (IN-11, FO-01)

**Text**
- [ ] Text-Checker ohne offene Treffer (TX)
- [ ] Laut gelesen, ohne zu stolpern (TX-27)
- [ ] Mindestens ein echtes, konkretes Detail (TX-28)
- [ ] Anrede einheitlich, Begriffe aus dem Glossar (TX-29, TX-11)

**Bild**
- [ ] Nur Marken-Tokens, Token-Linter ohne Treffer (VD)
- [ ] Ein Gedanke und höchstens ein Akzent pro Bild (VD-04, VD-09)
- [ ] Kontrast und Typografie geprüft (VD-05, VD-10)
- [ ] Alle Assets im Register und freigegeben (AS-14, RE-02)
- [ ] Figuren identisch mit dem Modellblatt, kein Stilbruch (AS-11, AS-12)
- [ ] Keine Pseudo-Schrift, keine Artefakte in 100 % (AS-06, AS-07)

**Bewegung und Ton**
- [ ] Alle Bewegungen mit benannten Kurven, keine Deko-Bewegung (BW-01, BW-04)
- [ ] Timing aus der Aufnahme, Ruhe vorhanden (BW-09, BW-10)
- [ ] Menschliche Stimme, gesprochen statt vorgelesen (TO-01, TO-02)
- [ ] Musik und Geräusche sparsam, lizenziert, Pegel gemessen (TO-04 bis TO-07)
- [ ] Einmal am Stück mit Ton und einmal ohne Ton angesehen

**Format und Recht**
- [ ] Formatregeln eingehalten (FO)
- [ ] Untertitel vorhanden und gegen das Skript geprüft (FO-02)
- [ ] AI Act und Lizenzen geprüft (RE-01, RE-03)
- [ ] Checkliste durchgegangen von (nicht die produzierende Person): ________ am ________
- [ ] Das ganze Team hat das Stück gesehen, kein K.-o.-Einwand offen

---

## Technikproben und Zwischenstände

Was jemand zu sehen bekommt, wirkt wie ein Entwurf, auch wenn es nur Technik prüfen soll. Für Proben, Skizzen und Testrenderings gilt deshalb:

- **Vorher das Kapitel lesen,** wie bei jedem Stück.
- **Neutral oder geprüft.** Eine Technikprobe sieht aus wie ein Testbild: Graustufen, Raster, Messmarken, beschriftet mit dem, was geprüft wird. Zeigt sie Farben, Schriften oder Bewegungen, die nach Gestaltung aussehen, durchläuft sie vorher die Gates 4 und 5.
- **Keine Gestaltung nebenbei.** Solange das Markenhandbuch Farbe, Schrift und Bewegung nicht festlegt, wählt sie niemand für eine Probe. Aus älteren Projekten wird nichts ungeprüft übernommen.

Gerade Technikproben rutschen leicht in den Ausweich-Look (VD-20) und in die PowerPoint-Einblendung (BW-03), weil niemand bei ihnen auf die Gestaltung achtet.

---

## Pflege des Katalogs

- Wer in einer Feedback-Runde ein neues Slop-Muster entdeckt, trägt es mit Datum ins Änderungsprotokoll der `README.md` ein und ergänzt Regel und Bannliste.
- Einmal im Quartal: Bannliste gegen neue Recherche abgleichen, denn die typischen Muster verschieben sich mit jeder Modellgeneration.
- Regeln, die nur Falsch-Treffer erzeugen, werden geschärft, nicht stillschweigend ignoriert.
