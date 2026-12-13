---
name: rueckforderung-gate
description: "Gate-Skill: Ist die irrtümliche Entgeltzahlung rückforderbar? Condictio indebiti (§ 1431 ABGB) vs. gutgläubiger Verbrauch (OGH-Linie, objektiver Maßstab); Beweislast; Teilbarkeit nach Zeitraum/Position. Kein deutsches Recht."
---

# Rückforderungs-Gate — Gate-Skill Entgelt-Überzahlung

## Fachlicher Anker

- **Normen (über RIS auflösen, `tools/ris_client.py`):** § 1431 ABGB (condictio indebiti — Rückforderung der irrtümlich zu viel bezahlten Leistung) — GNR 10001622; § 1437 ABGB (der Empfänger einer Nichtschuld gilt als redlicher oder unredlicher Besitzer, je nachdem er den Irrtum des Gebers kannte oder aus den Umständen vermuten musste) — GNR 10001622; § 1486 Z 5 ABGB (3-Jahres-Verjährung für Entgeltforderungen des Dienstnehmers und Vorschuss-Rückforderungen des Dienstgebers — analog auf die Übergenuss-Rückforderung angewendet) — GNR 10001622; § 1479 ABGB (allgemeine 30-jährige Regelverjährung — Kontrastnorm, nach der Linie hier **nicht** anwendbar) — GNR 10001622; § 328 ABGB (allgemeiner besitzrechtlicher Grundsatz zur Redlichkeitsvermutung — Norm des Beweislast-Rechtssatzes RS0010182 und Baustein der flankierenden Synthese unten) — GNR 10001622.
- **Kernsatz — objektiver Maßstab (RIS-Justiz RS0033826, Stamm OGH 4 Ob 42/69, 15.07.1969):** „Der gute Glaube (die Redlichkeit) beim Empfang und Verbrauch eines unrechtmäßigen Dienstbezuges (Übergenusses) wird nicht nur durch auffallende Sorglosigkeit ausgeschlossen; er ist vielmehr schon dann nicht mehr anzunehmen, wenn der Bedienstete — nicht nach seinem subjektiven Wissen, sondern objektiv beurteilt — an der Rechtmäßigkeit des ihm ausgezahlten Bezuges auch nur Zweifel hätte haben müssen." Linie lebendig bis 9 ObA 50/23b (2023) und 2 Ob 93/24a (2024).
- **Rückforderungsausschluss bei redlichem Verbrauch — Jud 33 neu (RIS-Justiz RS0010271, Stamm OGH Präs 1025/28, 23.04.1929):** „Die … auf Grund irrtümlicher Berechnung … ausbezahlten Beträge können in dem Falle redlichen Verbrauches nicht zurückgefordert werden." Linie mit 49 Entscheidungen, zuletzt 2 Ob 93/24a (2024).
- **Beweislast — eigener arbeitsrechtsspezifischer Rechtssatz (RIS-Justiz RS0010182, Stamm OGH 4 Ob 68/77, 03.05.1977, Normen § 328, § 1437 ABGB — RIS-verifiziert 2026-07-11):** „Der einen zu Unrecht ausgezahlten Dienstbezug rückfordernde Dienstgeber hat die Unredlichkeit des Dienstnehmers zu beweisen." Linie mit 16 Entscheidungen, arbeitsrechtlich u. a. 9 ObA 295/98t (T2: Provisionszahlungen), 8 ObA 68/04i, 9 ObA 168/13s, 8 ObA 9/16f, zuletzt 8 Ob 38/19z (2019).
- **Zusicherungs-Fall (OGH 8 ObA 9/16f, 27.04.2016 — Volltext-verifiziert 2026-07-11):** Dienstnehmerin erhielt ein Vielfaches des gebührenden Entgelts, fragte dreimal nach und erhielt jeweils die Zusicherung, die Zahlungen seien richtig — Gutgläubigkeit bejaht, Rückforderungsklage zur Gänze abgewiesen (Folgeentscheidung zu RS0033826, RS0010271 und RS0010182). Eine erfüllte Nachforschung mit DG-seitiger Bestätigung wahrt die Redlichkeit selbst bei auffallend überhöhter Zahlung.
- **(DE)-Kontrastwarnung:** Der deutsche Begriff „Entreicherung" (§ 818 Abs 3 BGB) ist **kein** österreichischer Rechtsbegriff und wird hier nicht verwendet. Österreichisch korrekt: **„keine echte Bereicherung bei gutgläubigem Verbrauch"** (Rationale zu Jud 33 neu, s. u.).
- **Quellenhygiene:** `references/quellenhygiene.md`, `references/zitierweise.md`, `references/ris-quellen.md`. Keine Geschäftszahl/RS-Nummer aus Modellwissen — nur RIS-verifizierte Fundstellen verwenden.

