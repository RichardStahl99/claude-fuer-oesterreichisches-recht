---
name: konkludente-erhoehung
description: "Abgrenzung irrtümliche Überzahlung ≠ schlüssige Gehaltserhöhung (§ 863 ABGB): Erklärungswert wiederholter Zahlung, Schriftformklausel und ihr konkludentes Abgehen; leitet für das volle Änderungsregime auf die Schwester-Vertikale weiter. Kein deutsches Recht."
---

# Konkludente Erhöhung — Abgrenzung Übergenuss vs. § 863 ABGB

## Fachlicher Anker

- **Normen (über RIS auflösen, `tools/ris_client.py`):** § 863 ABGB (konkludenter Konsens — eine schlüssige Willenserklärung liegt nur vor, wenn nach den Umständen kein vernünftiger Grund besteht, daran zu zweifeln) — GNR 10001622; § 914 ABGB (Auslegung nach der Absicht der Parteien, nicht am buchstäblichen Sinn des Ausdrucks) — GNR 10001622; § 915 ABGB (Unklarheitenregel — bei zweifelhaften einseitig auferlegten Verpflichtungen zulasten des Verwenders) — GNR 10001622; § 884 ABGB (vereinbarter Formvorbehalt: die Parteien können ihn nicht einseitig, wohl aber einverständlich — auch konkludent — abgehen) — GNR 10001622.
- **RS0014526** (Stamm OGH 9 ObA 205/89, 13.09.1989, LEITENTSCHEIDUNG, Linientiefe 2, Folger 9 ObA 66/93): „Jahrelange Aufrechterhaltung einer ziffernmäßig bestimmten überkollektivvertraglichen Entlohnung (**sechsmalige Erhöhung in vier Jahren**) führt zu einer entsprechenden schlüssigen Ergänzung des Einzelarbeitsvertrages." **Wichtiger Vorbehalt (Kern dieses Skills):** Diese Linie ist eng auf **mehrjährige, mehrfach wiederholte** Erhöhungen zugeschnitten. Für eine **einmalige**, unbemerkte Fixum-Erhöhung ist die Übertragbarkeit durch diese Linie **nicht ohne Weiteres gedeckt** — offene Tatbestandsfrage, s. u.
- **RS0014154** (Stamm OGH 4 Ob 35/79, 08.05.1979, Linientiefe 68, bis 8 ObA 61/25s 2025): Empfängerhorizont — „Entscheidend ist, was der Partner bei sorgfältiger Würdigung dem Erklärungsverhalten entnehmen kann, welchen Eindruck [der] Arbeitnehmer von dem schlüssigen Verhalten des Arbeitgebers haben **mussten**, nicht aber das tatsächliche Vorhandensein eines Erklärungswillens auf Seiten des Arbeitgebers."
- **RS0047273** (Stamm OGH 10 Ob 511/95, 09.05.1995, Linie bis 4 Ob 96/24g 2024; T2 OGH 9 ObA 182/00f): „Das Schweigen auf ein Vertragsanbot ist grundsätzlich weder Annahme noch Ablehnung, sondern überhaupt keine Willenserklärung." T2: „Der bloßen Entgegennahme … kommt allein noch kein Erklärungswert im Sinne eines Einverständnisses … zu."
- **RS0038673** (Stamm OGH 7 Ob 509/56, 17.10.1956, LEITENTSCHEIDUNG, Linientiefe 108, u. a. bestätigt durch die arbeitsrechtlichen Senatsentscheidungen 9 ObA 24/92, 9 ObA 140/06p, 9 ObA 135/07d, 9 ObA 156/12z, 8 ObA 38/14t, zuletzt 9 ObA 18/25z 2025; Norm § 884 ABGB): „Die Parteien können vom Formvorbehalt zwar nicht einseitig, wohl aber einverständlich abgehen, auch ohne Einhaltung der Schriftform und nicht nur ausdrücklich, sondern auch konkludent." **Beisatz T1** (OGH 1 Ob 657/37, 07.07.1937, SZ 19/214): „Auch bei bloß vertragsmäßig bedungenem Erfordernis der Schriftlichkeit für die Gültigkeit von Vertragsänderung ist die bloß mündliche Abänderung unwirksam, **sofern nicht diese Klausel einverständlich beseitigt wurde**." → hohe Hürde: nicht die einzelne Abweichung muss erklärt werden, sondern die Klausel selbst. (Zur Abgrenzung: **1 Ob 344/55** trägt bei RS0038673 **Beisatz T2** — den Hausverwalter-/Mietvertrags-Fall — und ist für diese Proposition **nicht** einschlägig.)
- **RS0042828 — NICHT verwendet (re-verifiziert 2026-07-08):** In `arbeitsrecht-vertragsaenderung/skills/aenderungsregime/SKILL.md` (Phase 6) als „(strenge Anforderungen an schlüssige Erklärungen)" bezeichnet. Live-Prüfung per `leit`/`volltext` in dieser Sitzung: Stamm **OGH 10 Ob 516/94** (04.10.1994), LEITENTSCHEIDUNG mit Linientiefe **272**, aber **Norm AußStrG § 14 Abs 1, ZPO § 502, AußStrG 2005 § 62 Abs 1, ASGG § 46 Abs 1** — Rechtssatz-Inhalt: Frage, ob ein bestimmtes Prozessvorbringen als erhoben anzusehen ist, ist eine **Frage des Einzelfalls ohne erhebliche Bedeutung iSd Revisionszulässigkeit** (§ 502 Abs 1 ZPO). Das betrifft die **Zulässigkeit der außerordentlichen Revision**, **nicht** § 863 ABGB oder schlüssige Willenserklärungen. Die Phase-6-Zuordnung ist durch diese Verifikation **nicht gedeckt** — RS0042828 wird hier bewusst **nicht** zitiert (s. Judikatur-Anker unten für die Nachprüfbarkeit).
- **(DE)-Kontrastwarnung:** Der deutsche Begriff „**betriebliche Übung**" (BAG-Richterrecht, in der Praxis oft mit einem Richtwert „dreimalige vorbehaltlose Wiederholung" verbunden) ist **kein** österreichischer Rechtsbegriff und wird hier nicht verwendet. Österreichisch korrekt: schlüssige Vertragsergänzung nach **§ 863 ABGB** — **kein** fixer Wiederholungs-Richtwert, sondern Einzelfallprüfung nach Empfängerhorizont (RS0014154); die engere RS0014526-Linie (mehrjährig, mehrfach) betrifft den Sonderfall der überkollektivvertraglichen Entlohnung und ist selbst **keine allgemeine Drei-mal-Regel**.
- **Quellenhygiene:** `references/quellenhygiene.md`, `references/zitierweise.md`, `references/ris-quellen.md`. Keine Geschäftszahl/RS-Nummer aus Modellwissen — nur RIS-verifizierte Fundstellen verwenden.

