# Arbeitsrecht (Entgelt) — Werkstatt

> Ausführliche Fassung für die Arbeit im Plugin. Ergänzt die Skills unter `skills/` und die geteilten `references/`. Österreichisches Recht; jede Fundstelle und jeden Betrags-/Fristenwert über RIS (`tools/ris_client.py`) verifizieren.

## Zweck und Abgrenzung

Sechste **Pilot-Vertikale**: **Entgelt-Überzahlung und ihre Rückabwicklung im aufrechten Dienstverhältnis**. Gewählt, weil hier eine Kompetenzlücke des Repos lag, die keine bestehende Vertikale abdeckt: `arbeitsrecht-beendigung` = das Verhältnis endet; `arbeitsrecht-vertragsaenderung` = die Bedingungen ändern sich prospektiv; **`arbeitsrecht-entgelt` = Geldflüsse im laufenden Verhältnis rückabwickeln** (bereicherungsrechtliche + steuer-/sv-rechtliche Schicht). Headline-Kompetenz ist das **Rückforderbarkeits-Gate** (`rueckforderung-gate`) — condictio indebiti gegen gutgläubigen Verbrauch. Neu im Repo ist insbesondere die Steuer-/SV-Rückabwicklungskompetenz (EStG/ASVG), die es sonst nirgends gibt.

**Nicht abgedeckt** (nur verweisen): Entgeltdurchsetzung DN→DG (Lohnklage bei vorenthaltenem Entgelt), Insolvenz-Entgelt (IESG), Kollektivvertrags-Einstufungsstreit, individuelle Steuerplanung (→ Steuerberater), Verfahren vor dem ASG im Detail (→ `zivilprozess-exekution` bzw. AK/Anwalt).

## Pipeline der Skills

```
einstieg-entgelt                   (Dashboard: Rolle, Verfahrensstand, Eilfrist, Hauptanspruch, Zuständigkeit)
        |
        v
rueckforderung-gate                 (Headline-Gate: condictio indebiti § 1431 ABGB vs. gutgläubiger Verbrauch — Ausgang A/B, pro Zeitraum/Position)
        |
        |-- Erhöhung ggf. gewollt -> konkludente-erhoehung        (Abgrenzung Übergenuss vs. § 863 ABGB Erhöhung; Cross-Route Vertragsänderung)
        |-- Ausgang B (rückforderbar) -> brutto-netto-steuer-sv   (Brutto/Netto, § 16 Abs 2 EStG, § 45 ASVG HBGl-Effekt, Erlass-Falle § 25 EStG)
        |-- Höhe steht fest ------> rueckzahlung-modalitaeten     (§ 293 EO Existenzminimum, Ratenmodell, Anerkenntnis-Falle, Verjährung)
        v
anschluss-routing                   (Router: Vertragsänderung / Beendigung / Zivilprozess-Exekution / AK / Steuerberater)
```

## Musterdurchlauf: Fixum-Überzahlung mit Erlass-Angebot

**Hinweis zur Test-Akte:** Der vollständige Regressionsfall — `sachverhalt.md` + `loesung.md` unter `testakten/entgelt-ueberzahlung/` — entsteht erst in einer Folge-Aufgabe (Anonymisierte Test-Akte) und existiert zum Zeitpunkt dieses Dokuments **noch nicht**. Dieser Musterdurchlauf verwendet bereits die dafür vorgesehenen fiktiven Eckdaten aus der Design-Spec (`docs/superpowers/specs/2026-07-08-arbeitsrecht-entgelt-design.md` § 4), damit die Skill-Kette an einem konkreten Beispiel gezeigt werden kann. Sobald `testakten/entgelt-ueberzahlung/` angelegt ist, wird dieser Abschnitt auf den dortigen Pfad verweisen. **Alle Zahlen fiktiv/illustrativ.** Keine Rechtsberatung.