## Einsatzlage

Dieser Gate-Skill klärt die **entscheidende Weiche** der Vertikale: **Ist die vom Dienstgeber behauptete Entgelt-Überzahlung überhaupt rückforderbar, oder scheitert die Rückforderung am gutgläubigen Verbrauch des Dienstnehmers?** Er wird aktiv, nachdem `einstieg-entgelt` die Rückforderbarkeit als strittigen Punkt markiert hat. Das Gate prüft die zwei kumulativen Voraussetzungen der Jud-33-neu-Linie — **objektive Erkennbarkeit** der Überzahlung (Redlichkeit iSd § 1437 ABGB) und **tatsächlichen Verbrauch** — ordnet die Beweislast zu und beantwortet beides **getrennt pro betroffenem Zeitraum/Position**. Ergänzend prüft es, ob der Anspruch nicht bereits verjährt ist (eigenständige Schwelle, unabhängig vom gutgläubigen Verbrauch).

**Nicht für:** die Frage, ob die Erhöhung selbst vom Dienstgeber gewollt und damit vertraglich (schlüssig) zustande gekommen ist (→ `konkludente-erhoehung`); die betragsmäßige Brutto/Netto-Bemessung und Steuer-/SV-Folgen (→ `brutto-netto-steuer-sv`); die konkrete Rückzahlungsmechanik im Detail — Ratenmodell, Aufrechnung/Existenzminimum, Fristenlauf, Anerkenntnis (→ `rueckzahlung-modalitaeten`).

## Anspruchsgrundlage und Verhältnis der Normen

- **§ 1431 ABGB** ist die Anspruchsgrundlage: Wer irrtümlich eine Nichtschuld bezahlt, kann das Bezahlte zurückfordern (condictio indebiti).
- **§ 1437 ABGB** bestimmt die Rechtsfolge für den Empfänger: Er gilt als redlicher oder unredlicher „Besitzer" der Zahlung, je nachdem, ob er den Irrtum kannte oder aus den Umständen vermuten musste. Bei objektiv erkennbarem Irrtum **und** tatsächlichem Verbrauch schließt die Jud-33-neu-Linie (RS0010271) die Rückforderung aus.
- **Rationale (Beisatz T10, OGH 4 Ob 101/84):** „Die dem Jud 33 neu folgende Rechtsprechung wird nicht … mit einem gewissen Schuldmoment auf der Seite des Arbeitgebers begründet; ihr liegt vielmehr vornehmlich der Gedanke zugrunde, dass bei gutgläubigem Verbrauch des Mehrbezuges von einer echten Bereicherung des Arbeitnehmers nicht mehr gesprochen werden kann. § 1437 ABGB … gilt nicht nur für Ansprüche nach § 1431 ABGB, sondern ganz allgemein für sämtliche Kondiktionsansprüche." — tragend ist also **keine echte Bereicherung**, nicht ein Fehlverhalten des Dienstgebers.

## Erkennbarkeits-Prüftabelle (objektiver Maßstab)

RS0033826: Maßstab ist **objektiv** — schon „hätte zweifeln müssen" schadet der Redlichkeit, unabhängig vom tatsächlichen (subjektiven) Wissen des Dienstnehmers.

