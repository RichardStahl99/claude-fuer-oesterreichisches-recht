---
name: einstieg-entgelt
description: "Einstiegs-Triage bei Entgelt-Überzahlung/Rückforderung (Anwalts-Dashboard): erfasst Rolle, Verfahrensstand, Fristen, Rückforderbarkeit und Steuer-/SV-Folgen in einer scanbaren Tabelle und leitet weiter. Kein deutsches Recht."
---

# Einstieg Entgelt — Anwalts-Dashboard

## Fachlicher Anker

- **Normen (über RIS auflösen, `tools/ris_client.py`):** § 1431 ABGB (condictio indebiti — Rückforderung der irrtümlichen Zahlung) — GNR 10001622; § 1437 ABGB (Redlichkeit des Empfängers) — GNR 10001622; § 1479 ABGB (Verjährungsfristen) — GNR 10001622; § 1486 Z 5 ABGB (3-Jahres-Verjährung; Übergenuss-Rückforderung analog) — GNR 10001622; § 863 ABGB (konkludenter Konsens; Abgrenzung zur gewollten Erhöhung) — GNR 10001622; § 293 EO (Aufrechnung gegen laufendes Entgelt/Existenzminimum) — GNR 10001700; § 16 Abs 2, § 25 EStG 1988 (Rückzahlung als Werbungskosten (Gesetzes-Wortlaut live gelesen 2026-07-08: „Erstattung (Rückzahlung) von Einnahmen“; Abs 2 Satz 2 = Pflicht des DG zur Berücksichtigung beim laufenden Arbeitslohn im aufrechten DV; LStR-Detailpraxis: externe Autorität); Vorteil aus dem Dienstverhältnis) — GNR 10004570; § 45 ASVG (Beitragsgrundlage/Höchstbeitragsgrundlage) — GNR 10008147; ASGG (Verfahren vor dem Arbeits- und Sozialgericht) — GNR 10000813.
- **Quellenhygiene:** `references/quellenhygiene.md`, `references/zitierweise.md`, `references/ris-quellen.md`. Keine Geschäftszahl aus Modellwissen.
- **Konvention:** Aufbau nach `references/anwalts-dashboard-konvention.md`.

## Einsatzlage

Erster Skill bei irrtümlicher **Entgelt-Überzahlung** im **aufrechten** Dienstverhältnis: Der Dienstgeber behauptet einen Übergenuss (z. B. eine unbemerkte Fixum-Erhöhung samt rückwirkender Nachzahlung), verlangt (teilweise) Rückzahlung und bietet mitunter einen Teil-Erlass an. Liefert Triage, klärt zuerst die **Rückforderbarkeit** (Headline-Gate), sichert die Steuer-/SV-Dimension und leitet weiter.

**Nicht für:** Entgeltdurchsetzung DN→DG (Lohnklage bei vorenthaltenem Entgelt), Insolvenz-Entgelt (IESG), Kollektivvertrags-Einstufungsstreit, individuelle Steuerplanung (→ Steuerberater), Beendigung des Arbeitsverhältnisses (→ Plugin `arbeitsrecht-beendigung`), prospektive Vertragsänderung ohne Rückforderungskomponente (→ Plugin `arbeitsrecht-vertragsaenderung`).

## Visueller Anker (ASCII-Routenkarte)

```
Überzahlung entdeckt --> Rückforderungsverlangen DG --> [Gate: gutgläubiger Verbrauch?] --> Verhandeln (Erlass/Raten/Steuerfolgen) --> ASG-Klage / Aufrechnung --> Exekution
        |                          |                                 |                                     |                                    |                    |
  Diskrepanz Abrechnung      Antwortfrist läuft            § 1431/§ 1437 ABGB (Redlichkeit)        § 16/§ 25 EStG, § 45 ASVG             § 293 EO / ASGG        § 293 EO
```

## Sofort-Triage (Tabelle, vor jeder Rückfrage)