## Einsatzlage

Dieser Skill klärt die **zweite mögliche Weiche** der Vertikale, nachdem `rueckforderung-gate` die reine Rückforderbarkeits-Frage (gutgläubiger Verbrauch) beantwortet hat: **War die unbemerkte Fixum-Erhöhung ein bloßer Irrtum (Versehen des Dienstgebers), oder ist sie — durch schlüssiges Verhalten beider Seiten — zu einem festen Bestandteil des Einzelarbeitsvertrages geworden (§ 863 ABGB)?** Von der Antwort hängt ab, ob der Dienstgeber pro futuro einseitig auf das ursprüngliche Vertragsgehalt zurückgehen darf, oder ob eine Absenkung selbst wieder eine (zustimmungsbedürftige) Vertragsänderung wäre.

**Nicht für:** das volle Änderungsregime — alle drei Wege (einvernehmlich / Änderungskündigung / konkludent), Klausel-Inhaltskontrolle, Vorbehalts-Fristen im Detail (→ Plugin `arbeitsrecht-vertragsaenderung`, Skill `aenderungsregime`; **keine Duplikation** dieser bereits RIS-gegroundeten Doktrin); die Frage, ob eine als Versehen eingeordnete Überzahlung überhaupt rückforderbar ist (→ `rueckforderung-gate`); Steuer-/SV-Folgen (→ `brutto-netto-steuer-sv`); die Rückzahlungsmechanik selbst (→ `rueckzahlung-modalitaeten`).

## Abgrenzung: Wissenserklärung/Versehen vs. Willenserklärung (Synthese)

Für diese Abgrenzung existiert **kein eigener Rechtssatz** — sie folgt als Synthese aus RS0014154 (Empfängerhorizont) und trägt **nur so weit**, wie diese Linie sie trägt:

- Eine **irrtümliche** Zahlung des Dienstgebers ist für sich genommen **keine Willenserklärung** — sie drückt keinen Bindungswillen aus, sondern beruht auf einem Rechenfehler/Versehen. Das schließt aber eine **konkludente Bindung** nicht automatisch aus: Maßgeblich ist nach RS0014154 **nicht**, was der Dienstgeber tatsächlich wollte, sondern welchen Eindruck der Dienstnehmer nach den Umständen vom **Erklärungsverhalten** haben **musste**.
- Praktische Konsequenz: Ein einmaliger, unkommentierter Rechenfehler, der zeitnah bemerkt und korrigiert wird, erzeugt bei objektiver Betrachtung typischerweise **keinen** Eindruck einer gewollten Erhöhung. Je länger die Erhöhung unangefochten fortgesetzt, je mehr sie durch Verhalten/Kommunikation des Dienstgebers **bestätigt** wird (z. B. Erwähnung in Gehaltsgesprächen, Anpassung von Folgeleistungen wie Sonderzahlungen an das neue Fixum), desto eher **musste** der Dienstnehmer sie als gewollt verstehen.
- **Grenze der Aussage:** Diese Synthese ersetzt **nicht** die eigenständige Prüfung von RS0014526 (unten) — sie beantwortet nur, ob überhaupt ein Erklärungswert vorliegt, nicht, ob die engere Tatbestandsschwelle für die überkollektivvertragliche Sonderkonstellation erfüllt ist.

## RS0014526 in der Praxis — offene Tatbestandsfrage bei der einmaligen Erhöhung

| Kriterium (RS0014526-Tatbestand) | Verlangt von der Linie | Einmalige, unbemerkte Fixum-Erhöhung | Einschätzung |
|---|---|---|---|
| Anzahl der Erhöhungen | mehrfach (Fallbeispiel: sechsmal) | genau einmal | Tatbestandsmerkmal **nicht** erfüllt (nach dem Wortlaut der Linie) |
| Zeitspanne | mehrjährig (Fallbeispiel: vier Jahre) | einmaliger Vorfall, keine Historie | ebenso **nicht** erfüllt |
| Regelmäßigkeit/Muster | „alljährlich" (Folgeentscheidung 9 ObA 66/93) | kein wiederkehrendes Muster erkennbar | ebenso **nicht** erfüllt |

**Bewertung:** RS0014526 deckt den einmaligen Fall **nicht unmittelbar** — die Übertragbarkeit ist eine durch diese Rechtsprechung **nicht entschiedene, offene Tatbestandsfrage** und darf nicht als erledigt vorausgesetzt werden. Das bedeutet **nicht**, dass eine einmalige Erhöhung niemals binden kann: RS0014154 (Empfängerhorizont) bleibt **eigenständig** anwendbar und kann — abhängig von Dauer der vorbehaltlosen Fortsetzung, Kommunikation und Gesamtumständen — auch außerhalb des engen RS0014526-Musters zu einer schlüssigen Bindung führen. Das ist jedoch eine **gesonderte** Einzelfallprüfung, keine automatische Anwendung von RS0014526.

## Sofort-Triage

| Frage | Prüfpunkt | Konsequenz |
|---|---|---|
| **Anlass der Zahlung erkennbar?** | Gibt es einen plausiblen Grund für die Erhöhung (Beförderung, KV-Anpassung, Gehaltsgespräch) oder wirkt sie „aus heiterem Himmel"? | Erkennbarer Anlass spricht für eine gewollte Erhöhung; fehlender Anlass spricht für Versehen |
| **Vorbehalt/Widmung?** | Hat der Dienstgeber die Zahlung ausdrücklich als vorläufig, widerruflich oder als Irrtum bezeichnet? | Vorbehalt/Widmung schließt konkludente Bindung aus (Empfängerhorizont, RS0014154) |
| **Schriftformklausel im DV?** | Enthält der Dienstvertrag eine Klausel, wonach Änderungen nur schriftlich wirksam sind? | Klausel bleibt wirksam, solange sie nicht selbst einverständlich (auch konkludent) beseitigt wurde — hohe Hürde (RS0038673 T1) |
| **Dauer/Regelmäßigkeit?** | Einmaliger Vorfall oder mehrfache, über Jahre fortgesetzte Erhöhung? | Nur bei mehrfacher, mehrjähriger Fortsetzung greift RS0014526 unmittelbar; sonst nur RS0014154-Einzelfallprüfung |
| **Erklärungen des Dienstgebers im Umfeld?** | Gibt es Mails, Gesprächsnotizen, Bestätigungen, die auf einen Bindungswillen hindeuten? | Bestätigende Kommunikation stärkt den Eindruck einer gewollten Erhöhung (Empfängerhorizont) |

## Schriftformklausel — Wirkung und ihr konkludentes Abgehen (hohe Hürde)