| Kriterium | Prüffrage | Spricht gegen Gutgläubigkeit (Erkennbarkeit bejaht) | Spricht für Gutgläubigkeit |
|---|---|---|---|
| **Höhe/Auffälligkeit des Sprungs** | Wie groß ist die Abweichung in % und €/Monat gegenüber dem bisherigen Fixum? | Unverhältnismäßig hoher Sprung — Beisatz T1 (OGH 5 Ob 33/69 zu RS0010271): „Keine Gutgläubigkeit bei unverhältnismäßiger Höhe des ausbezahlten Betrages." | Geringfügige, im Rahmen üblicher Schwankungen liegende Abweichung |
| **Abrechnungsbild inkl. Nachzahlungszeilen** | Ist die Überzahlung als gesonderte Nachzahlungs-/Korrekturzeile auf der Abrechnung ausgewiesen? | Gesonderte, auffällige Zeile — Analogie zu Beisatz T8 (OGH 4 Ob 108/81 zu RS0010271): „…wenn ihm eine beträchtliche Abfertigungssumme innerhalb weniger Tage zweimal in genau gleicher Höhe überwiesen wird" musste die Rechtmäßigkeit bezweifelt werden (dort: doppelt ausgezahlte Abfertigung; hier zur Analogie auf eine auffällige, gesondert ausgewiesene Nachzahlungszeile übertragen) | Unauffällige Einarbeitung ins laufende Fixum ohne Kennzeichnung |
| **Plausibilität aus Vertragslage** | Fällt die Erhöhung in einen Monat, in dem ohnehin eine vertraglich fällige variable Auszahlung (Bonus, KV-Erhöhung, Beförderung) zu erwarten war? | Kein plausibler Anlass ersichtlich, Erhöhung „aus heiterem Himmel" | Plausibler Anlass vorhanden, Erhöhung erscheint erwartbar |
| **Position/Einblick des Dienstnehmers** | Hat der Dienstnehmer aufgrund seiner Position (z. B. Personalverrechnung, Lohnbuchhaltung, Gehaltseinsicht als Führungskraft) besonderen Einblick in die eigene Gehaltsstruktur? | Einschlägige Fachkenntnis/Einblick erhöht den Sorgfaltsmaßstab | Kein besonderer Einblick, fachfremde Tätigkeit |
| **Hinweise des Dienstgebers** | Hat der Dienstgeber die Erhöhung ausdrücklich angekündigt, erläutert oder unter Vorbehalt gestellt? | Ausdrücklicher Hinweis/Vorbehalt lässt späteren gutgläubigen Verbrauch entfallen | Keine Kommunikation, Zahlung kommentarlos wie gewohnt; erst recht wahrt eine ausdrückliche **Zusicherung** der Richtigkeit auf Nachfrage die Redlichkeit — selbst bei auffallend überhöhter Zahlung (OGH 8 ObA 9/16f, 27.04.2016: dreimalige Nachfrage, jeweils Bestätigung; Rückforderung abgewiesen) |

**Ergebnis:** Je mehr Kriterien in der rechten Spalte liegen, desto eher bleibt die Redlichkeit (§ 1437 ABGB) bestehen. Ein einziges stark belastendes Kriterium (z. B. eine auffällige Nachzahlungszeile) kann die Erkennbarkeit für sich allein bereits begründen — Einzelfallwürdigung, keine Addition von Punkten.

## Verbrauch als zweite (eigenständige) Voraussetzung

Selbst wenn die Redlichkeit (kein Erkennbarkeits-Kriterium schlägt durch) zu bejahen ist, scheitert die Rückforderung nur, wenn der Mehrbezug **tatsächlich verbraucht** wurde:

- **Maßstab (Beisatz T6, OGH 4 Ob 36/78):** „Die irrtümlich erbrachte Leistung muss wenigstens wirtschaftlich gesehen die Funktion haben, dem Lebensunterhalt des Empfängers zu dienen; die rechtliche Konstruktion des Verhältnisses … ist nicht ausschlaggebend." Normaler laufender Lebensunterhalt genügt als Verbrauch — ein Nachweis einer außergewöhnlichen Verwendung ist **nicht** erforderlich.
- **Abgrenzung zum Vorschuss (RS0033749, Stamm OGH 4 Ob 92/72; RS0033892, Stamm OGH 9 ObA 1002/94):** Jud 33 neu gilt **nicht**, wenn die Zahlung bewusst und im Einvernehmen der Vertragsparteien gegen spätere Verrechnung geleistet wurde — Beispiele, je eigenem Rechtssatz zugeordnet: **„Überbrückungszahlungen"** (Beisatz T1 zu RS0033749, OGH 4 Ob 11/74) und **Provisionsaconto** (RS0033892, Stamm OGH 9 ObA 1002/94: „Provisionsaconto ist Vorschuss; der vereinbarten Rückzahlung der aconti kann 'gutgläubiger Verbrauch' nicht entgegengehalten werden"). Bei einer echten, unbemerkten Fixum-Erhöhung liegt nach Aktenlage typischerweise **keine** bewusste Vorschuss-Vereinbarung vor — diese Ausnahme greift dann nicht, und die Übergenuss-Linie (RS0010271/RS0033826) bleibt einschlägig. Im Einzelfall zu prüfen: Gibt es eine ausdrückliche Abrede über eine spätere Verrechnung?

## Beweislast (direkter Rechtssatz + flankierende Synthese)

Für die Beweislastverteilung im Übergenuss-Kontext existiert ein **eigener arbeitsrechtsspezifischer OGH-Rechtssatz** (RIS-verifiziert 2026-07-11; die frühere Annahme, es gebe nur den Syntheseweg, ist damit überholt):

- **RIS-Justiz RS0010182** (Stamm OGH 4 Ob 68/77, 03.05.1977, Normen § 328, § 1437 ABGB): „Der einen zu Unrecht ausgezahlten Dienstbezug rückfordernde Dienstgeber hat die Unredlichkeit des Dienstnehmers zu beweisen." Linie mit 16 Entscheidungen — arbeitsrechtlich u. a. 9 ObA 295/98t (T2: Provisionszahlungen), 8 ObA 68/04i, 9 ObA 168/13s, 8 ObA 9/16f (Zusicherungs-Fall, s. Prüftabelle), zuletzt 8 Ob 38/19z (2019). Beisatz T3 (OGH 6 Ob 18/99m): „Dabei ist es im Hinblick auf § 328 ABGB Sache des kondizierenden Klägers, die Unredlichkeit der Beklagten zu behaupten und zu beweisen."

Flankierend (nachrangig, weiterhin gültig) die bisherige Synthese:

- § 1437 ABGB qualifiziert den Empfänger ausdrücklich als „redlichen oder unredlichen **Besitzer**". Das legt die Anwendung des allgemeinen besitzrechtlichen Grundsatzes nahe, wonach nicht der Besitzer seine Redlichkeit, sondern der Gegner dessen Unredlichkeit zu beweisen hat — RIS-Justiz **RS0010185**, Stamm OGH 6 Ob 331/63, Norm § 328 ABGB (Besitz-/Ersitzungskontext, **nicht** arbeitsrechtsspezifisch).
- **Übertragen auf den Übergenuss-Fall (Synthese, kein Blindzitat):** Der Dienstgeber trägt die Beweislast dafür, dass der Dienstnehmer die Unrechtmäßigkeit der Überzahlung bei objektiver Beurteilung hätte erkennen müssen (Unredlichkeit iSd § 1437 ABGB).
- **Bestätigt durch externe Autorität (kein Primärrecht):** „Im Streitfall hat der/die Arbeitgeber:in die Beweislast zu tragen. Er muss die Umstände für das Nichtvorliegen der Gutgläubigkeit und damit die Unredlichkeit des/der Arbeitnehmers:in behaupten und beweisen." (WKO, „Rückforderung irrtümlicher Zahlungen", wko.at/entlohnung/rueckforderung-irrtuemlicher-zahlungen, Abrufdatum 2026-07-08 — **externe Autorität, kein Primärrecht**.)
- Für den **Verbrauch** selbst enthält die Linie keine gesonderte, davon abweichende Beweislastregel — Ausgangspunkt bleibt dieselbe Redlichkeitsvermutung zugunsten des Dienstnehmers.