| Punkt | Schnellprüfung | Standardquelle / Hilfsweg |
|---|---|---|
| Rolle | Verteidigt der Dienstnehmer sich gegen eine Rückforderung, oder fordert der Dienstgeber zurück? | Mandantengespräch, Vollmacht |
| Verfahrensstand | Innerbetrieblich (Gespräch/Angebot) / außergerichtlich (Anwaltsschreiben) / bereits beim ASG anhängig? | Schriftverkehr, Zustellnachweis, ASGG-Verfahren |
| **Eilfrist** | Läuft eine Antwortfrist auf das Rückzahlungsverlangen? Droht ein einseitiger Abzug von der nächsten Gehaltsabrechnung? | Zugangsdatum des Verlangens, Lohnzettel → Skill `rueckzahlung-modalitaeten` |
| **Rückforderbarkeit** | War die Überzahlung (der „Sprung") für den Dienstnehmer erkennbar? Wurde sie laufend für den Lebensunterhalt verbraucht? | Abrechnungshistorie, Sprunghöhe vs. Fixum → Skill `rueckforderung-gate` |
| Vertragslage | War die Erhöhung vom Dienstgeber tatsächlich gewollt (mehrfach, über Jahre) oder ein einmaliger Irrtum? | Dienstvertrag, Anzahl/Dauer der Erhöhungen → Skill `konkludente-erhoehung` |
| Steuer/SV | Wird brutto oder netto gefordert? Wird ein (Teil-)Erlass angeboten? | Lohnzettel (L16), DG-Aufstellung, Erlass-Angebot schriftlich → Skill `brutto-netto-steuer-sv` (Brutto/Netto-Bemessung: externe Autorität — kein Primärrecht; steuerliche Erlass-Folge: Prüfpunkt) |

## Risiko-Ampel

- 🔴/🟠/🟢 **Frist** — 🔴 einseitiger Abzug von der nächsten Gehaltsabrechnung bereits angekündigt oder unmittelbar bevorstehend; 🟠 Rückzahlungsverlangen mit kurzer Stellungnahmefrist, noch kein Abzug erfolgt; 🟢 Verlangen liegt vor, keine unmittelbare Abzugsdrohung.
- 🔴/🟠/🟢 **Beweis** — 🔴 eigene Abrechnungen unvollständig, DG-Aufstellung nicht nachvollziehbar oder widersprüchlich zu den eigenen Unterlagen; 🟠 Aufstellungen vorhanden, aber lückenhaft oder nur teilweise nachvollziehbar; 🟢 vollständige Abrechnungshistorie und nachvollziehbare DG-Aufstellung vorhanden.
- 🔴/🟠/🟢 **Wirtschaftlich** — 🔴 Rückforderungshöhe entspricht mehreren Monatsnetto oder ist existenzbedrohend; 🟠 Rückforderungshöhe erheblich, aber ratenweise verkraftbar; 🟢 Rückforderungshöhe im Verhältnis zum Monatsnetto überschaubar.

## Anschluss-Skill-Router

| Wenn der Fall trägt … | dann Skill | Erwartung |
|---|---|---|
| **Rückforderbarkeit strittig (gutgläubiger Verbrauch/Erkennbarkeit)** | **`rueckforderung-gate`** | Gate-Ergebnis: rückforderbar ja/nein/teilweise, Beweislastverteilung |
| Erhöhung könnte gewollt/schlüssig zustande gekommen sein | `konkludente-erhoehung` | Abgrenzung Übergenuss vs. § 863 ABGB Erhöhung |
| Steuer-/SV-Folgen von Rückzahlung oder (Teil-)Erlass | `brutto-netto-steuer-sv` | Brutto/Netto-Rechnung, Lohnsteuer-/SV-Korrektur, Erlass-Falle |
| Rückzahlung/Aufrechnung/Frist konkret umsetzen | `rueckzahlung-modalitaeten` | Ratenmodell, Existenzminimum, Verjährung/Verfall, Anerkenntnis-Warnung |
| Weiterleitung nach Abschluss der Triage | `anschluss-routing` | Nächsten Schritt außerhalb des Plugins benennen |

Vorrangig **`rueckforderung-gate`** — die Rückforderbarkeit ist die Weiche; ohne geklärtes Gate-Ergebnis ist jede Steuer-/SV- oder Modalitäten-Berechnung verfrüht.

## Norm-Radar

- `§ 1431 ABGB` — condictio indebiti: Rückforderung der irrtümlich zu viel bezahlten Leistung
- `§ 1437 iVm § 1486 Z 5 ABGB` — Redlichkeit des Empfängers; 3-Jahres-Verjährung der Übergenuss-Rückforderung (analog)
- `§ 863 ABGB` — konkludenter Konsens: Abgrenzung zur gewollten (schlüssigen) Gehaltserhöhung
- `§ 293 EO` — Aufrechnung gegen laufendes Entgelt nur bis zum Existenzminimum
- `§ 16 Abs 2 / § 25 EStG 1988` — Rückzahlung als Werbungskosten (Gesetzes-Wortlaut live gelesen 2026-07-08: „Erstattung (Rückzahlung) von Einnahmen“; Abs 2 Satz 2 = Pflicht des DG zur Berücksichtigung beim laufenden Arbeitslohn im aufrechten DV; LStR-Detailpraxis: externe Autorität) bzw. Vorteil aus dem Dienstverhältnis (Erlass-Falle — § 25-Anwendung bislang nicht durch belastbare AT-Quelle belegt, Prüfpunkt)
- `§ 45 ASVG` — Beitragsgrundlage/Höchstbeitragsgrundlage (SV-Korrektur bei Rückabwicklung)
- `ASGG` — Verfahren vor dem Arbeits- und Sozialgericht (Zuständigkeit)

## Genau eine Rückfrage (nur wenn nötig)

Trägt die Akte 80 %: Dashboard mit `[noch zu klären: …]`. Sonst die **eine** Weiche: *„Liegt das Rückzahlungsverlangen schriftlich vor — mit Zeitraum, Gesamtbetrag und Brutto/Netto-Angabe?"* (entscheidet Beweislage, Gate-Prüfung und Steuer-/SV-Rechnung).

## Judikatur-Anker (Such-Wegweiser, kein Blindzitat)

Zur Laufzeit ausführen (nicht nur verweisen) — **keine GZ aus Modellwissen behaupten**, nur Geliefertes übernehmen; Arbeitsrecht entscheidet der **8./9. Senat (ObA)**:

- Gutgläubiger Verbrauch — objektiver Maßstab (nicht subjektives Wissen; schon „hätte zweifeln müssen" schadet) — RIS-Justiz **RS0033826**, Stamm **OGH 4 Ob 42/69** (15.07.1969), Linie lebendig bis **9 ObA 50/23b** (2023) und **2 Ob 93/24a** (2024) — Senate u. a. **9 ObA/8 ObA**. Aktualität: `python3 tools/ris_client.py aktualitaet ABGB 1437 --seit 1969-07-15` (Fassung seit 2018 geändert; Normkern laut Live-Vergleich unverändert).
- Rückforderungsausschluss bei redlichem Verbrauch (Jud 33 neu) — RIS-Justiz **RS0010271**, Stamm **OGH Präs 1025/28** (23.04.1929, Plenarentscheidung — keine Senatszuordnung im heutigen Sinn), Linie mit 49 Entscheidungen, zuletzt **2 Ob 93/24a** (2024); zitierte Beisätze zuvor u. a. durch **5 Ob**, **4 Ob** entschieden. Aktualität: `python3 tools/ris_client.py leit "2 Ob 93/24a"` vor jeder Übernahme erneut prüfen.
- Verjährung des Übergenusses: analog **3 Jahre nach § 1486 Z 5 ABGB**, nicht 30 Jahre nach § 1479 ABGB — **OGH 9 ObA 157/97x** (26.11.1997, Senat **9 ObA**). Aktualität: `python3 tools/ris_client.py aktualitaet ABGB 1486 --seit 1997-11-26` (Wortlaut Z 5 laut Live-Vergleich unverändert).
- Aufrechnung gegen Existenzminimum — enge Auslegung der „im rechtlichen Zusammenhange stehenden Gegenforderung" (§ 293 Abs 3 EO) — RIS-Justiz **RS0003964**, Stamm **OGH 9 ObA 25/88** (16.03.1988, Senat **9 ObA**), Linie bis **9 ObA 97/13z** (2013). Aktualität: `python3 tools/ris_client.py aktualitaet EO 293 --seit 1988-03-16` (Abs-3-Wortlaut trotz 2021-Novelle laut Live-Vergleich unverändert).

## Hinweis

Diese Triage ist Vorbereitung, nicht Entscheidung. Sie führen das Mandat; der Skill liefert die Karte. Quellenhygiene nach `references/quellenhygiene.md`, Zitierform nach `references/zitierweise.md`.
