# Design — Vertikale `arbeitsrecht-entgelt`

**Stand:** 2026-07-08 · **Status:** Spec (freigegeben im Dialog, schriftliche Review ausstehend) · **Repo:** claude-fuer-oesterreichisches-recht · **Phase:** 7 (6. Fach-Vertikale)

> Keine Rechtsberatung. Alle Normen/Geschäftszahlen werden zur Implementierungszeit **live über `tools/ris_client.py` (RIS)** verifiziert — keine GZ/RS-Nummer aus Modellwissen (`references/quellenhygiene.md`). Wo diese Spec Normen nennt, sind sie **Arbeitshypothesen mit Prüfpflicht**.

---

## 1. Kontext & Motivation

Auslöser ist ein realer Fall (Details in der **lokalen, nicht committeten** Akte `testakten/lohnzahlung/`): Ein Dienstgeber teilt dem Dienstnehmer nach ~15 Monaten mit, dessen Gehalt sei irrtümlich überzahlt worden (Fixum ab Juli-Abrechnung 2025 rückwirkend per April 2025 erhöht, inkl. Nachzahlungspositionen), und bietet an: **2/3 der Überzahlung werden erlassen, 1/3 zahlt der Dienstnehmer zurück.** Die Aufzeichnungen des Dienstgebers (Excel) weichen von denen des Dienstnehmers ab. Der Dienstnehmer hat die Erhöhung nach eigener Angabe **nicht bewusst bemerkt** und das Gehalt laufend verbraucht.

Die vier Fallfragen sind zugleich die Kompetenzlücke des Repos:

1. Greift **gutgläubiger Verbrauch** gegen die Rückforderung?
2. Liegt eine **konkludente Gehaltserhöhung** vor?
3. Welche **Lohnsteuer-/SV-Folgen** hat das Angebot (Rückzahlung *und* Erlass)?
4. Wie ist **vorzugehen** (Beweise, Fristen, Verhandlung, keine Anerkenntnis-Falle)?

Keine bestehende Vertikale deckt das: `arbeitsrecht-beendigung` = das Verhältnis endet; `arbeitsrecht-vertragsaenderung` = die Bedingungen ändern sich prospektiv; **`arbeitsrecht-entgelt` = Geldflüsse im laufenden Verhältnis rückabwickeln** (bereicherungsrechtliche + steuer-/sv-rechtliche Schicht). Neu ist insbesondere die Steuer-/SV-Rückabwicklungskompetenz (EStG/ASVG), die es sonst nirgends im Repo gibt.

## 2. Umfang & Abgrenzung

**In Scope:** Irrtümliche Entgelt-Überzahlung und ihre Rückabwicklung aus Sicht beider Rollen (DN verteidigt / DG fordert): Rückforderbarkeit (condictio indebiti vs. gutgläubiger Verbrauch), Abgrenzung zur konkludenten Erhöhung, Brutto/Netto-Frage, Lohnsteuer- und SV-Korrektur, Rückzahlungsmodalitäten (Aufrechnung, Existenzminimum, Raten, Verjährung/Verfall), Verhandlungs-/Anerkenntnis-Fallen.

**Naht zu Schwester-Vertikalen:** konkludente Änderung dem Grunde nach → `arbeitsrecht-vertragsaenderung` (`aenderungsregime`, § 863 ABGB — dort bereits RIS-gegroundet); Eskalation zur Klage/Exekution → `zivilprozess-exekution`; Beendigungsszenarien → `arbeitsrecht-beendigung`. **Keine Duplikation:** der Entgelt-Skill behandelt nur die entgeltspezifische Abgrenzung und routet.

**Out of Scope (YAGNI — nur weiterleiten):** Entgeltdurchsetzung DN→DG (Lohnklage), Insolvenz-Entgelt (IESG), KV-Einstufungsstreit, individuelle Steuerplanung (→ Steuerberater), Verfahren vor dem ASG im Detail.

## 3. Skill-Spine (6 Skills — Muster `einstieg → Gate → Spezial → routing`)