**Ausgangslage (fiktiv):** Angestellte:r bei der **MUSTER IT Consulting AG** (fiktiv); aufrechtes Dienstverhältnis. Fixum laut Dienstvertrag **14 × 5.100 €** (Jahreszielgehalt 96.400 €, davon variabler Anteil 25.000 €). Ab der **Juli-Abrechnung** zahlt der Dienstgeber **kommentarlos 14 × 5.950 €** — inklusive einer **Nachzahlungszeile rückwirkend per April** (3 × 850 € für April bis Juni). Der Dienstgeber entdeckt die Überzahlung erst nach **rund 15 Monaten** und bietet an: **2/3 der Überzahlung werden erlassen, 1/3 zahlt der Dienstnehmer zurück.** Die Aufstellungen von Dienstgeber und Dienstnehmer über Zeitraum und Gesamthöhe **weichen voneinander ab**. Ein schriftliches Angebot liegt (Stand dieses Musterdurchlaufs) noch nicht vor.

---

### (1) Einstieg-Dashboard (`einstieg-entgelt`)

| Punkt | Befund | Quelle |
|---|---|---|
| Rolle | Dienstnehmer:in verteidigt sich gegen ein Rückforderungsverlangen | Mandantengespräch |
| Verfahrensstand | Innerbetrieblich — mündliches Erlass-/Rückzahlungsangebot, **noch keine schriftliche Fassung** | Gesprächsnotiz |
| **Eilfrist** | Keine unmittelbare Abzugsdrohung von der nächsten Abrechnung angekündigt; formlose Stellungnahmefrist zum Angebot läuft | Mandantenangabe → `rueckzahlung-modalitaeten` |
| **Rückforderbarkeit** | Sprung + Nachzahlungszeile (auffällig) vs. laufende Erhöhung (unauffällig) — getrennt zu beurteilen | Abrechnungshistorie → `rueckforderung-gate` |
| Vertragslage | Erhöhung „aus heiterem Himmel", keine Ankündigung, keine Bestätigung im Umfeld erkennbar | Dienstvertrag, Sachverhalt → `konkludente-erhoehung` |
| Steuer/SV | Angebot bezieht sich (nach Aktenlage) auf Brutto-Beträge; (Teil-)Erlass im Raum | DG-Aufstellung, Angebot mündlich → `brutto-netto-steuer-sv` (Brutto/Netto: externe Autorität, kein Primärrecht; Erlass-Folge: Prüfpunkt) |

**Risiko-Ampel:**

- 🔴 **Abweichende Aufstellungen (fiktiv)** — die DG-Aufstellung ist mit den eigenen Abrechnungen nicht deckungsgleich; ohne eigene Gegenrechnung ist weder das Gate-Ergebnis noch die Höhe belastbar nachprüfbar.
- 🟠 **Erlass-Angebot steuerlich ungeprüft** — 2/3-Erlass (fiktiv) könnte als Vorteil aus dem Dienstverhältnis (§ 25 EStG) nachversteuert werden; vollständig offener Prüfpunkt.
- 🟠 **Kein schriftliches Angebot** — mündliche Zusagen sind im Streitfall nicht beweisbar; schriftliche Fassung vor jeder weiteren Verhandlung verlangen.

---

### (2) Rückforderungs-Gate (`rueckforderung-gate`)

Erkennbarkeits-Prüftabelle, getrennt nach Position:

| Kriterium | Nachzahlungszeile (3 × 850 € April–Juni, in Juli-Abrechnung, fiktiv) | Laufende Erhöhung (monatlich 850 € ab Juli, fiktiv) |
|---|---|---|
| Sprunghöhe | punktuell, mehrere Monate rückwirkend in einer Zeile | ca. +16 % gegenüber dem bisherigen Fixum — spürbar, aber ins laufende Fixum eingearbeitet |
| Abrechnungsbild | **gesondert ausgewiesene Nachzahlungszeile** → auffällig | **unauffällig** in den laufenden Fixum-Betrag eingearbeitet, keine Kennzeichnung |
| Plausibler Anlass | kein erkennbarer Anlass (keine Beförderung, keine KV-Erhöhung dieser Größenordnung) | ebenso kein erkennbarer Anlass |
| Position/Einblick | keine Lohnverrechnungs-/Personalfunktion des Dienstnehmers (fiktiv) | dito |
| Hinweis des Dienstgebers | keiner — „kommentarlos" | keiner |

