---
name: brutto-netto-steuer-sv
description: "Höhe- und Steuer-/SV-Schicht der Rückabwicklung: Brutto- oder Netto-Bemessung (Prüfpunkt — keine OGH-Linie, nur externe Autorität), Lohnsteuer-Rückabwicklung (§ 16 Abs 2 EStG als DG-Pflicht, § 77 Aufrollung, Jahressechstel-Nebenwirkung) und SV-Korrektur (§ 44/§ 45 ASVG Höchstbeitragsgrundlagen-Effekt, § 69 ASVG) sowie die Erlass-Falle (§ 25 EStG — vollständig offen, Steuerberater-Prüfpunkt). Kein deutsches Recht."
---

# Brutto-Netto-Steuer-SV — Höhe und Abgaben-Rückabwicklung

## Fachlicher Anker

- **Normen (über RIS auflösen, `tools/ris_client.py`):** § 1431 ABGB (condictio indebiti — Anspruchsgrundlage, dem Grunde nach bereits durch `rueckforderung-gate` geklärt; hier nur die **Bemessung/Höhe** dieses Anspruchs) — GNR 10001622; § 16 Abs 2 EStG (Erstattung/Rückzahlung von Arbeitslohn als Werbungskosten — Gesetzeswortlaut live verifiziert) — GNR 10004570; § 77 Abs 3 EStG (Aufrollungsbefugnis des Dienstgebers im laufenden Kalenderjahr — Gesetzeswortlaut live verifiziert) — GNR 10004570; § 77 Abs 5 EStG (15.-Februar-Frist für die Aufrollung von Vorjahres-Bezügen — Gesetzeswortlaut live verifiziert; Nachbar-Tatbestand, Übertragbarkeit auf Übergenuss-Rückzahlungen Prüfpunkt, s. u.) — GNR 10004570; § 67 EStG (Jahressechstel für sonstige Bezüge — Prüfpunkt, keine Rechenregel) — GNR 10004570; § 25 EStG (Einkünfte aus nichtselbständiger Arbeit, „Bezüge und Vorteile aus einem … Dienstverhältnis" — allgemeiner Tatbestand verifiziert; die **spezifische** Anwendung auf einen Rückforderungs-Erlass ist **vollständig offen**, s. u.) — GNR 10004570; § 44 ASVG (allgemeine Beitragsgrundlage) — GNR 10008147; § 45 Abs 1 ASVG (Höchstbeitragsgrundlage — Gesetzeswortlaut live verifiziert) — GNR 10008147; § 69 Abs 1 ASVG (Rückforderung ungebührlich entrichteter Beiträge — Gesetzeswortlaut live verifiziert) — GNR 10008147.
- **Live-Verifizierung in dieser Sitzung (2026-07-08, per direktem Normtext-Abruf, RIS `NormDokument.wxe`), ergänzend zum Memo `testakten/lohnzahlung/ris-recherche.md`:**
  - **§ 16 Abs 2 EStG** (Wortlaut, unverändert zum Memo-Stand): „Zu den Werbungskosten zählt auch die Erstattung (Rückzahlung) von Einnahmen, sofern weder der Zeitpunkt des Zufließens der Einnahmen noch der Zeitpunkt der Erstattung willkürlich festgesetzt wurde. Steht ein Arbeitnehmer in einem aufrechten Dienstverhältnis zu jenem Arbeitgeber, dem er Arbeitslohn zu erstatten (rückzuzahlen) hat, so hat der Arbeitgeber die Erstattung (Rückzahlung) beim laufenden Arbeitslohn als Werbungskosten zu berücksichtigen." → Satz 2 ist **gesetzliche Pflicht des Dienstgebers** (nicht bloße Praxisempfehlung) und darf als **Primärrecht** zitiert werden.
  - **§ 77 Abs 3 EStG** (Wortlaut): „Der Arbeitgeber kann im laufenden Kalenderjahr von den zum laufenden Tarif zu versteuernden Bezügen durch Aufrollen der vergangenen Lohnzahlungszeiträume die Lohnsteuer neu berechnen." → Die **grundsätzliche Aufrollungsbefugnis** des Dienstgebers im selben Kalenderjahr ist damit **Primärrecht**.
  - **§ 77 Abs 5 EStG** (Wortlaut): „Werden Bezüge für das Vorjahr bis zum 15. Februar ausgezahlt, kann der Arbeitgeber durch Aufrollen der Lohnzahlungszeiträume des Vorjahres die Lohnsteuer neu berechnen." → Die **15.-Februar-Frist** ist damit selbst **Primärrecht**, aber ein Nachbar-Tatbestand (Vorjahres-Bezüge), nicht deckungsgleich mit der Übergenuss-Rückzahlung — s. Abschnitt „§ 77 Abs 3 EStG — Aufrollung durch den Dienstgeber" unten.
  - **§ 45 Abs 1 ASVG** (Wortlaut): „Die allgemeine Beitragsgrundlage, die im Durchschnitt des Beitragszeitraumes … auf den Kalendertag entfällt, darf die Höchstbeitragsgrundlage nicht überschreiten."
  - **§ 69 Abs 1 ASVG** (Wortlaut): „Zu Ungebühr entrichtete Beiträge können, soweit im folgenden nichts anderes bestimmt wird, zurückgefordert werden. Das Recht auf Rückforderung verjährt nach Ablauf von fünf Jahren nach deren Zahlung."
  - **`aktualitaet ESTG 16 --seit 2020-01-01`** meldet: „geltende Fassung in Kraft seit 2025-12-24 (BGBl I 97/2025)". **Live-Gegenprüfung:** Der oben zitierte Abs-2-Wortlaut ist der am 2026-07-08 tatsächlich abgerufene, aktuell geltende Text — deckungsgleich mit dem Memo-Stand vom selben Tag. Keine erkennbare inhaltliche Abweichung für Abs 2.
- **(DE)-Kontrastwarnung:** **§ 25 EStG (DE)** (deutsches Einkommensteuergesetz) regelt dort den **Veranlagungszeitraum** — ein völlig anderes Thema; der deutsche „Vorteil aus dem Dienstverhältnis" wäre systematisch eher bei **§ 19 EStG (DE)** zu suchen. Für Österreich gilt **ausschließlich** § 25 EStG 1988 (Einkünfte aus nichtselbständiger Arbeit, „Bezüge und Vorteile aus einem … Dienstverhältnis", Abs 1 Z 1 lit a). **Keine deutsche Erlass-/Sanierungsgewinn-Dogmatik zu § 25 EStG (DE) oder verwandten Vorschriften des deutschen EStG importieren** — für die hier offene Frage (Erlass als Vorteil aus dem Dienstverhältnis) existiert nach dieser Recherche **keine** übertragbare, verifizierte österreichische Antwort (s. Abschnitt „Erlass-Falle").
- **Quellenhygiene:** `references/quellenhygiene.md`, `references/zitierweise.md`, `references/ris-quellen.md`. Keine Geschäftszahl/RS-Nummer aus Modellwissen; externe Autoritäten (WKO/ÖGK/BMF) ausdrücklich als solche kennzeichnen, nie als Primärrecht ausgeben.

## Einsatzlage

Dieser Skill übernimmt, **nachdem** `rueckforderung-gate` die Rückforderbarkeit dem Grunde nach bejaht hat (Gate-Ausgang B): Er klärt die **Höhe** der Rückzahlung und ihre steuerliche/sozialversicherungsrechtliche Rückabwicklung — brutto oder netto, Lohnsteuer-Korrektur, SV-Korrektur inklusive Höchstbeitragsgrundlagen-Effekt, und die Falle eines (Teil-)Erlasses als steuerpflichtiger Vorteil. Ergebnis ist eine ausfüllbare Rechentabelle plus ein Verhandlungsziel-Textbaustein.

**Nicht für:** die Rückforderbarkeit dem Grunde nach (gutgläubiger Verbrauch, Verjährung) → `rueckforderung-gate`; die Abgrenzung Übergenuss vs. schlüssig vereinbarte Erhöhung → `konkludente-erhoehung`; die konkrete Umsetzung der Rückzahlung (Ratenmodell, Aufrechnung/Existenzminimum, Fristenlauf, Anerkenntnis-Falle) → `rueckzahlung-modalitaeten`; die Erstellung von Steuererklärungen, Lohnzetteln oder eine verbindliche Steuerauskunft — das ist **immer** Sache der Steuerberatung/Lohnverrechnung, dieser Skill liefert nur die Prüfpunkte dafür.

**Abzugrenzen — ein ANDERER Anspruch:** Die WKO-Seite „Rückforderung von Lohnsteuer" behandelt **nicht** die hier gegenständliche Übergenuss-Rückforderung, sondern den **Regressanspruch des Dienstgebers** gegenüber dem Arbeitnehmer für vom Finanzamt nachgeforderte Lohnsteuer (Haftungsschuld, systematisch § 82 EStG — von dieser Quelle selbst **nicht** ausdrücklich benannt, nicht live verifiziert, hier nur zur Abgrenzung erwähnt). Beide Ansprüche nicht vermischen.

## Brutto oder Netto — Bemessungsgrundlage (Prüfpunkt, KEINE gesicherte Rechtslage)

**Kein OGH-Fund.** Zur Frage, ob der zivilrechtliche Bereicherungsanspruch (§ 1431 ABGB) brutto oder netto bemessen wird, wurden in der zugrundeliegenden Recherche **12 verschiedene Suchvarianten** bei `--gericht OGH` ausprobiert (u. a. „Rückforderung brutto", „Nettolohn Rückzahlung", „Lohnsteuerabzug Rückforderung", „Übergenuss brutto netto") — **alle 0 Treffer**. Der einzige geprüfte Near-Hit (RS0063809, 8 Ob 27/88) betrifft eine insolvenzrechtliche Lohnsteuer-Haftungsforderung und ist **nicht einschlägig**.

- **Einzige verfügbare Quelle — externe Autorität, kein Primärrecht; OGH-Judikatur nicht auffindbar (Stand 2026-07-08):** WKO, „Rückforderung irrtümlicher Zahlungen" (wko.at/entlohnung/rueckforderung-irrtuemlicher-zahlungen, Abrufdatum 2026-07-08). Beispielrechnung: „Es ist ein Monatsgehalt von € 1.200,- brutto vereinbart. Irrtümlich zahlt der/die Arbeitgeber:in einmalig ein Gehalt von € 2.000,- brutto aus. Der/die Arbeitnehmer:in ist um den Differenzbetrag von € 800,- brutto bereichert."
- **Ergänzend (dieselbe Quellenfamilie, enger Anwendungsbereich):** WKO, „Erstattung von Urlaubsentgelt – Abgabenrechtliche Behandlung" (Seiten-Stand 31.01.2025, Abrufdatum 2026-07-08) beschreibt für den **Analogiefall Urlaubsentgelt** einen konkreten Buchungsmechanismus („Bruttorückforderung [Minusbetrag] beitragsfrei" bei Austritt; Berücksichtigung beim laufenden Arbeitslohn im aufrechten DV). WKO bestätigt diese Mechanik **nicht ausdrücklich** für den allgemeinen Übergenuss-Fall (nur plausible, nicht bestätigte Übertragung).
- **Konsequenz für die Praxis:** Die Brutto-Bemessung ist **Verhandlungs-/Prüfpunkt**, keine feststehende Rechtslage. Vor jedem Anerkenntnis oder Vergleich: erneute, ggf. anders formulierte RIS-Suche versuchen; bis dahin die Brutto-Forderung des Dienstgebers **nicht unwidersprochen** als Rechenbasis akzeptieren, sondern als Ausgangsposition behandeln, die über die Steuer-/SV-Effekte unten (insbesondere den Höchstbeitragsgrundlagen-Effekt) korrigiert werden kann.