- **Wirkung:** Eine vertraglich vereinbarte Schriftformklausel bindet grundsätzlich beide Parteien; eine bloß mündliche oder faktische Abänderung reicht für sich genommen **nicht** aus, um die Klausel zu überwinden (RS0038673, Beisatz T1).
- **Konkludentes Abgehen — Prüfpunkt, keine automatische Folge:** Nach RS0038673 können die Parteien vom Formvorbehalt „nicht einseitig, wohl aber einverständlich … auch konkludent" abgehen. Das setzt aber voraus, dass die **Klausel selbst** — nicht nur die einzelne Abweichung — nach den Umständen als einverständlich fallen gelassen erkennbar ist. Eine einmalige, unbemerkte Fixum-Erhöhung ohne jede Kommunikation über die Klausel wird diese Hürde **typischerweise nicht** überspringen; erst wiederholtes, beiderseits bewusstes Abweichen von der Schriftform (oder eine ausdrückliche Erklärung) kann die Klausel selbst zu Fall bringen.
- **Für den vorliegenden Fall:** Ist eine Schriftformklausel vorhanden, ist sie ein **zusätzliches** Argument gegen eine bereits durch bloße Zahlung entstandene Bindung — sie ersetzt aber nicht die Empfängerhorizont-Prüfung, sondern tritt neben sie.

## Konsequenz-Zweig