**Vorläufige Einschätzung (Prüfpunkt, keine Entscheidung):** Die **Nachzahlungszeile** trägt das stärkste Erkennbarkeits-Indiz (Analogie T8 — gesonderte, auffällige Zeile) und tendiert eher zu **Ausgang B** (rückforderbar); die **unauffällige laufende Erhöhung** in den Folgemonaten spricht eher für **Ausgang A** (gutgläubiger Verbrauch), da kein einzelnes Kriterium der Prüftabelle dagegen spricht. Das Gate ist damit **teilbar** und pro Position gesondert zu dokumentieren — keine pauschale Antwort für den Gesamtbetrag.

**Verjährung:** Bei Entdeckung nach ~15 Monaten ist die 3-Jahres-Frist (analog § 1486 Z 5 ABGB, OGH 9 ObA 157/97x) für keinen Teilbetrag auch nur annähernd erreicht — kein Verjährungseinwand zum jetzigen Zeitpunkt, aber im Auge zu behalten, falls sich die Verhandlung über Jahre hinzieht.

| Aspekt | Ergebnis |
|---|---|
| Nachzahlungszeile (3 × 850 €, fiktiv) | tendiert zu Ausgang B — Erkennbarkeit wahrscheinlich zu bejahen |
| Laufende Erhöhung (850 €/Monat, fiktiv) | tendiert zu Ausgang A — gutgläubiger Verbrauch wahrscheinlich |
| Verjährung | (noch) kein Thema bei ~15 Monaten |

---

### (3) Konkludente Erhöhung (`konkludente-erhoehung`)

Für den Teil, der im Gate zu Ausgang A tendiert (laufende Erhöhung), ist zusätzlich zu prüfen, ob die Erhöhung nicht doch **gewollt** war:

- **RS0014526-Tatbestand** (mehrjährig, mehrfach — Fallbeispiel sechsmal in vier Jahren) ist bei einer **einmaligen** Fixum-Erhöhung über rund 15 Monate **nicht erfüllt**.
- **Empfängerhorizont (RS0014154):** Der Dienstgeber hat die Erhöhung nie angekündigt, erläutert oder in Gehaltsgesprächen bestätigt — „kommentarlos" spricht objektiv **gegen** den Eindruck einer gewollten Erhöhung, nicht dafür.
- **Schriftformklausel (falls im DV vorhanden):** bleibt unberührt — eine einmalige, unkommunizierte Zahlung überwindet die hohe Hürde des konkludenten Abgehens (RS0038673 T1) **nicht**.

**Ergebnis: Ausgang A — keine schlüssige Änderung.** Der Dienstgeber darf **pro futuro** auf das ursprüngliche Fixum (14 × 5.100 €, fiktiv) zurückgehen; die Rückforderung **für die Vergangenheit** bleibt ausschließlich eine Frage des Gate-Ergebnisses aus Schritt (2). Kein Wechsel zur Schwester-Vertikale `arbeitsrecht-vertragsaenderung` — dort erst relevant, wenn der Dienstgeber das Entgelt künftig formal (mit Nachtrag oder Änderungskündigung) anpassen will.

---

### (4) Brutto-Netto-Steuer-SV (`brutto-netto-steuer-sv`)

| Position (Zeitraum/Art, fiktiv) | Brutto-Betrag | LSt-Effekt | SV-Effekt | Netto wirksam |
|---|---|---|---|---|
| Nachzahlungszeile (3 × 850 € April–Juni) | € (fiktiv, s. Gesamtsumme unten) | Aufrollung im selben Kalenderjahr möglich, sofern Rückzahlung noch im Jahr des Zuflusses erfolgt (§ 77 Abs 3 EStG) | Höchstbeitragsgrundlagen-Frage offen — **Prüfpunkt, live über ÖGK-Quelle zu klären**, ob Fixum + Nachzahlung die monatliche HBGl über- oder unterschreitet | € _____ |
| Laufende Erhöhung (Ausgang A, gutgläubig verbraucht) | entfällt — Ausgang A schließt Rückforderung für diesen Teil aus | entfällt | entfällt | € 0 |
| **Verbleibende Forderung (nur Nachzahlungszeile, Ausgang B)** | € (fiktiv) | § 16 Abs 2 Satz 2 EStG — gesetzliche DG-Pflicht zur Berücksichtigung beim laufenden Arbeitslohn im aufrechten DV | s. o. | € _____ |

