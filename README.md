# Anti-AI-Slop-Rulebook

Die Grundregel lautet: **kein AI Slop.** Dieser Katalog legt fest, was als Slop gilt und wie man ihn verhindert. Er gilt für jedes Format und für alle, die Inhalte erstellen, ob Mensch oder KI-Werkzeug.

Markenhandbuch, Glossar, Asset-Register und Projektstatus meinen die Dokumente des eigenen Projekts. Sie liegen diesem Repo nicht bei.

Stand: 2026-12-17 · Version 1.4

---

## Was Slop ist

Den Begriff hat Simon Willison 2024 bekannt gemacht und mit Spam verglichen: Inhalt, den niemand bestellt hat und der gedankenlos erzeugt wurde. Merriam-Webster wählte „slop“ zum Wort des Jahres 2025 und beschreibt damit digitale Inhalte geringer Qualität, die meist in großer Menge mit KI erzeugt werden. Eine formale Definition gibt es bis heute nicht.

**Unsere Arbeitsdefinition:** Slop ist Inhalt mit glatter Oberfläche und wenig Substanz, der aus **Voreinstellungen statt Entscheidungen** entsteht. Er wirkt generisch und überpoliert, man könnte ihn beliebig austauschen, und er könnte von jedem stammen.

Ob dabei KI im Spiel war, ist für diese Definition egal. Es zählt, ob ein Mensch bewusst entschieden und geprüft hat. Ein KI-Asset, das kuratiert, nachbearbeitet und freigegeben wurde, ist kein Slop. Ein von Hand geschriebener Text voller Floskeln ist es sehr wohl.

---

## Die acht Prinzipien

Die Prinzipien sind positive Pflichten. Sie gehen jeder Bannliste vor.

1. **Autorschaft statt Default.** Jede sichtbare Entscheidung (Schrift, Farbe, Bewegung, Wort) lässt sich begründen. Prüffrage: „Wer hat das entschieden, und warum?“
2. **Spezifisch statt generisch.** Echte Situationen unserer Zielgruppe, konkrete Beispiele, echte Zahlen mit Quelle. Ein Satz, der in jedem beliebigen Coaching-Video stehen könnte, fliegt raus.
3. **Substanz vor Politur.** Erst steht die Aussage, dann kommt die Form.
4. **Weniger, aber gewollt.** Ein Gedanke pro Bild oder Folie, ein Akzent pro Bild. Ruhe ist erlaubt.
5. **Konsistenz ist Marke.** Eine Formsprache über alle Formate. Abweichungen nur bewusst und begründet.
6. **Ehrlichkeit.** Keine Heilsversprechen, keine erfundenen Belege, offener Umgang mit KI als Werkzeug.
7. **Menschliche Stimme.** Immer.
8. **Keine Kosmetik.** Bannlisten entfernen Symptome. Wer gegen eine Regel verstößt, fasst den Gedanken neu und tauscht nicht bloß Wörter. Sonst entstehen neue Muster: Wikipedia beobachtet, dass neuere Sprachmodelle den Gedankenstrich meiden und dafür Kommaketten bilden. Das ist nur der nächste Tell.

---

## Schweregrade

| Kürzel | Bedeutung | Umgang |
|---|---|---|
| **[KO]** | K.-o.-Kriterium | Blockiert jede Freigabe. Keine Ausnahmen. Falsch-Treffer eines Prüfwerkzeugs werden im Projektstatus als „geprüft, kein Verstoß“ mit Begründung vermerkt. |
| **[W]** | Warnung | Nur erlaubt mit schriftlicher Begründung im Projektstatus („bewusst, weil …“). |
| **[H]** | Hinweis | Bewusst prüfen. Häufung ist das eigentliche Signal. |

---

## Kapitel