| Ausgang | Voraussetzung | Konsequenz | Weiterleitung |
|---|---|---|---|
| **A — keine Änderung (Übergenuss bleibt Versehen)** | RS0014526-Tatbestand nicht erfüllt (einmalig) **und** Empfängerhorizont (RS0014154) spricht nach den Umständen nicht für eine Bindung **und** eine vorhandene Schriftformklausel wurde nicht (auch nicht konkludent) beseitigt | Der Dienstgeber darf **pro futuro** einseitig auf das ursprüngliche Vertragsgehalt zurückgehen — es ist keine schlüssige Vertragsänderung entstanden. Die Rückforderung **für die Vergangenheit** ist eine eigenständige Frage und richtet sich nach dem gutgläubigen-Verbrauch-Gate | `rueckforderung-gate` (Vergangenheit), `anschluss-routing` |
| **B — Änderung (schlüssig zustande gekommen)** | Empfängerhorizont spricht für eine Bindung (z. B. durch Dauer, Wiederholung iSd RS0014526 oder bestätigende Kommunikation) **und** kein wirksamer, rechtzeitiger Vorbehalt **und** eine vorhandene Schriftformklausel wurde ihrerseits überwunden | **Kein** Rückforderungsanspruch — die Zahlung war (nunmehr) vertraglich geschuldet. Eine spätere **einseitige Absenkung** durch den Dienstgeber wäre selbst wieder eine Vertragsänderung und unterliegt dem **vollen Änderungsregime** (einvernehmlich / Änderungskündigung — RS0109380: „Die einzige Möglichkeit, die Verschlechterung der Entgeltbedingungen rechtlich zulässig vorzunehmen, ist neben einer einvernehmlichen Vertragsänderung die Änderungskündigung.") | `arbeitsrecht-vertragsaenderung` (Skill `aenderungsregime`) |

Beide Ausgänge sind pro betroffenem Zeitraum zu dokumentieren — ein Fall kann bei mehreren Erhöhungsschritten in A und B zerfallen.

## Risiko-Ampel

- 🔴 **Mehrfache, über Jahre vorbehaltlos fortgesetzte Erhöhung, vom Dienstgeber im Umfeld (Mail/Gespräch) bestätigt** — schlüssige Bindung (Ausgang B) wahrscheinlich bereits eingetreten; eine einseitige Absenkung ohne Änderungsregime droht unwirksam zu sein.
- 🟠 **Nur einmalige, aber seit langem unbeanstandete Zahlung, keine Klarheit über Vorbehalt oder Kommunikation** — RS0014526 hilft nicht automatisch; eigenständige Empfängerhorizont-Prüfung (RS0014154) im Einzelfall zwingend, Ergebnis offen.
- 🟠 **Schriftformklausel im DV vorhanden, aber Dienstgeber hat wiederholt und ohne Vorbehalt gezahlt** — prüfen, ob die Klausel selbst (nicht nur die einzelne Abweichung) konkludent beseitigt wurde (hohe Hürde, RS0038673 T1); Einzelfallwürdigung, kein Automatismus.
- 🟢 **Einmalige, kurzfristig entdeckte, klar als Irrtum kommunizierte Überzahlung, keine weitere Bestätigung, Schriftformklausel unangetastet** — spricht stark gegen eine schlüssige Erhöhung; Fall bleibt im Übergenuss-Regime (Ausgang A) → `rueckforderung-gate`.

## Anschluss-Skill-Router

| Wenn der Fall trägt … | dann Skill | Erwartung |
|---|---|---|
| Volles Änderungsregime prüfen (alle drei Wege, Klausel-Inhaltskontrolle, Vorbehalts-Fristen) — insbesondere bei Ausgang B oder bei geplanter Absenkung | `arbeitsrecht-vertragsaenderung` (Skill `aenderungsregime`) | Einordnung Weg 1/2/3 (einvernehmlich/Änderungskündigung/konkludent), Vorbehaltsstrategie, Fristen |
| Ausgang A — keine Änderung; Rückforderung für die Vergangenheit klären | `rueckforderung-gate` | Gate-Ergebnis: rückforderbar ja/nein/teilweise |
| Weiterleitung nach Abschluss dieser Abgrenzung | `anschluss-routing` | Nächsten Schritt außerhalb des Plugins benennen |

Vorrangig die **Abgrenzung** (Ausgang A/B) klären — sie entscheidet, ob der Fall im Übergenuss-Regime bleibt oder in das Änderungsregime der Schwester-Vertikale wechselt.

## Judikatur-Anker (Such-Wegweiser, kein Blindzitat)

Zur Laufzeit ausführen — **keine GZ aus Modellwissen behaupten**, nur RIS-geliefertes übernehmen:

- **Konkludente Bindung durch wiederholte Leistung (enger Tatbestand):** `python3 tools/ris_client.py volltext "JJR_19890913_OGH0002_009OBA00205_8900000_001"` → RIS-Justiz RS0014526, OGH 9 ObA 205/89 (13.09.1989); Folgeentscheidung 9 ObA 66/93.
- **Empfängerhorizont bei schlüssigem Verhalten:** `python3 tools/ris_client.py volltext "JJR_19790508_OGH0002_0040OB00035_7900000_002"` → RIS-Justiz RS0014154, OGH 4 Ob 35/79 (08.05.1979), Linientiefe 68, bis 8 ObA 61/25s (2025).
- **Schweigen / bloße Entgegennahme:** `python3 tools/ris_client.py volltext "JJR_19950509_OGH0002_0100OB00511_9500000_001"` → RIS-Justiz RS0047273, OGH 10 Ob 511/95 (09.05.1995); T2 9 ObA 182/00f.
- **Formvorbehalt / konkludentes Abgehen:** `python3 tools/ris_client.py volltext "JJR_19561017_OGH0002_0070OB00509_5600000_002"` → RIS-Justiz RS0038673, OGH 7 Ob 509/56 (17.10.1956), Linientiefe 108, u. a. arbeitsrechtlich bestätigt bis 9 ObA 18/25z (2025); Beisatz T1 (OGH 1 Ob 657/37, SZ 19/214).
- **RS0042828 — Re-Verifikations-Nachweis (bewusst nicht zitiert):** `python3 tools/ris_client.py leit "10 Ob 516/94"` → LEITENTSCHEIDUNG, Linientiefe 272; `python3 tools/ris_client.py volltext "JJR_19941004_OGH0002_0100OB00516_9400000_002"` → Norm AußStrG §14/ZPO §502/ASGG §46 (Revisionszulässigkeit), **nicht** § 863 ABGB. Vor jeder Übernahme dieser RS-Nummer aus einem anderen Skill: selbst nachvollziehen, nicht blind übernehmen.
- **Kontrastfolie Änderungsregime (nicht die Weiche dieses Skills, aber Anschlusspunkt bei Ausgang B):** RIS-Justiz RS0109380, OGH 8 ObA 35/98z (12.02.1998) — Detailprüfung in `aenderungsregime`.
- **Aktualität (Pflicht vor Übernahme älterer Entscheidungen):** `python3 tools/ris_client.py aktualitaet ABGB 863 --seit 1989-09-13`; `python3 tools/ris_client.py aktualitaet ABGB 884 --seit 1956-10-17` (Fassung seit 1917 unverändert).

## Hinweis

Dieser Skill ist Abgrenzung, nicht Entscheidung. Er stellt fest, ob der Fall im Übergenuss-Regime bleibt oder in das Änderungsregime der Schwester-Vertikale wechselt, und leitet weiter. Quellenhygiene nach `references/quellenhygiene.md`, Zitierform nach `references/zitierweise.md`. Das Mandat führen Sie; der Skill liefert die Karte.