- **Brutto oder netto?** Das Angebot (2/3 Erlass : 1/3 Rückzahlung) bezieht sich nach Aktenlage auf eine vom Dienstgeber genannte Brutto-Summe — **Prüfpunkt, keine gesicherte Rechtslage** (keine OGH-Linie, nur WKO als externe Autorität). Die Brutto-Zahl des Dienstgebers ist **nicht unwidersprochen** zu akzeptieren, insbesondere solange der Höchstbeitragsgrundlagen-Effekt nicht geprüft ist.
- **HBGl-Prüfpunkt:** Ob der Anteil oberhalb der monatlichen Höchstbeitragsgrundlage liegt (dann kein SV-Effekt auf diesen Teil) oder darunter (dann § 69 Abs 1 ASVG-Weg), ist **live** zu klären — diese Frage bleibt in diesem Musterdurchlauf bewusst als Variable offen und wird die künftige Test-Akte anhand konkreter Zahlen für beide Konstellationen zeigen.
- **Erlass-Falle (§ 25 EStG) — vollständig offen:** Das 2/3-Erlass-Angebot (fiktiv) ist **vor** jeder Unterschrift mit dem Steuerberater zu klären. Keine österreichische Quelle beantwortet, ob der erlassene Teil als Vorteil aus dem Dienstverhältnis nachzuversteuern ist.

---

### (5) Rückzahlungsmodalitäten (`rueckzahlung-modalitaeten`)

- **Kein Abzug angekündigt oder erfolgt** — der Dienstgeber hat (nach Aktenlage) bislang keinen einseitigen Lohnabzug vorgenommen, sondern ein Verhandlungsangebot unterbreitet. Sollte eine Aufrechnung angekündigt werden, gilt: nur bis zum Existenzminimum (§ 293 Abs 3 EO); die drei Ausnahmen greifen beim laufenden Übergenuss nach der WKO-Einschätzung typischerweise nicht.
- **Anerkenntnis-Falle — hier besonders scharf:** Da das Gate **gemischt** ausfällt (Nachzahlungszeile tendenziell Ausgang B, laufende Erhöhung tendenziell Ausgang A), darf eine etwaige schriftliche Fassung des 2/3-Erlass/1/3-Rückzahlungs-Angebots **nicht** vorbehaltlos unterschrieben werden — sonst droht ein konstitutives Anerkenntnis (§ 1375 ABGB, RS0032496), das den günstigen Teil des Gate-Ergebnisses (Ausgang A für die laufende Erhöhung) nachträglich entwertet.
- **Vorbehaltsformel zwingend:** „ohne Anerkennung einer Rechtspflicht, zur Vermeidung von Nachteilen" — vor jeder Unterschrift, solange das Gate-Ergebnis nicht abschließend dokumentiert ist.
- **Beweise sichern:** eigene Abrechnungshistorie, vollständige DG-Aufstellung, eigene Gegenrechnung der Differenzen — ohne diese drei Unterlagen bleibt weder das Gate noch die Rechentabelle aus Schritt (4) belastbar.

---

### (6) Routing / Nächste Schritte (`anschluss-routing`)

| Handlungsbedarf | Stelle | Begründung |
|---|---|---|
| **Schriftliche Fassung des Angebots verlangen** | Dienstgeber | mündliche Zusagen (Ratenmodell, Erlass) sind im Streitfall nicht beweisbar |
| **Vorbehalt vor jeder Unterschrift** | schriftlich an Dienstgeber | sichert das gemischte Gate-Ergebnis, verhindert konstitutives Anerkenntnis |
| Verbindliche Beurteilung, Verhandlungsstrategie | AK Wien / Arbeitsrechtsanwalt | kein Ergebnis ohne Anwaltsmandat; Teilbarkeit des Gates verhandeln |
| Steuerliche Prüfung des Erlasses, HBGl-Meldemechanik, Aufrollungsfristen | Steuerberater / Lohnverrechnung | § 25 EStG-Erlass-Falle vollständig offen; § 45 ASVG-Effekt und § 77 EStG-Aufrollung fachkundig klären |

**Kein Kündigungs-/Entlassungsszenario, keine Klage anhängig** → weder `arbeitsrecht-beendigung` noch `zivilprozess-exekution` derzeit aktiv; Beweissicherung und Steuerprüfung sind vorrangig.