## Teilbarkeit nach Zeitraum/Position

Das Gate ist **nicht pauschal** für die gesamte Überzahlung zu beantworten, sondern **getrennt pro betroffenem Zeitraum bzw. Position** — jede Auszahlung durchläuft Erkennbarkeit und Verbrauch für sich:

- Eine **auffällige, gesondert ausgewiesene Nachzahlungszeile** (z. B. rückwirkende Einmalzahlung über mehrere Monate) kann für sich genommen die Erkennbarkeitsschwelle überschreiten (Analogie T8) — insoweit ggf. rückforderbar.
- Die **unauffällige, in das laufende Fixum eingearbeitete Erhöhung** in den Folgemonaten kann für sich genommen nicht erkennbar gewesen sein — insoweit ggf. gutgläubig verbraucht.
- **Ergebnis:** Ein gemischtes Gate ist möglich — ein Teilzeitraum/eine Position rückforderbar, ein anderer nicht. Jede Periode ist gesondert zu dokumentieren (Betrag, Sprunghöhe, Abrechnungsbild, Datum).

## Ergänzende Schwelle: Verjährung

Auch bei erkennbarer Überzahlung und (noch) vorhandener Bereicherung scheitert die Rückforderung, wenn der Anspruch bereits verjährt ist — unabhängig vom gutgläubigen Verbrauch. **OGH 26.11.1997, 9 ObA 157/97x** (Volltext-verifizierte Folgeentscheidung — laut `leit` kein eigener RS-Stamm, aber tragende Begründung im Volltext): Der auf § 1431 ABGB gestützte Anspruch verjährt **nicht** nach der allgemeinen 30-jährigen Frist des § 1479 ABGB, sondern **analog** nach der 3-jährigen Frist des § 1486 Z 5 ABGB (die auch die Rückforderung von Vorschüssen durch den Dienstgeber erfasst) — Begründung: ein Bereicherungsanspruch aus einem „Geschäft des täglichen Lebens", das für Arbeitsverhältnisse „keineswegs untypisch" ist und dem Vorschuss-Rückforderungsanspruch „nicht unähnlich". Fristenlauf, Berechnung und Verfall im Detail → Skill `rueckzahlung-modalitaeten`.

## Sofort-Triage

| Frage | Prüfpunkt | Konsequenz |
|---|---|---|
| **Sprung in % und €/Monat sichtbar?** | Abweichung vom bisherigen Fixum in absoluten und relativen Zahlen berechnen | Deutlicher Sprung spricht für Erkennbarkeit (T1) |
| **Nachzahlungszeile auf der Abrechnung?** | Lohnzettel/Abrechnungshistorie auf gesonderte Korrektur-/Nachzahlungszeilen prüfen | Gesonderte Zeile spricht für Erkennbarkeit; unauffällige Einarbeitung dagegen |
| **Plausibler Anlass (variable Auszahlung, KV-Erhöhung, Beförderung)?** | Vertragslage und Zeitpunkt der Erhöhung mit sonstigen fälligen Ereignissen abgleichen | Plausibler Anlass schwächt Erkennbarkeit; „aus heiterem Himmel" stärkt sie |
| **Hinweis/Vorbehalt des Dienstgebers?** | Schriftverkehr, Ankündigungen, Gehaltsgespräche prüfen | Ausdrücklicher Hinweis lässt gutgläubigen Verbrauch entfallen |
| **Bereicherung noch vorhanden?** | Wurde der Mehrbezug laufend für den Lebensunterhalt verbraucht, oder ist er (teilweise) noch vorhanden (z. B. angespart)? | Verbrauch für Lebensunterhalt genügt (T6); noch vorhandene Bereicherung bleibt rückforderbar |

## Zwei Ausgänge (Gate-Ergebnis)

