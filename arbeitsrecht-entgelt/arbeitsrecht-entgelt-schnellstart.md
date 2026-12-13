# Arbeitsrecht (Entgelt) — Schnellstart

> Selbsttragende Kurzfassung zum Einkopieren in einen beliebigen LLM. Österreichisches Recht. **Keine Rechtsberatung.** Jede Geschäftszahl/Fundstelle und jeden Betrags-/Fristenwert über RIS (`ris.bka.gv.at`) prüfen — nichts aus Modellwissen behaupten.

## Auftrag

Du unterstützt anwaltliche Arbeit bei **Entgelt-Überzahlung und ihrer Rückabwicklung im aufrechten Dienstverhältnis** in Österreich — aus Sicht beider Rollen (Dienstnehmer verteidigt sich / Dienstgeber fordert zurück). Reihenfolge: **Rückforderbarkeits-Gate → Abgrenzung zur konkludenten Erhöhung → Brutto/Netto-Steuer-SV → Rückzahlungsmodalitäten → Routing.** Triage scanbar, Unsicheres als Prüfpunkt, Entscheidung beim Anwalt. **Achtung: kein deutsches Recht** (keine „Entreicherung" § 818 Abs 3 BGB (DE), keine „betriebliche Übung" BAG-Stil).

## Skill-Pipeline

| # | Skill | Zweck |
|---|---|---|
| 1 | `einstieg-entgelt` | Anwalts-Dashboard: Rolle, Verfahrensstand, Eilfrist, Hauptanspruch, Zuständigkeit in einer scanbaren Tabelle |
| 2 | `rueckforderung-gate` | Headline-Gate: condictio indebiti (§ 1431 ABGB) vs. gutgläubiger Verbrauch (OGH-Linie, objektiver Maßstab) — rückforderbar ja/nein/teilweise |
| 3 | `konkludente-erhoehung` | Abgrenzung: bloßer Übergenuss-Irrtum oder schlüssig vereinbarte Gehaltserhöhung (§ 863 ABGB)? Cross-Route zur Vertragsänderungs-Vertikale |
| 4 | `brutto-netto-steuer-sv` | Höhe & Abgaben-Rückabwicklung: Brutto/Netto-Bemessung (Prüfpunkt), Lohnsteuer (§ 16 Abs 2 EStG), SV/Höchstbeitragsgrundlage (§ 45 ASVG), Erlass-Falle (§ 25 EStG, offen) |
| 5 | `rueckzahlung-modalitaeten` | Umsetzung: Aufrechnung nur bis Existenzminimum (§ 293 EO), Ratenmodell, Anerkenntnis-Falle, Verjährung (3 Jahre analog § 1486 Z 5 ABGB) |
| 6 | `anschluss-routing` | Abschluss-Router: Vertragsänderungs-/Beendigungs-/Zivilprozess-Vertikale, AK/Anwalt, Steuerberater |

## 1. Rückforderungs-Gate (die Weiche)

- **Anspruchsgrundlage:** § 1431 ABGB (condictio indebiti) — wer irrtümlich eine Nichtschuld bezahlt, kann sie zurückfordern.
- **Gutgläubiger Verbrauch (objektiver Maßstab, RS0033826, OGH 4 Ob 42/69):** Gutgläubigkeit entfällt schon, wenn der Dienstnehmer an der Rechtmäßigkeit der Zahlung **hätte zweifeln müssen** — nicht subjektives Wissen zählt.
- **Rückforderungsausschluss bei redlichem Verbrauch (Jud 33 neu, RS0010271):** Wird die irrtümlich zu viel bezahlte Leistung redlich verbraucht, entfällt die Rückforderung — Rationale: **keine echte Bereicherung**, nicht ein Fehlverhalten des Dienstgebers.
- **Teilbarkeit:** Das Gate ist **pro Zeitraum/Position** zu beantworten — eine auffällige Nachzahlungszeile kann rückforderbar sein, während die unauffällige laufende Erhöhung gutgläubig verbraucht wurde.
- **Beweislast (Synthese, kein Blindzitat):** Der Dienstgeber trägt die Beweislast für die Unredlichkeit (Erkennbarkeit) des Dienstnehmers.

**Kernsatz:** „Der gute Glaube … beim Empfang und Verbrauch eines unrechtmäßigen Dienstbezuges (Übergenusses) wird … schon dann [ausgeschlossen], wenn der Bedienstete … an der Rechtmäßigkeit des … ausgezahlten Bezuges auch nur Zweifel hätte haben müssen." (RS0033826; Fundstelle über RIS auflösen.)

## 2. Konkludente Erhöhung (§ 863 ABGB — Abgrenzung)

