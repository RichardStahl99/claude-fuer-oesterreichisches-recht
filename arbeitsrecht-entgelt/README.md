# arbeitsrecht-entgelt

Sechste Pilot-Vertikale: **Entgelt-Überzahlung und ihre Rückabwicklung im aufrechten Dienstverhältnis** (Österreich), aus Sicht beider Rollen — Dienstnehmer verteidigt sich gegen eine Rückforderung, oder Dienstgeber fordert zurück. Headline-Kompetenz ist das **Rückforderbarkeits-Gate** (`rueckforderung-gate`): condictio indebiti (§ 1431 ABGB) gegen gutgläubigen Verbrauch (OGH-Linie, objektiver Maßstab). Neu im Repo ist die Steuer-/SV-Rückabwicklungsschicht (EStG/ASVG), die es sonst nirgends gibt.

## Abgrenzung zu `arbeitsrecht-vertragsaenderung` und `arbeitsrecht-beendigung`

| | `arbeitsrecht-entgelt` | `arbeitsrecht-vertragsaenderung` | `arbeitsrecht-beendigung` |
|---|---|---|---|
| Zustand des Dienstverhältnisses | **aufrecht** | **aufrecht** | **endet** |
| Kernfrage | Ist die irrtümliche Entgelt-Überzahlung rückforderbar? Wie wird sie (steuer-/sv-rechtlich) rückabgewickelt? | Welcher Änderungsweg ist zulässig? Welche Klauseln halten einer Inhaltskontrolle stand? | Welche Beendigungsart liegt vor? Fristen? Ansprüche? |
| Leitskill | `rueckforderung-gate` (Rückforderbarkeits-Gate) | `aenderungsregime` (Änderungsweg-Gate) | `beendigungsart` |
| Typischer Auslöser | Unbemerkte Fixum-Erhöhung, Nachzahlung, DG behauptet Übergenuss und bietet (Teil-)Erlass an | Nachtrag mit Entgeltneugestaltung, Versetzungsklausel, Änderungskündigung | Kündigung, Entlassung, vorzeitiger Austritt, Zeitablauf |
| Übergang | Erhöhung war/ist gewollt (nicht bloßer Irrtum) → `arbeitsrecht-vertragsaenderung`; Konflikt eskaliert zu Kündigung/Austritt → `arbeitsrecht-beendigung`; Klage/Exekution droht → `zivilprozess-exekution` | Wenn AG Kündigung ausspricht oder Austritt erwogen wird → `arbeitsrecht-beendigung` | — |

## Skills (Pipeline)

| Skill | Aufgabe |
|---|---|
| `einstieg-entgelt` | Anwalts-Dashboard / Sofort-Triage (Rolle, Verfahrensstand, Eilfrist, Hauptanspruch, Zuständigkeit) |
| `rueckforderung-gate` | **Headline-Gate:** condictio indebiti (§ 1431 ABGB) vs. gutgläubiger Verbrauch (OGH-Linie, objektiver Maßstab RS0033826, Jud 33 neu RS0010271); Beweislast; Teilbarkeit pro Zeitraum/Position; Verjährung (3 Jahre analog § 1486 Z 5 ABGB) |
| `konkludente-erhoehung` | Abgrenzung irrtümliche Überzahlung ≠ schlüssige Gehaltserhöhung (§ 863 ABGB); Empfängerhorizont (RS0014154), enger RS0014526-Tatbestand; Cross-Route zur Vertragsänderungs-Vertikale statt Duplikation |
| `brutto-netto-steuer-sv` | Höhe & Abgaben-Rückabwicklung: Brutto/Netto-Bemessung (Prüfpunkt, keine OGH-Linie), Lohnsteuer (§ 16 Abs 2, § 77 Abs 3 EStG), SV/Höchstbeitragsgrundlage (§ 44/§ 45/§ 69 ASVG), Erlass-Falle (§ 25 EStG — vollständig offen) |
| `rueckzahlung-modalitaeten` | Aufrechnung gegen laufendes Entgelt nur bis zum Existenzminimum (§ 293 EO), Ratenvereinbarung, Anerkenntnis-Falle (§ 1375 ABGB), Verjährung/Verfall |
| `anschluss-routing` | Router zwischen Plugin-Vertikalen (`arbeitsrecht-vertragsaenderung`, `arbeitsrecht-beendigung`, `zivilprozess-exekution`), AK Wien/Anwalt und Steuerberater |