| Ausgang | Voraussetzung | Konsequenz | Weiterleitung |
|---|---|---|---|
| **A — gutgläubig verbraucht** | Erkennbarkeit verneint (Redlichkeit iSd § 1437 ABGB bejaht) **und** tatsächlicher Verbrauch für den Lebensunterhalt **und** Anspruch nicht bereits ausnahmsweise anders zu beurteilen | Rückforderung scheitert (ganz oder für den betroffenen Teilzeitraum); jedes Angebot des Dienstgebers (Teil-Erlass, Vergleich) ist **reine Verhandlungsmasse**, kein Rechtsanspruch | `anschluss-routing` |
| **A — verjährt (unabhängig von der Erkennbarkeit)** | Anspruch bereits verjährt (3 Jahre analog § 1486 Z 5 ABGB, OGH 9 ObA 157/97x, s. u.) — **selbst wenn** die Erkennbarkeit zu bejahen wäre und kein gutgläubiger Verbrauch vorliegt | Rückforderung scheitert an der Verjährungseinrede, **ebenfalls** Ausgang A; die Frage der Erkennbarkeit muss dann nicht mehr entschieden werden | `anschluss-routing` |
| **B — rückforderbar** | Erkennbarkeit bejaht (mindestens ein Kriterium schlägt durch) **oder** kein tatsächlicher Verbrauch (Bereicherung noch vorhanden) **und** Anspruch nicht verjährt | Frage verschiebt sich auf Höhe und Modalitäten der Rückzahlung | `brutto-netto-steuer-sv` (Höhe/Steuer-SV) **und** `rueckzahlung-modalitaeten` (Umsetzung) |

Alle Ausgänge sind **pro Zeitraum/Position** getrennt zu dokumentieren — ein Fall kann in Teil A (ggf. aus zwei verschiedenen Gründen) und Teil B zerfallen (s. Teilbarkeit oben). Ein Fall „erkennbar, aber verjährt" fällt damit **eindeutig** unter Ausgang A (Rückforderung scheitert), nur eben an der Verjährung statt am gutgläubigen Verbrauch.

## Risiko-Ampel

- 🔴 **Auffällige Nachzahlungszeile, kein plausibler Anlass, Fachkenntnis/Einblick des Dienstnehmers vorhanden** — Erkennbarkeit hoch wahrscheinlich zu bejahen; Rückforderung droht in voller Höhe durchzugehen, sofern die Bereicherung (teilweise) noch vorhanden ist.
- 🟠 **Gemischtes Bild:** auffällige Nachzahlungszeile gefolgt von unauffälliger laufender Erhöhung — Teilbarkeit zwingend prüfen (getrennte Beurteilung pro Zeitraum, s. o.), nicht pauschal entscheiden.
- 🟠 **Verjährungsfrist (3 Jahre analog § 1486 Z 5 ABGB) läuft in Kürze ab oder ist streitig** — Fristenlauf sofort sichern → `rueckzahlung-modalitaeten`.
- 🟢 **Geringe, unauffällige Erhöhung, kein Hinweis des Dienstgebers, laufend für den Lebensunterhalt verbraucht, kein besonderer Einblick des Dienstnehmers** — gutgläubiger Verbrauch spricht stark gegen Rückforderung (Ausgang A).

## Anschluss-Skill-Router

| Wenn der Fall trägt … | dann Skill | Erwartung |
|---|---|---|
| Die Erhöhung könnte vom Dienstgeber tatsächlich gewollt gewesen sein (mehrfach, über Zeit, ohne Vorbehalt) | `konkludente-erhoehung` | Abgrenzung Übergenuss vs. schlüssig vereinbarte Erhöhung |
| Gate-Ergebnis B — Steuer-/SV-Folgen der Rückzahlung oder eines (Teil-)Erlasses klären | `brutto-netto-steuer-sv` | Brutto/Netto-Bemessung, Lohnsteuer-/SV-Korrektur, Erlass-Falle |
| Gate-Ergebnis B — Höhe steht fest, Umsetzung (Raten/Aufrechnung/Frist) klären | `rueckzahlung-modalitaeten` | Ratenmodell, Existenzminimum, Verjährung/Verfall, Anerkenntnis-Warnung |
| Gate-Ergebnis A, oder Weiterleitung nach Abschluss des Gates | `anschluss-routing` | Nächsten Schritt außerhalb des Plugins benennen |

