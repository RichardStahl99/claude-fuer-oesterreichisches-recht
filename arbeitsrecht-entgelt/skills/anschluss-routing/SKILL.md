---
name: anschluss-routing
description: "Abschluss-Router der Entgelt-Vertikale: verweist je nach Fall auf die Vertragsänderungs-Vertikale (Erhöhung war/ist gewollt), die Beendigungs-Vertikale (Eskalation Richtung Kündigung/Entlassung/Austritt), die Zivilprozess-/Exekutions-Vertikale (Klage/Exekution), AK/Arbeitsrechtsanwalt und den Steuerberater (Aufrollung, Werbungskosten, Arbeitnehmerveranlagung, Erlass-Besteuerung). Kein deutsches Recht."
---

# Anschluss-Routing — Arbeitsrecht (Entgelt)

## Fachlicher Anker

- **Normen (über RIS auflösen, `tools/ris_client.py`):** § 16 Abs 2 EStG 1988 (Rückzahlung von Arbeitslohn als Werbungskosten — Anschlussfrage für den Steuerberater; in der Vertikale bereits in `brutto-netto-steuer-sv` vertieft) — GNR 10004570.
- **Quellenhygiene:** `references/quellenhygiene.md`, `references/zitierweise.md`, `references/ris-quellen.md`. Keine GZ aus Modellwissen — dieser Skill benötigt keine eigene.

## Einsatzlage

Dieser Skill schließt die Entgelt-Vertikale ab. Er wird aktiv, wenn

- der ursprüngliche Übergenuss-/Rückforderungsfall (Gate, Steuer-/SV-Bemessung, Modalitäten) abschließend bewertet wurde und
- ein Restrisiko oder Anschlussbedarf außerhalb des Plugins liegt.

Dieser Skill **entscheidet nicht** — er benennt den nächsten Schritt außerhalb des Plugins und begründet die Weiterleitung.

## Sofort-Triage

Fünf Fragen bestimmen, wohin weitergeleitet wird:

| Frage | Indikator | Ziel |
|---|---|---|
| **Könnte die Erhöhung tatsächlich gewollt (gewesen) sein, oder steht eine prospektive Vertragsänderung im Raum?** | Kein einmaliger Irrtum, sondern mehrfache/dauerhafte Erhöhung ohne Vorbehalt, oder der Dienstgeber will das Entgelt künftig ändern | Plugin `arbeitsrecht-vertragsaenderung` (`aenderungsregime`) |
| **Eskaliert der Konflikt um die Rückforderung Richtung Kündigung, Entlassung oder Austritt?** | Dienstgeber droht mit oder spricht Kündigung/Entlassung aus; Dienstnehmer erwägt (berechtigten) vorzeitigen Austritt wegen der Rückforderung | Plugin `arbeitsrecht-beendigung` (`einstieg-arbeitsrecht`) |
| **Klagt der Dienstgeber die Rückforderung bereits ein, wehrt der Dienstnehmer eine solche Klage ab, oder droht Exekution?** | Klage beim ASG bereits eingebracht bzw. angedroht; Dienstgeber will gegen laufendes Entgelt aufrechnen oder exekutiv vorgehen | Plugin `zivilprozess-exekution` (`einstieg-zivilverfahren`) |
| **Braucht der Mandant eine verbindliche anwaltliche Beurteilung oder Vertretung?** | Rechtslage im Einzelfall unklar, Verhandlung mit dem Dienstgeber, RIS-Ergebnis allein nicht ausreichend | AK Wien / Arbeitsrechtsanwalt |
| **Bleiben Aufrollung, Werbungskosten, Arbeitnehmerveranlagung oder die Erlass-Besteuerung offen?** | Steuerliche Umsetzung der Rückzahlung (§ 16 Abs 2 EStG, § 77 Abs 3 EStG-Aufrollung, Veranlagungsweg) oder die Erlass-Falle (§ 25 EStG, vollständig offen) noch nicht mit fachkundiger Stelle geklärt | Steuerberater |

## Risiko-Ampel

- 🔴 **Rückforderungsklage bereits beim ASG anhängig oder unmittelbar bevorstehend** — Weiterleitung zu `zivilprozess-exekution` ist vorrangig; Fristen (Klagebeantwortung, Aufrechnung gegen Existenzminimum) sofort markieren.
- 🔴 **Kündigung/Entlassung im Zusammenhang mit der Rückforderung bereits ausgesprochen oder angedroht** — Weiterleitung zu `arbeitsrecht-beendigung` ist vorrangig; die dort geltende Anfechtungsfrist sofort prüfen lassen (Details/Norm: `einstieg-arbeitsrecht`).
- 🔴 **Verbindliche Rechtsfrage ohne gesichertes RIS-Ergebnis** — kein Ergebnis aus diesem Plugin ausgeben; unmittelbar zu AK Wien / Arbeitsrechtsanwalt verweisen.
- 🟠 **Erlass-Angebot des Dienstgebers noch nicht steuerlich geprüft** — vor jeder Unterschrift (Anerkenntnis/Vergleich) den Steuerberater einbeziehen (§ 25 EStG, Erlass-Falle vollständig offen); keine steuerrechtliche Subsumtion ohne Fachmandat.
- 🟢 **Fall vollständig abgeschlossen, kein Anschlussbedarf** — Dokumentation abschließen; Mandant über laufende Fristen aus vorherigen Skills informieren (Verjährung, Aufrollungsfrist).

## Anschluss-Skill-Router

| Wenn der Fall trägt … | dann Stelle / Plugin | Erwartung |
|---|---|---|
| Erhöhung könnte vom Dienstgeber tatsächlich gewollt (gewesen) sein, oder eine künftige Vertragsänderung des Entgelts steht im Raum | Plugin **`arbeitsrecht-vertragsaenderung`** (`aenderungsregime`) | Gate-Trennung einvernehmliche Änderung / Änderungskündigung / konkludente Änderung |
| Echte Kündigung, Entlassung oder (berechtigter) Austritt im Zusammenhang mit der Rückforderung im Raum | Plugin **`arbeitsrecht-beendigung`** (`einstieg-arbeitsrecht`) | Beendigungsart, Fristen, Anfechtung, Beendigungsansprüche |
| Dienstgeber klagt die Rückforderung ein, Dienstnehmer wehrt eine Klage ab, oder Exekution/Aufrechnung droht | Plugin **`zivilprozess-exekution`** (`einstieg-zivilverfahren`) | Titelvorhandensein, Verfahrensweg (Mahnverfahren/Klage), Exekution/Existenzminimum |
| Verbindliche rechtliche Beurteilung, Verhandlungsstrategie oder Klagseinbringung | **AK Wien** (Arbeiterkammer Wien, arbeitsrechtsberatung@akwien.at) / **Arbeitsrechtsanwalt** | Anwaltliches Mandat; Klagseinbringung/-abwehr beim ASG |
| Aufrollung, Werbungskosten (§ 16 Abs 2 EStG), Arbeitnehmerveranlagung oder Erlass-Besteuerung (§ 25 EStG) noch offen | **Steuerberater** | Steuerliche Umsetzung der Rückzahlung; Erlass-Besteuerung bleibt ein offener Prüfpunkt ohne belastbare AT-Quelle — keine §-Zitation ohne verifizierten RIS-Permalink |

## Hinweis

Dieser Skill ist Abschlussweiche, nicht Entscheidungsinstanz. Der Anwalt entscheidet; der Skill liefert die Karte. Quellenhygiene nach `references/quellenhygiene.md`, Zitierform nach `references/zitierweise.md`.