Dazu `…-schnellstart.md` und `…-werkstatt.md`.

## Zuschnitt

**In Scope:** Irrtümliche Entgelt-Überzahlung und ihre Rückabwicklung aus Sicht beider Rollen: Rückforderbarkeit (condictio indebiti vs. gutgläubiger Verbrauch), Abgrenzung zur konkludenten Erhöhung, Brutto/Netto-Frage, Lohnsteuer- und SV-Korrektur, Rückzahlungsmodalitäten (Aufrechnung, Existenzminimum, Raten, Verjährung/Verfall), Verhandlungs-/Anerkenntnis-Fallen.

**Nicht abgedeckt** (nur Verweis): Entgeltdurchsetzung Dienstnehmer→Dienstgeber (Lohnklage bei vorenthaltenem Entgelt), Insolvenz-Entgelt (IESG), Kollektivvertrags-Einstufungsstreit, individuelle Steuerplanung (→ Steuerberater), Verfahren vor dem ASG im Detail (→ `zivilprozess-exekution` bzw. AK/Anwalt).

## Grounding und Quellenanbindung

Normen werden zur Laufzeit über RIS aufgelöst (`tools/ris_client.py`). Verifizierte Gesetzesnummern: ABGB (10001622), EO (10001700), ASGG (10000813), EStG 1988 (10004570), ASVG (10008147).

### Externe Autoritäten — BMF/ÖGK/WKO

Mehrere zentrale Fragen dieser Vertikale sind **nicht** durch Bundesgesetz oder OGH-Judikatur abschließend geklärt, sondern nur durch **externe Autorität** belegt — zitierbar mit Quelle, ausdrücklich gekennzeichnet, **von der §-Permalink-Prüfung durch `tools/verify.py` ausgenommen**:

- **Brutto- oder Netto-Bemessung** der Rückforderung: keine OGH-Linie auffindbar (12 dokumentierte Suchvarianten, 0 Treffer) — einzige Quelle WKO.
- **Erlass-Falle (§ 25 EStG):** ob ein (Teil-)Erlass als Vorteil aus dem Dienstverhältnis nachversteuert wird, ist **vollständig offen** — weder BMF/LStR noch WKO/AK beantworten dies; reiner Prüfpunkt für den Steuerberater.
- **Aufrollungsfristen:** die 15.-Februar-Frist hat für Vorjahresbezüge einen Primärrechts-Anker in § 77 Abs 5 EStG (Nachbar-Tatbestand); die 31.-Mai-Frist und die **Höchstbeitragsgrundlagen-Meldemechanik** bei der ÖGK sind nur über WKO- bzw. ÖGK-Sekundärquellen belegt.

Diese Einschränkung gilt für alle Vertikalen, die eine Verwaltungspraxis oder einen Kollektivvertrag als Rechtsgrundlage heranziehen — nicht nur für `arbeitsrecht-entgelt`.

## Architektur (Phase-3-Muster)

Nutzt die geteilten Grundlagen `references/zitierweise.md` und `references/methodik-buergerliches-recht.md` **unverändert**; `tools/ris_client.py` erhielt die verifizierten Gesetzesnummern (siehe Grounding-Abschnitt oben).

## Verifikation

Regressionsfall: `testakten/entgelt-ueberzahlung/` (sachverhalt.md + loesung.md, fiktiv/anonymisiert). Definition of Done: Aus der Test-Akte entsteht eine Triage, deren Gate-Ergebnis (rückforderbar ja/nein/teilweise, pro Zeitraum/Position) korrekt getroffen wird und deren Norm-/Judikaturfundstellen live über RIS auflösen — mit Ausnahme der externen Autoritäten (WKO/ÖGK/BMF; kein RIS-Permalink; aus `verify.py`-Check ausgenommen).

## Hinweis

Output ist anwaltliche Vorbereitung, keine Rechtsberatung und keine verbindliche Entscheidung. § 9 RAO (Verschwiegenheit), DSGVO/DSG gelten. Jede Fundstelle und jeden Betrags-/Fristenwert über RIS prüfen; keine Geschäftszahl oder RS-Nummer aus Modellwissen übernehmen.