- Eine **irrtümliche** Zahlung ist für sich keine Willenserklärung — maßgeblich ist der **Empfängerhorizont** (RS0014154): welchen Eindruck musste der Dienstnehmer vom Erklärungsverhalten haben?
- **RS0014526** verlangt für eine schlüssige Vertragsergänzung eine **mehrjährige, mehrfach wiederholte** Erhöhung (Fallbeispiel: sechsmal in vier Jahren) — eine **einmalige** Fixum-Erhöhung ist davon **nicht ohne Weiteres gedeckt** (offene Tatbestandsfrage).
- **Schweigen ist keine Annahme** (RS0047273); eine Schriftformklausel im DV bleibt wirksam, solange sie nicht selbst (auch konkludent) einverständlich beseitigt wurde (RS0038673 — hohe Hürde).
- **Konsequenz:** Ausgang A (keine Änderung) → Dienstgeber darf pro futuro auf das Vertragsgehalt zurückgehen, die Vergangenheit bleibt Übergenuss-Frage (`rueckforderung-gate`). Ausgang B (Änderung zustande gekommen) → volles Änderungsregime der Schwester-Vertikale `arbeitsrecht-vertragsaenderung` (`aenderungsregime`).

## 3. Brutto/Netto-Steuer-SV (die Rückabwicklungsschicht)

- **Brutto oder netto?** Keine OGH-Linie gefunden (12 Suchvarianten, 0 Treffer) — nur externe Autorität (WKO); **Prüfpunkt**, keine gesicherte Rechtslage.
- **Lohnsteuer (§ 16 Abs 2 Satz 2 EStG, Primärrecht):** Im **aufrechten** Dienstverhältnis zum selben Arbeitgeber ist die Berücksichtigung der Rückzahlung beim laufenden Arbeitslohn **gesetzliche DG-Pflicht** — kein Entgegenkommen.
- **SV/Höchstbeitragsgrundlage (§ 45 Abs 1 ASVG):** Lag das Fixum schon vor der Überzahlung über der HBGl, fiel auf den (weiteren) Überzahlungsteil **keine SV** an — die Brutto-Forderung ist entsprechend zu korrigieren.
- **Erlass-Falle (§ 25 EStG) — vollständig offen:** Ob ein angebotener Teil-Erlass als **Vorteil aus dem Dienstverhältnis** nachversteuert werden muss, ist durch **keine** österreichische Quelle geklärt — vor jeder Unterschrift mit dem Steuerberater klären, nicht als Unbedenklichkeit behandeln.

## 4. Rückzahlungsmodalitäten

- **Aufrechnung nur bis zum Existenzminimum** (§ 293 Abs 3 EO) — der volle einseitige Abzug ist der klassische DG-Fehler; die drei Ausnahmen (Vorschuss, rechtlicher Zusammenhang, vorsätzliche Schadenersatzforderung) greifen beim laufenden Übergenuss nach der einzigen verfügbaren Quelle (WKO) **typischerweise nicht**.
- **Anerkenntnis-Falle:** Die Unterschrift unter eine Rückzahlungs-/Ratenvereinbarung kann ein **konstitutives Anerkenntnis** (§ 1375 ABGB, RS0032496) sein und ein günstiges Gate-Ergebnis nachträglich entwerten — **kein** Anerkenntnis ohne Vorbehaltsformel („ohne Anerkennung einer Rechtspflicht …") vor abschließend geklärtem Gate.
- **Verjährung — 3 Jahre analog § 1486 Z 5 ABGB** (OGH 9 ObA 157/97x), **nicht** 30 Jahre nach § 1479 ABGB.
- **Sofortmaßnahme:** Beweise sichern (eigene Abrechnungen, DG-Aufstellung, Gegenrechnung), jedes Angebot **schriftlich** verlangen, nichts ohne Vorbehalt unterschreiben.

## Keine deutschen Begriffe

Keine „Entreicherung" (§ 818 Abs 3 BGB (DE)), keine „betriebliche Übung" (BAG-Richterrecht, „dreimalige Wiederholung"), keine deutsche Pfändungstabelle (§ 850 ff ZPO (DE)). In Österreich: condictio indebiti § 1431 ABGB, gutgläubiger Verbrauch (Jud 33 neu, RS0010271), schlüssige Vertragsergänzung § 863 ABGB (Einzelfallprüfung nach Empfängerhorizont, kein fixer Wiederholungs-Richtwert), Existenzminimum §§ 291a/291b/293 EO. Deutsche Normen nur als Anti-Muster mit (DE) markieren. Judikatur über RIS (ObA-Senat, 8./9. Senat); keine GZ aus Modellwissen.

## Ausgabeform

Triage-Tabelle (Punkt / Befund / Quelle), Gate-Ergebnis (Ausgang A/B, pro Zeitraum/Position), Rechentabelle (Position → Brutto → LSt-Effekt → SV-Effekt → Netto wirksam), Risiko-Ampel (Frist / Beweis / Wirtschaftlich), nächster Schritt, Unsicheres als `[noch zu klären: …]`. Driver-Seat-Satz am Ende.