Vorrangig das **Gate-Ergebnis** klären — ohne geklärte Rückforderbarkeit ist jede Steuer-/SV- oder Modalitäten-Berechnung verfrüht.

## Judikatur-Anker (Such-Wegweiser, kein Blindzitat)

Zur Laufzeit ausführen — **keine GZ aus Modellwissen behaupten**, nur RIS-geliefertes übernehmen:

- **Objektiver Maßstab:** `python3 tools/ris_client.py volltext "JJR_19690715_OGH0002_0040OB00042_6900000_001"` → RIS-Justiz RS0033826, OGH 4 Ob 42/69 (15.07.1969). Linie lebendig bis 9 ObA 50/23b (2023) und 2 Ob 93/24a (2024).
- **Rückforderungsausschluss / Jud 33 neu:** `python3 tools/ris_client.py volltext "JJR_19290423_OGH0002_000PRA01025_2800000_001"` → RIS-Justiz RS0010271, OGH Präs 1025/28 (23.04.1929). Beisätze: T1 (OGH 5 Ob 33/69, unverhältnismäßige Höhe), T6 (OGH 4 Ob 36/78, Verbrauch = Lebensunterhalt genügt), T8 (OGH 4 Ob 108/81, Doppelzahlung), T10 (OGH 4 Ob 101/84, Rationale keine echte Bereicherung). Linie zuletzt 2 Ob 93/24a (2024).
- **Abgrenzung Vorschuss:** `python3 tools/ris_client.py volltext "JJR_19721205_OGH0002_0040OB00092_7200000_001"` → RIS-Justiz RS0033749, OGH 4 Ob 92/72 (05.12.1972); ergänzend RS0033892, OGH 9 ObA 1002/94 (16.03.1994, Provisionsaconto).
- **Beweislast (arbeitsrechtsspezifisch, direkt):** `python3 tools/ris_client.py volltext "JJR_19770503_OGH0002_0040OB00068_7700000_001"` → RIS-Justiz RS0010182, OGH 4 Ob 68/77 (03.05.1977), Normen § 328, § 1437 ABGB; Linie bis 8 Ob 38/19z (2019).
- **Zusicherungs-Fall:** `python3 tools/ris_client.py volltext "JJT_20160427_OGH0002_008OBA00009_16F0000_000"` → OGH 8 ObA 9/16f (27.04.2016) — Volltext-verifizierte Folgeentscheidung zu RS0033826/RS0010271/RS0010182.
- **Beweislast-Synthesebaustein (flankierend):** `python3 tools/ris_client.py volltext "JJR_19640212_OGH0002_0060OB00331_6300000_001"` → RIS-Justiz RS0010185, OGH 6 Ob 331/63 — allgemeiner Besitzrechts-Grundsatz (§ 328 ABGB), **nicht** arbeitsrechtsspezifisch; kombiniert mit § 1437 ABGB zur Synthese (s. o.).
- **Verjährung:** `python3 tools/ris_client.py volltext "JJT_19971126_OGH0002_009OBA00157_97X0000_000"` → OGH 9 ObA 157/97x (26.11.1997) — Volltext-verifizierte Folgeentscheidung (kein eigener RS-Stamm laut `leit`), tragende Begründung: analoge 3-Jahres-Frist § 1486 Z 5 ABGB statt § 1479 ABGB.
- **Aktualität (Pflicht vor Übernahme älterer Entscheidungen):** `python3 tools/ris_client.py aktualitaet ABGB 1437 --seit 1969-07-15`; `python3 tools/ris_client.py aktualitaet ABGB 1486 --seit 1997-11-26`.

## Hinweis

Dieser Skill ist Gate, nicht Entscheidung. Er stellt fest, ob und in welchem Umfang eine Rückforderung dem Grunde nach besteht, und leitet weiter. Quellenhygiene nach `references/quellenhygiene.md`, Zitierform nach `references/zitierweise.md`. Das Mandat führen Sie; der Skill liefert die Karte.