## Lohnsteuer-Rückabwicklung

### § 16 Abs 2 EStG — Rückzahlung von Arbeitslohn als Werbungskosten (Primärrecht)

Satz 1 erfasst die Rückzahlung von Einnahmen allgemein („Erstattung [Rückzahlung] von Einnahmen"); **Satz 2** verpflichtet den Dienstgeber im **aufrechten** Dienstverhältnis zum selben Arbeitgeber, die Rückzahlung **beim laufenden Arbeitslohn als Werbungskosten zu berücksichtigen** — das ist **gesetzliche Pflicht**, kein Entgegenkommen. Das ist der zentrale Hebel für die Verhandlung (s. Rechentabelle unten).

- **Progressions-/Timing-Effekt (systematische Folge, keine gesondert zitierte Einzelquelle):** Der Dienstnehmer wurde die Überzahlung zum **damaligen** Grenzsteuersatz versteuert; die Entlastung über § 16 Abs 2 EStG wirkt erst **im Jahr der Rückzahlung**, zu dessen (ggf. abweichendem) Grenzsteuersatz. Bei Rückzahlung im selben Kalenderjahr wie der Zufluss lässt sich dieser Effekt über die Aufrollung (§ 77 Abs 3 EStG, s. u.) weitgehend neutralisieren; bei Rückzahlung in einem **späteren** Kalenderjahr bleibt eine Differenz zwischen dem seinerzeit versteuerten und dem später entlasteten Betrag möglich.
- **Nach Beendigung des Dienstverhältnisses zu diesem Arbeitgeber:** Berücksichtigung nur im Rahmen der **Veranlagung** durch das Finanzamt — dieser Teil ist **nur** über LStR-/WKO-Praxis belegt (direkter LStR-Randzahl-Volltext war per WebFetch nicht abrufbar — PDF zu groß, HTML-Segmentseite JS-gerendert), **nicht** Gesetzeswortlaut. Als Praxisregel, nicht als Primärrecht zitieren.

### § 77 Abs 3 EStG — Aufrollung durch den Dienstgeber

Die **grundsätzliche Befugnis** des Dienstgebers, im laufenden Kalenderjahr die Lohnsteuer der vergangenen Lohnzahlungszeiträume durch Aufrollen neu zu berechnen, ist **Gesetzeswortlaut** (s. o., live verifiziert). Erfolgt die Rückzahlung **im selben Kalenderjahr** wie die irrtümliche Auszahlung, kann der Dienstgeber damit den Progressions-/Timing-Effekt weitgehend beheben.

- **Fristen — differenziert nach Primärrecht und externer Autorität:** Die **15.-Februar-Frist** hat einen **eigenen Primärrechts-Anker**: **§ 77 Abs 5 EStG** (Wortlaut, live verifiziert): „Werden Bezüge für das Vorjahr bis zum 15. Februar ausgezahlt, kann der Arbeitgeber durch Aufrollen der Lohnzahlungszeiträume des Vorjahres die Lohnsteuer neu berechnen." Das ist aber ein **Nachbar-Tatbestand** — er regelt die Aufrollung von **Vorjahres-Bezügen** (Zufluss im Folgejahr bis 15.2.), nicht ausdrücklich die hier gegenständliche **Übergenuss-Rückzahlung**; die Übertragbarkeit dieser Frist auf den Übergenuss-Fall bleibt **Prüfpunkt**, nicht automatisch gedeckt. Die **31.-Mai-Nachfrist** bleibt dagegen **ausschließlich** über WKO-Sekundärquellen belegt („Sonstige Bezüge – Steuerliche Behandlung" bzw. „… FAQ", Abrufdatum 2026-07-08) und dort **nur im Kontext von Prämien-Nachzahlungen** dokumentiert — **kein** Gesetzeswortlaut. Vor Fristenberechnung im Übergenuss-Fall mit dem Lohnverrechner/Steuerberater gegenprüfen.

### § 67 EStG — Jahressechstel-Nebenwirkung (Prüfpunkt, KEINE Rechenregel)

Die überhöhten laufenden Bezüge haben in den betroffenen Monaten das Jahressechstel (§ 67 Abs 2 EStG) mit aufgebläht. Die Rückabwicklung der Überzahlung kann daher **nachträglich** die begünstigte Besteuerung von Sonderzahlungen (13./14. Gehalt) in diesem Zeitraum verschieben oder in Frage stellen. Dies ist **ausschließlich als Prüfpunkt** zu behandeln — der Skill behauptet **keine** Berechnungsformel dafür, welche Sonderzahlung in welchem Umfang betroffen ist; das ist Sache der Lohnverrechnung/Steuerberatung im Einzelfall.

## SV-Korrektur

### § 44 ASVG — Beitragsgrundlagenkorrektur

Grundlage: „Grundlage für die Bemessung der allgemeinen Beiträge … ist … der im Beitragszeitraum gebührende … Arbeitsverdienst" (§ 44 Abs 1 ASVG). Stellt sich die Fixum-Erhöhung als irrtümlich heraus, ist die Beitragsgrundlage für die betroffenen Zeiträume rückwirkend zu berichtigen — **soweit** nicht der Höchstbeitragsgrundlagen-Effekt (unten) greift.

### § 45 Abs 1 ASVG — Höchstbeitragsgrundlagen-Effekt (Rechenregel mit Norm-Bezug, KEINE zitierte Judikatur)

Die allgemeine Beitragsgrundlage **darf die Höchstbeitragsgrundlage (HBGl) nicht überschreiten** (Wortlaut oben). Daraus folgt als **eigenständige Ableitung aus dem Beitragsrecht** (nicht durch eine zitierte Entscheidung, sondern durch den Normwortlaut selbst getragen):

> **Lag das vertraglich geschuldete Fixum bereits ohne die irrtümliche Überzahlung über der monatlichen HBGl, dann fiel auf den (weiteren) Überzahlungsteil ohnehin keine SV-Pflicht an.** SV-seitig gibt es auf diesen Teil **nichts rückabzuwickeln** — die „Brutto"-Forderung des Dienstgebers (s. o.) ist entsprechend zu prüfen und ggf. zu korrigieren: Sie darf nicht unbesehen so hoch angesetzt werden, wie ausgezahlt wurde, wenn ein Teil der Überzahlung ohnehin oberhalb der HBGl lag.

- **Offen (Memo „Offen" Nr. 4):** Die **konkrete Melde-Mechanik** — wer bei der ÖGK wie (Korrekturmeldung, mBGM-Berichtigung, rückwirkende Richtigstellung) eine SV-seitige Korrektur technisch durchführt — ist durch **keine** spezifische ÖGK-Quelle belegt. Als offene Umsetzungsfrage an den Lohnverrechner/die ÖGK weiterzugeben, nicht selbst beantworten.
- **Externe Autorität (kein Primärrecht):** ÖGK, „Höchstbeitragsgrundlagen" (oegk.at, Abrufdatum 2026-07-08): Seit dem Beitragsjahr 2019 werden Beiträge, die die HBGl übersteigen, **automatisch rückerstattet** (KV/AV/PV) — das betrifft den **Regelfall der laufenden Beitragsabrechnung**, nicht ausdrücklich den hiesigen Rückforderungs-Sonderfall, ist aber ein Indiz dafür, dass die ÖGK Überschreitungen der HBGl systemseitig erfasst.

### § 69 Abs 1 ASVG — Rückforderung ungebührlich entrichteter Beiträge (Primärrecht, live verifiziert)

Lag die Überzahlung **unter** der HBGl (kein Höchstbeitragsgrundlagen-Effekt), wurden auf den überzahlten Teil tatsächlich SV-Beiträge entrichtet — dann eröffnet § 69 Abs 1 ASVG den Weg der Rückforderung „zu Ungebühr entrichteter Beiträge"; das Rückforderungsrecht **verjährt nach fünf Jahren** ab Zahlung (Wortlaut oben). Wer diesen Weg anstößt (Dienstgeber gegenüber der ÖGK, mit Weitergabe des Ergebnisses an den Dienstnehmer) und wie er sich zur zivilrechtlichen Verjährung der Hauptforderung (3 Jahre analog § 1486 Z 5 ABGB, s. `rueckforderung-gate`) verhält, ist im Einzelfall mit dem Lohnverrechner zu klären.

## Erlass-Falle (§ 25 EStG) — VOLLSTÄNDIG OFFEN, reiner Prüfpunkt

**Keine belastbare österreichische Quelle gefunden — weder bejahend noch verneinend.** Für die Frage, ob ein (Teil-)Erlass der Rückforderung durch den Dienstgeber einen **Vorteil aus dem Dienstverhältnis** (§ 25 Abs 1 Z 1 lit a EStG: „Bezüge und **Vorteile** aus einem bestehenden oder früheren Dienstverhältnis") darstellt und damit selbst Lohnsteuer-/SV-pflichtig würde, wurde **keine** österreichische AK-, WKO- oder BMF-Quelle gefunden, die diese Frage beantwortet — weder in die eine noch in die andere Richtung. Eine WebSearch-Antwort zum verwandten Grundsatz „Verzicht auf ein Arbeitgeberdarlehen" ließ sich **keiner geprüften österreichischen Quelle** zuordnen (überwiegend deutsche Treffer bzw. nicht hinreichend spezifisch).

- **Was feststeht (Primärrecht, allgemein):** § 25 EStG erfasst „Bezüge und Vorteile aus einem … Dienstverhältnis" als Einkünfte aus nichtselbständiger Arbeit. Ob ein Erlass **dieser konkreten Rückforderung** darunterfällt, ist damit **nicht beantwortet**, sondern nur der allgemeine Tatbestand, unter den die Frage fiele.
- **Was NICHT getan werden darf:** Keine deutsche Erlass-/Sanierungsgewinn-Dogmatik (§ 25 EStG (DE) oder verwandte Vorschriften des deutschen EStG, s. (DE)-Kontrastwarnung oben) unbesehen auf Österreich übertragen.
- **Formulierung für das Mandat:** Ein angebotener (Teil-)Erlass ist **vor Unterschrift** eines Anerkenntnisses oder Vergleichs mit dem **Steuerberater** zu klären — als offener Punkt, nicht als geklärtes Risiko und nicht als Unbedenklichkeit. Diese Zeile ist prominent an `anschluss-routing` weiterzugeben (s. Router unten).

## Kern-Deliverable: Rechentabelle Position → Brutto → LSt-Effekt → SV-Effekt → Netto wirksam

Ausfüllbares Muster, pro Position (Zeitraum/Auszahlungsart) gesondert:

| Position (Zeitraum/Art) | Brutto-Betrag | LSt-Effekt | SV-Effekt | Netto wirksam (tatsächlich rückzuzahlen) |
|---|---|---|---|---|
| z. B. Nachzahlungszeile Monat X | € _____ | Aufrollung im selben Kj möglich (§ 77 Abs 3 EStG)? Ja/Nein → Grenzsteuersatz damals vs. Rückzahlungsjahr (s. Progressions-Effekt) | Delta über/unter HBGl (§ 45 ASVG)? Über HBGl → kein SV-Effekt; unter HBGl → § 69 ASVG-Weg prüfen | € _____ |
| z. B. laufende Fixum-Erhöhung Monate Y–Z | € _____ | dto. | dto. | € _____ |
| z. B. betroffene Sonderzahlung (§ 67 EStG-Prüfpunkt) | € _____ | Jahressechstel-Nebenwirkung prüfen (kein Rechenwert) | dto. | € _____ |
| **Summe** | € _____ | — | — | € _____ |

**Textbaustein — Verhandlungsziel:** „Rückzahlung **netto-für-netto** bzw. der Dienstgeber übernimmt die **Aufrollung/Lohnzettel-Korrektur** (§ 16 Abs 2 Satz 2 EStG als Hebel: Die Berücksichtigung der Rückzahlung beim laufenden Arbeitslohn ist im aufrechten Dienstverhältnis **gesetzliche Pflicht des Dienstgebers** — kein Entgegenkommen, sondern Vollzug des Gesetzes)."

## Sofort-Triage

| Frage | Prüfpunkt | Konsequenz |
|---|---|---|
| **Rückzahlung im selben Kalenderjahr möglich (Aufrollung)?** | Zuflussjahr der Überzahlung vs. voraussichtliches Rückzahlungsjahr | Ja → § 77 Abs 3 EStG-Aufrollung neutralisiert Progressions-Effekt weitgehend; Nein → Veranlagungsweg/spätere Entlastung prüfen |
| **Überzahlung über oder unter der HBGl?** | Fixum + Überzahlung gegen die monatliche Höchstbeitragsgrundlage (§ 45 ASVG) rechnen | Über HBGl → kein SV-Effekt, Brutto-Forderung entsprechend korrigieren; unter HBGl → § 69 ASVG-Weg |
| **Ist ein (Teil-)Erlass Teil des Deals?** | Liegt ein Erlass-Angebot des Dienstgebers vor, ganz oder teilweise? | Ja → Erlass-Falle (§ 25 EStG, vollständig offen) **vor** Unterschrift mit Steuerberater klären |
| **Sind Sonderzahlungen betroffen?** | Fielen die überhöhten laufenden Bezüge in Monate mit 13./14. Gehalt? | Ja → Jahressechstel-Prüfpunkt (§ 67 EStG) an Lohnverrechnung weitergeben |
| **Ist ein Steuerberater/Lohnverrechner bereits eingebunden?** | Wurde die Rechentabelle oben mit fachkundiger Stelle abgeglichen? | Nein → vor jedem Anerkenntnis/Vergleich zwingend nachholen (`anschluss-routing`) |

## Risiko-Ampel

- 🔴 **Erlass-Angebot ohne steuerliche Prüfung angenommen** — Gefahr, dass der erlassene Teil nachträglich als Vorteil aus dem Dienstverhältnis (§ 25 EStG) nachversteuert werden muss; keine AT-Quelle klärt dies vorab.
- 🔴 **Brutto-Forderung unwidersprochen akzeptiert, ohne HBGl-Prüfung** — mögliche Überzahlung: Anteile oberhalb der HBGl sind SV-seitig nicht rückabzuwickeln.
- 🟠 **Rückzahlung fällt in ein anderes Kalenderjahr als die Überzahlung** — Aufrollung (§ 77 Abs 3 EStG) nicht mehr ohne Weiteres möglich; Progressions-Effekt und Veranlagungsweg gesondert prüfen.
- 🟠 **Sonderzahlungen im betroffenen Zeitraum** — Jahressechstel-Nebenwirkung (§ 67 EStG) als offenen Prüfpunkt dokumentieren, nicht überspringen.
- 🟢 **Rückzahlung im selben Kalenderjahr, Fixum durchgehend über HBGl, kein Erlass im Raum, Steuerberater bereits eingebunden** — geringes Rückabwicklungsrisiko; Rechentabelle oben nur noch gegenprüfen lassen.

## Anschluss-Skill-Router

| Wenn der Fall trägt … | dann Skill | Erwartung |
|---|---|---|
| Höhe/Steuer-SV-Rechnung steht (vorläufig) fest — Umsetzung der Rückzahlung (Raten, Aufrechnung, Fristen, Anerkenntnis) klären | `rueckzahlung-modalitaeten` | Ratenmodell, Existenzminimum, Verjährung/Verfall, Anerkenntnis-Warnung |
| Rechentabelle/Prüfpunkte stehen — **Steuerberater/Lohnverrechner ist einzubinden** (insbesondere Erlass-Falle § 25 EStG, Veranlagungsweg, Aufrollungsfristen, HBGl-Meldemechanik) | `anschluss-routing` | Nächsten Schritt außerhalb des Plugins benennen — **Steuerberater-Zeile prominent**, nicht optional |

Vorrangig **keine** Steuer-/SV-Zusage ohne den obigen Hedging-Vorbehalt weitergeben — dieser Skill liefert Prüfpunkte und eine Rechenstruktur, **keine** verbindliche Steuerauskunft.

## Judikatur-/Norm-Anker (Such-Wegweiser, kein Blindzitat)

Zur Laufzeit ausführen — **keine GZ/Wortlaut aus Modellwissen behaupten**, nur RIS-Geliefertes übernehmen:

- `python3 tools/ris_client.py norm ESTG 16` / `25` / `67` / `77` → je HTTP 200 (Gesetzesnummer 10004570).
- `python3 tools/ris_client.py norm ASVG 44` / `45` / `69` → je HTTP 200 (Gesetzesnummer 10008147).
- `python3 tools/ris_client.py norm ABGB 1431` → HTTP 200 (Gesetzesnummer 10001622).
- `python3 tools/ris_client.py aktualitaet ESTG 16 --seit 2020-01-01` → meldet Fassungsänderung seit 2025-12-24 (BGBl I 97/2025); Live-Gegenprüfung des Abs-2-Wortlauts in dieser Sitzung bestätigt Deckungsgleichheit mit dem zitierten Text.
- Für die brutto/netto-Frage: vor jeder Übernahme in ein Mandat **erneute** `judikatur`-Suche mit anderen Suchbegriffen versuchen (12 dokumentierte Fehlversuche sind kein Beweis der Nichtexistenz, nur der Nicht-Auffindbarkeit zum Recherchezeitpunkt 2026-07-08).

## Hinweis

Dieser Skill liefert eine Rechenstruktur und Prüfpunkte, **keine** Steuerauskunft und **keine** gesicherte OGH-Linie zur Brutto/Netto-Frage. Wo das Memo zwischen Primärrecht (§ 16 Abs 2 Satz 2 EStG, § 77 Abs 3 EStG, § 45 Abs 1 ASVG, § 69 Abs 1 ASVG) und externer Autorität (WKO/ÖGK) unterscheidet, ist diese Unterscheidung **verbindlich für die Formulierung gegenüber dem Mandanten** — nichts, was hier als „Prüfpunkt" oder „extern" markiert ist, darf als feststehendes Recht dargestellt werden. Quellenhygiene nach `references/quellenhygiene.md`, Zitierform nach `references/zitierweise.md`. Das Mandat führen Sie; der Skill liefert die Karte.