| Datei | IDs | Gilt für |
|---|---|---|
| `01_text-und-sprache.md` | TX-01 bis TX-29 | Skripte, Posttexte, Folientexte, Arbeitsblätter |
| `02_inhalt-und-substanz.md` | IN-01 bis IN-11 | Aussagen, Belege, Fachlichkeit, Haltung |
| `03_visuelles-design.md` | VD-01 bis VD-20 | Videoframes, Posts, Karussells, PDFs |
| `04_bilder-und-assets.md` | AS-01 bis AS-14 | Figuren, Illustrationen, Fotos, Icons, Musik als Asset |
| `05_bewegung-und-schnitt.md` | BW-01 bis BW-14 | Animation, Kamera, Übergänge, Timing |
| `06_ton-und-stimme.md` | TO-01 bis TO-08 | Stimme, Musik, Geräusche, Mischung |
| `07_formate.md` | FO-01 bis FO-08 | Besonderheiten je Format |
| `08_recht-und-transparenz.md` | RE-01 bis RE-06 | AI Act, Lizenzen, Herkunft, Datenschutz |
| `09_pruefverfahren.md` | – | Gates, Checklisten, was automatisch geprüft wird |
| `bannliste.yaml` | verweist auf IDs | Maschinenlesbare Phrasen und Muster für den Text- und Code-Checker |
| `quellen.md` | – | Recherchequellen |

Jede Regel ist gleich aufgebaut: **ID und Name**, **Schweregrad**, **Muster** (woran man es erkennt, mit typischen Beispielen) und **Stattdessen**. Wo es hilft, stehen zusätzlich ein eigenes **Beispiel**, ein **Warum** oder eine **Ausnahme** dabei.

---

## So benutzen wir den Katalog

- **Beim Erstellen:** das passende Kapitel vorher lesen, nicht erst beim Prüfen.
- **Beim Prüfen:** die Gates in `09_pruefverfahren.md` durchlaufen.
- **Beim Feedback:** immer mit ID, z. B. „Szene 2, 0:14: BW-05, Kamera driftet ohne Anlass.“
- **Bei Unklarheit:** Prinzip 1 fragen. Kann niemand begründen, warum etwas so ist, ist es vermutlich ein Default.

## Grenzen des Katalogs

- **Tells sind Indizien.** Auch Menschen schreiben „Darüber hinaus“, und nicht jeder KI-Text zeigt die Muster. Für uns spielt das keine Rolle: Wir meiden die Muster, weil das Publikum sie als Slop wahrnimmt, ganz gleich, wer sie erzeugt hat.
- **Die Muster wandern.** Mit jeder Modellgeneration verschieben sich die typischen Wörter und Satzbauten. Der Katalog ist deshalb ein lebendes Dokument.
- **Ein sauberer Text kann trotzdem leer sein.** Die Substanzprüfung (Kapitel 02) geht jeder Floskelsuche vor.

## Änderungsprotokoll

| Datum | Version | Änderung |
|---|---|---|
| 2026-12-06 | 1 | Katalog angelegt: Recherche (siehe `quellen.md`) |
| 2026-12-06 | 1.1 | Team-Abnahme in der Frische-Augen-Regel (09), feste Markenstimme (TO-01) |
| 2026-12-06 | 1.2 | Bannliste BW-01 erfasst CSS-Kurven-Schlüsselwörter und eingebaute GSAP-Kurven |
| 2026-12-07 | 1.3 | Neue Regel VD-20 (Ausweich-Look „warm editorial“), VD-01, VD-13 und BW-03 geschärft, Bannliste VD-20, Abschnitt zu Technikproben in 09 |
| 2026-12-17 | 1.4 | Erste öffentliche Fassung: projektinterne Verweise entfernt, Beispiele in 01 und 02 neutral gefasst, Bannliste VD-20 auf belegte Farbwerte gekürzt |

## Lizenz

Das Rulebook steht unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Du darfst es nutzen, verändern und weitergeben, auch kommerziell. Nenne dabei „Anti-AI-Slop-Rulebook“ von [dtghgthf](https://github.com/dtghgthf/Anti-AI-Slop-Rulebook) als Quelle, verlinke die Lizenz und kennzeichne Änderungen.