Jeder Skill folgt dem Repo-Aufbau (Frontmatter mit „Kein deutsches Recht.", `## Fachlicher Anker`, `## Einsatzlage`, Triage-Tabellen, Risiko-Ampel, Router; Laufzeit-Grounding via `linie`/`leit`/`aktualitaet`).

1. **`einstieg-entgelt`** — Anwalts-Dashboard nach `references/anwalts-dashboard-konvention.md`. Sofort-Triage: Rolle (DN/DG), Verfahrensstand (innerbetrieblich / außergerichtlich / ASG), Eilfrist (läuft eine Antwortfrist auf ein Rückzahlungsverlangen? Verjährung/Verfall im Blick), Hauptanspruch (Rückforderung / Abwehr / Differenzanspruch), Zuständigkeit (ASG, ASGG). Risiko-Ampel; Router. Genau eine Rückfrage (typisch: „Gibt es das Rückzahlungsverlangen schriftlich mit Betrag und Zeitraum?").

2. **`rueckforderung-gate`** *(Headline-Gate)* — Die alles steuernde Weiche: **Ist die irrtümliche Zahlung überhaupt rückforderbar?**
   - Anspruchsgrundlage condictio indebiti (**§ 1431 ABGB**, GNR vorhanden);
   - OGH-Linie **gutgläubiger Verbrauch** von Arbeitsentgelt (Suchanker: „gutgläubiger Verbrauch", „Übergenuss", Senate 8/9 ObA): objektiver Maßstab — Gutgläubigkeit entfällt, wenn der Empfänger die Überzahlung **erkennen musste**; Kriterien sammeln (Erkennbarkeit nach Abrechnungsbild, Höhe des Sprungs, Plausibilität aus Vertragslage, Position des DN);
   - Verbrauch als zweite Voraussetzung (laufende Lebensführung vs. feststellbare Bereicherung);
   - Beweislastverteilung (wer behauptet/beweist Unredlichkeit bzw. Verbrauch — über RIS-Linie klären, nicht aus Modellwissen);
   - Teilbarkeit: Gate kann pro Zeitraum/Position unterschiedlich ausgehen (z. B. auffällige Nachzahlungszeile vs. unauffällige laufende Erhöhung).
   - Ausgang A (gutgläubig verbraucht) → Rückforderung scheitert, Angebot des DG ist Verhandlungsmasse; Ausgang B → Höhe & Modalitäten (Skills 4–5).

3. **`konkludente-erhoehung`** — Abgrenzung **irrtümliche Überzahlung ≠ schlüssige Gehaltserhöhung** (§ 863 ABGB): bloße wiederholte Zahlung ohne Erklärungswert bindet nicht — Anker an die in `arbeitsrecht-vertragsaenderung` bereits gegroundete Linie (vorbehaltlose wiederholte Erhöhung, Empfängerhorizont); Wirkung einer **Schriftformklausel** im DV und ihres konkludenten Abgehens; Konsequenz für die Zukunft (darf der DG einseitig auf das Vertragsgehalt zurückgehen? — ja, wenn keine Änderung zustande kam; sonst Route Änderungsregime). **Cross-Route** statt Duplikation.

4. **`brutto-netto-steuer-sv`** — Die Rückabwicklungsschicht (neu im Repo):
   - **Was schuldet der DN zurück — brutto oder netto?** OGH-Linie über RIS klären; Zusammenspiel mit der Frage, wer LSt/SV-Anteile vom Fiskus/Träger zurückholt;
   - **Lohnsteuer:** Rückzahlung von Arbeitslohn als Werbungskosten (**§ 16 Abs 2 EStG** — zu verifizieren) im Jahr der Rückzahlung; Aufrollung durch den DG bei Rückzahlung im laufenden Kalenderjahr; Jahressechstel-Nebenwirkungen;
   - **SV:** Beitragsgrundlagen-Korrektur nach ASVG; **Höchstbeitragsgrundlagen-Effekt**: lag das Gehalt schon vor der Überzahlung über der HBGl (monatliche SV-Grundlage gedeckelt), fiel auf den Überzahlungsteil **keine SV** an — dann gibt es SV-seitig nichts zurückzuholen und das „Brutto" der Rückforderung ist entsprechend zu korrigieren;
   - **Die Erlass-Falle:** wird ein Teil der Rückforderung **nachgesehen**, ist zu prüfen, ob die Nachsicht als **Vorteil aus dem Dienstverhältnis** lohnsteuer-/beitragspflichtig wird (Angebot „2/3 Erlass" kann netto teurer sein als es aussieht — Prüfpunkt, BMF-/EStG-Quellen als externe Autorität kennzeichnen);
   - Ausgabeform: Rechentabelle „Position → brutto → LSt-Effekt → SV-Effekt → netto wirksam".

5. **`rueckzahlung-modalitaeten`** — Wenn (teilweise) zurückzuzahlen ist:
   - **Aufrechnung** gegen laufendes Entgelt nur bis zum **Existenzminimum** (§ 293 EO — GNR vorhanden; Pfändungsschutz bei Aufrechnung);
   - Ratenvereinbarung, Fälligkeit, Sicherung;
   - **Anerkenntnis-Falle:** Unterschrift unter „Rückzahlungsvereinbarung" kann konstitutives Anerkenntnis sein und das Gate (Skill 2) nachträglich entwerten — vor Unterschrift immer Gate-Ergebnis festhalten, Vorbehalt formulieren;
   - **Verjährung/Verfall:** einschlägige Frist für Rückforderung von Entgelt-Übergenüssen über RIS-Linie klären (allgemeine Bereicherungsverjährung vs. kürzere Fristen bei periodischen Bezügen — nicht aus Modellwissen); KV-/vertragliche Verfallklauseln auf DG-Rückforderungen prüfen.

6. **`anschluss-routing`** — Querverweise: `arbeitsrecht-vertragsaenderung` (Änderungsregime/Klauseln), `arbeitsrecht-beendigung` (wenn der Konflikt kippt), `zivilprozess-exekution` (Klage/Exekution), AK/Arbeitsrechtsanwalt (verbindliche Beurteilung), Steuerberater (Aufrollung, Werbungskosten, Arbeitnehmerveranlagung).

## 4. Test-Akte (anonymisiert) — `testakten/entgelt-ueberzahlung/`

Layout wie bestehende Akten: `sachverhalt.md` (fiktiv) + `loesung.md` (Musterlauf, ausschließlich RIS-auflösbare Zitate).

**Anonymisierung — harte Vorgabe (Repo ist öffentlich):**
- Die **echte Akte `testakten/lohnzahlung/` wird nie committet** → Eintrag in `.gitignore` (Bestandteil dieser Phase). Echte Abrechnungen, Klarname, SVNR, IBAN, Adresse, Arbeitgeber, Personalnummern, Kennwort bleiben lokal.
- Fiktiver Zwilling mit **gefuzzten Figuren**, die die doktrinellen Verhältnisse erhalten: Angestellter eines IT-Unternehmens („MUSTER IT Consulting AG"), Fixum laut DV **14 × 5.100 €** (Jahreszielgehalt 96.400 € mit variablem Anteil 25.000 €), ab der Juli-Abrechnung kommentarlos **14 × 5.950 €** inkl. Nachzahlung rückwirkend per April; Entdeckung durch den DG nach ~15 Monaten; Angebot 2/3-Erlass gegen 1/3-Rückzahlung; abweichende Aufstellungen. Beträge so wählen, dass **kein realer Betrag** aus der echten Akte vorkommt (Grep-Gate, s. § 6) — die HBGl-Frage wird im Zwilling als Variante behandelt (ein Teil über, ein Teil unter der HBGl), damit die Lösung beide Fälle zeigt.
- `loesung.md` läuft die Skill-Kette ab: einstieg → Gate → konkludente Erhöhung → Steuer/SV-Tabelle → Modalitäten → Routing.

**Privater Deliverable (lokal, nicht Teil des Commits):** `testakten/lohnzahlung/analyse.md` — dieselbe Skill-Kette auf die **echten** Zahlen angewandt, inkl. Kontrollrechnung der Überzahlung (reales Monats-Delta ab April 2025 + Sonderzahlungseffekte; konkrete Beträge nur lokal) zum Abgleich mit dem Excel des DG, Beantwortung der vier Fallfragen, `[noch zu klären]`-Liste (Salary Sheet, Excel, schriftliche Fassung des Angebots).

## 5. Grounding & neue Gesetzesnummern

**Bereits registriert:** ABGB (§§ 863, 1431), EO (§ 293), AngG, ASGG, ArbVG, UrlG, ZPO/JN.

**Neu im LAW-Dict von `ris_client.py`** (Erweiterungspunkt; jede GNR live auf HTTP 200 verifiziert, nie geraten):
- **EStG 1988** — § 16 Abs 2 (Rückzahlung als Werbungskosten), § 25 (Vorteil aus dem Dienstverhältnis), ggf. Aufrollungs-Norm (§ 77 — verifizieren).
- **ASVG** — Beitragsgrundlagen (§§ 44 ff, HBGl § 45 — verifizieren), ggf. Rückforderung/Berichtigung von Beiträgen (§ 69 — verifizieren).

**Wrinkle — Verwaltungspraxis ist kein Gesetz:** BMF-Materialien (LStR) und ÖGK-Praxis sind wie der IT-KV **externe Autoritäten**: zitierbar mit Quelle, gekennzeichnet, **von der §-Permalink-Prüfung ausgenommen** (bestehender Mechanismus für Nicht-RIS-Quellen). Keine Blindzitate aus Modellwissen.

## 6. Invarianten & Qualitäts-Gates (Repo-Disziplin)

- `references/zitierweise.md` + `references/methodik-buergerliches-recht.md` **UNVERÄNDERT** (sha256-Pins in `verify.py`; per `git diff` belegt).
- `verify.py` grün: neue GNR registriert + HTTP 200; alle §-Zitate auflösbar; JSON valide; smoke grün.
- **Anonymisierungs-Grep-Gate vor Commit** über alle zu committenden Dateien; Verbotsliste u. a.: Klarname, Arbeitgeber-Kennungen, Personal-/Versicherungsnummer, IBAN-Fragmente, Straße, PDF-Kennwort, alle echten Beträge und Kennungen (vollständige Verbotsliste nur lokal: `testakten/lohnzahlung/verbotsliste.txt`, gitignored) und Dateinamen der echten PDFs.
- `.gitignore`-Eintrag `testakten/lohnzahlung/` **vor** jedem weiteren Commit dieser Phase.
- **Adversariale Rechts-Review** (Subagent) auf Skills + Test-Akte: jede §-Nummer, Frist, Schwelle gegen RIS/Sekundärquellen; Must-fix vor Commit.
- Marketplace-Eintrag (6. Plugin), README-Roadmap-Update.

## 7. Plugin-Packaging

`arbeitsrecht-entgelt/` mit:
- `.claude-plugin/plugin.json` (name, version 0.1.0, description, license `Apache-2.0 OR MIT`, author RichardStahl99, homepage, keywords: entgelt, lohnzahlung, ueberzahlung, rueckforderung, condictio-indebiti, gutglaeubiger-verbrauch, §1431, §863, estg, asvg, existenzminimum, oesterreich);
- `arbeitsrecht-entgelt-schnellstart.md`, `arbeitsrecht-entgelt-werkstatt.md`, `README.md`;
- `skills/<6 slugs>/SKILL.md`.

## 8. Build-Sequenz (Grobplan — Detailplan via writing-plans)

1. `.gitignore`: `testakten/lohnzahlung/` (sofort, vor allem anderen).
2. `ris_client.py`: EStG/ASVG registrieren, GNR live verifizieren; `smoke`.
3. RIS-Recherchephase (Sonnet-Agenten, parallel): OGH-Linien gutgläubiger Verbrauch/Übergenuss, Brutto/Netto-Rückforderung, Verjährung von Übergenüssen, § 863-Anker (bestehende Vertikale wiederverwenden); Sekundärquellen-Wegweiser (AK/WKO/BMF) via Perplexity/Websuche — nur als gekennzeichnete externe Autorität.
4. Plugin-Gerüst + 6 Skills (Sonnet-Rohentwürfe nach Muster, Endredaktion Hauptmodell).
5. schnellstart + werkstatt + README + marketplace.
6. **Private Fallanalyse** `testakten/lohnzahlung/analyse.md` (lokal; echte Zahlen; vier Fallfragen; Kontrollrechnung).
7. Anonymisierte Test-Akte `testakten/entgelt-ueberzahlung/` (sachverhalt + loesung).
8. Adversariale Rechts-Review → Must-fixes.
9. `verify.py` + Anonymisierungs-Grep-Gate + `git diff` Grundlagen → Commit(s) auf Feature-Branch, PR, **Bot-Reviews lesen** vor Merge.
10. README-Roadmap aktualisieren.

## 9. Offene Punkte → als `[noch zu klären]` in der Fallanalyse bzw. Laufzeit-Triagefragen

- **Salary Sheet** (unterfertigt, variabler Anteil) und **Excel-Aufstellung des DG** liegen der Akte noch nicht bei → nachreichen; bis dahin trägt die Kontrollrechnung.
- Welcher **Zeitraum und Gesamtbetrag** wird vom DG behauptet (brutto oder netto?) — Grundlage der 2/3:1/3-Rechnung.
- Gibt es das **Angebot schriftlich**? (Beweis + Auslegung; mündlich ≠ verbindlich dokumentiert)
- Wurde vom DN je eine Erklärung abgegeben, die als **Anerkenntnis** gedeutet werden könnte?