---

## Fünf Merkpunkte (häufige Fehlerorte)

1. **Das Gate ist teilbar — nicht pauschal urteilen.** Eine auffällige Nachzahlungszeile und eine unauffällige laufende Erhöhung können unterschiedlich ausgehen (Ausgang A und B im selben Fall); jede Position gesondert dokumentieren.
2. **Kommentarlose Erhöhung ist kein Angebot.** Ohne Ankündigung, Erläuterung oder Bestätigung durch den Dienstgeber spricht der Empfängerhorizont (RS0014154) gegen eine gewollte Erhöhung — RS0014526 hilft ohnehin nur bei mehrjähriger, mehrfacher Wiederholung.
3. **Brutto/Netto ist kein gesichertes Recht.** Keine OGH-Linie gefunden — nur WKO als externe Autorität. Die Brutto-Forderung des Dienstgebers nicht unwidersprochen als Rechenbasis akzeptieren, insbesondere vor Prüfung des Höchstbeitragsgrundlagen-Effekts.
4. **Erlass ist keine steuerliche Unbedenklichkeit.** § 25 EStG-Anwendung auf einen Rückforderungs-Erlass ist vollständig offen — vor jeder Unterschrift mit dem Steuerberater klären, nicht als geklärt behaupten.
5. **Kein Anerkenntnis vor geklärtem Gate.** Gerade bei einem gemischten Gate-Ergebnis kann eine vorbehaltlose Unterschrift den günstigeren Teil (gutgläubiger Verbrauch) nachträglich abschneiden — Vorbehaltsformel ist Pflicht.

## Quellenanbindung (verpflichtend)

- Normen über RIS-Permalink: `python3 tools/ris_client.py norm ABGB 1431` (condictio indebiti), `norm ABGB 1437` (Redlichkeit), `norm ABGB 1486` (Verjährung), `norm ABGB 863` (konkludenter Konsens), `norm EO 293` (Aufrechnung/Existenzminimum), `norm ESTG 16` / `25` / `67` / `77` (Lohnsteuer-Rückabwicklung), `norm ASVG 44` / `45` / `69` (Beitragsgrundlage/HBGl).
- Judikatur live: `python3 tools/ris_client.py judikatur "gutgläubiger Verbrauch Übergenuss" --gericht OGH` (Arbeitsrecht = **ObA-Senat, 8./9. Senat**).
- **Brutto/Netto-Bemessung, HBGl-Meldemechanik, Aufrollungsfristen (WKO/ÖGK/BMF)** stets live beziehen — nie aus Modellwissen. Das sind externe Autoritäten, keine RIS-permalink-fähigen Bundesgesetze (→ Grounding-Abschnitt, README).
- Keine GZ/RS-Nummer aus Modellwissen (`references/quellenhygiene.md`).

## Architektur (Phase-3-Muster)

Nutzt `references/zitierweise.md` und `references/methodik-buergerliches-recht.md` **unverändert**; `tools/ris_client.py` erhielt die verifizierten Gesetzesnummern ABGB (10001622), EO (10001700), ASGG (10000813), EStG 1988 (10004570), ASVG (10008147).

## Verifikation

Regressionsfall `testakten/entgelt-ueberzahlung/` (sachverhalt.md + loesung.md) — **wird in einer Folge-Aufgabe angelegt**, noch nicht Teil dieses Commits. Definition of Done, sobald erstellt: muss die Gate-Teilbarkeit (Nachzahlungszeile vs. laufende Erhöhung) korrekt treffen, keine deutschen Kontrastbegriffe („Entreicherung", „betriebliche Übung") verwenden und ausschließlich RIS-auflösbare Fundstellen liefern — mit Ausnahme der externen Autoritäten (WKO/ÖGK/BMF; kein RIS-Permalink; aus `verify.py`-Check ausgenommen).

## Berufsrechtlicher Rahmen

§ 9 RAO (Verschwiegenheit), DSGVO/DSG. In Arbeits- und Sozialrechtssachen erster Instanz besteht **keine** absolute Anwaltspflicht (qualifizierte Vertretung, z. B. durch AK/Gewerkschaft, möglich). Output ist anwaltliche Vorbereitung, nie Entscheidung.
