# arbeitsrecht-entgelt — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the 6th legal vertical — `arbeitsrecht-entgelt` (irrtümliche Entgelt-Überzahlung und ihre Rückabwicklung) — as a plugin with 6 RIS-grounded skills, a **local, never-committed** real-case analysis (`testakten/lohnzahlung/analyse.md`), and an anonymized test-akte.

**Architecture:** New plugin dir mirroring the existing five verticals (`plugin.json` + schnellstart + werkstatt + README + `skills/<n>/SKILL.md`). Shared-foundation changes limited to registering `ESTG`/`ASVG` in `tools/ris_client.py` (the designated extension point). A RIS research memo (local, gitignored) feeds both the skills and the private case analysis. Spec: `docs/superpowers/specs/2026-07-08-arbeitsrecht-entgelt-design.md`.

**Tech Stack:** Markdown skills; Python 3 harness (`tools/ris_client.py`, `tools/verify.py`); RIS OGD API; JSON manifests; Perplexity/WebSearch only for marked secondary sources (AK/WKO/BMF/ÖGK).

> **Domain note on "tests":** no unit tests for prose. Per-task cycle: (1) `python3 tools/ris_client.py norm <gesetz> <§>` prints a permalink with **HTTP 200** for every cited norm; (2) `python3 tools/verify.py` reports **0 failures**. The "failing test" is running these before the content/registration exists; the "passing test" is the green run after.

## Global Constraints

- **Foundations frozen:** `references/zitierweise.md` + `references/methodik-buergerliches-recht.md` MUST NOT change (sha256-pinned in `verify.py`).
- **No invented identifiers:** no `Gesetzesnummer`, `§`-attribution, `RS`-Nummer or `Geschäftszahl` from model memory — everything verified live via `ris_client.py` before it lands in a file. Where this plan names a § (e.g. „§ 16 Abs 2 EStG“) it is a **hypothesis to verify**, not a fact.
- **German law only as marked contrast:** `(DE)` inline so `verify.py` skips it.
- **Austrian Rechtsdeutsch**, all content de-AT. Every SKILL.md description ends with `Kein deutsches Recht.`
- **Verwaltungspraxis ist kein Gesetz:** BMF/LStR- und ÖGK-Aussagen nur als gekennzeichnete **externe Autorität** mit URL — nie als §-Zitat, damit `verify.py` sie nicht prüft und niemand sie für Primärrecht hält.
- **Privacy hard gate:** `testakten/lohnzahlung/` is gitignored and must NEVER be staged. Before every commit: `git status --short` shows no `testakten/lohnzahlung` path. The anonymization grep gate (Task 12) runs before the testakte commit.
- **Commits:** append the standard trailers (`Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>` + `Claude-Session: …`) to every commit message.
- **Subagent policy (credits):** research/draft tasks run on **Sonnet** subagents; final editing, legal synthesis and reviews stay with the main model.
- **`python3 tools/verify.py` green** at the end of every task that adds citations.

---

## File Structure

**Created (committed):**
- `arbeitsrecht-entgelt/.claude-plugin/plugin.json`
- `arbeitsrecht-entgelt/README.md`
- `arbeitsrecht-entgelt/arbeitsrecht-entgelt-schnellstart.md`
- `arbeitsrecht-entgelt/arbeitsrecht-entgelt-werkstatt.md`
- `arbeitsrecht-entgelt/skills/einstieg-entgelt/SKILL.md`
- `arbeitsrecht-entgelt/skills/rueckforderung-gate/SKILL.md`
- `arbeitsrecht-entgelt/skills/konkludente-erhoehung/SKILL.md`
- `arbeitsrecht-entgelt/skills/brutto-netto-steuer-sv/SKILL.md`
- `arbeitsrecht-entgelt/skills/rueckzahlung-modalitaeten/SKILL.md`
- `arbeitsrecht-entgelt/skills/anschluss-routing/SKILL.md`
- `testakten/entgelt-ueberzahlung/sachverhalt.md`
- `testakten/entgelt-ueberzahlung/loesung.md`

**Created (local only, gitignored — never staged):**
- `testakten/lohnzahlung/ris-recherche.md` (research memo)
- `testakten/lohnzahlung/analyse.md` (private case analysis, real figures)

**Modified:**
- `tools/ris_client.py` — `GESETZESNUMMER` dict (`tools/ris_client.py:49-67`); `LAW_ARTIKEL` (`tools/ris_client.py:72-76`) only if a new law 404s without Artikel.
- `.claude-plugin/marketplace.json` — append 6th plugin entry.
- `arbeitsrecht-vertragsaenderung/skills/anschluss-routing/SKILL.md` — back-pointer row.
- `arbeitsrecht-beendigung/skills/anschluss-routing/SKILL.md` — back-pointer row.
- `README.md` — roadmap (add missing Phase-6 line + new Phase-7 line), plugin table, counts.

**Frozen:** `references/zitierweise.md`, `references/methodik-buergerliches-recht.md`.

---

## Shared skill template

Identical to the house pattern (copied from `docs/superpowers/plans/2026-06-29-arbeitsrecht-vertragsaenderung.md`). Every SKILL.md fills exactly:

```markdown
---
name: <skill-name>
description: "<one sentence: what this skill does, key norms in (§ … Gesetz) form>. Kein deutsches Recht."
---

# <Title>

## Fachlicher Anker

- **Normen (über RIS auflösen, `tools/ris_client.py`):** <§ + Gesetz + GNR each, semicolon-separated>.
- **Quellenhygiene:** `references/quellenhygiene.md`, `references/zitierweise.md`, `references/ris-quellen.md`. Keine Geschäftszahl aus Modellwissen.
- **Laufzeit-Grounding (Pflicht):** vor Aussagen zur Linie `python3 tools/ris_client.py linie "<suchworte>" --gesetz <G> --paragraf <§>`; Leitentscheidung mit `leit <GZ>`; Fassungsstand mit `aktualitaet <G> <§> --seit <datum>`.
- **Konvention:** Aufbau nach `references/anwalts-dashboard-konvention.md`.

## Einsatzlage

<when to use; explicit "Nicht für …" exclusions routing elsewhere>

## Sofort-Triage (Tabelle, vor jeder Rückfrage)

| Punkt | Schnellprüfung | Standardquelle / Hilfsweg |
|---|---|---|
| … | … | … → Skill `<next>` |

## Risiko-Ampel

- 🔴/🟠/🟢 **Frist** — …
- 🔴/🟠/🟢 **Beweis** — …
- 🔴/🟠/🟢 **Wirtschaftlich** — …

## Anschluss-Skill-Router

| Wenn der Fall trägt … | dann Skill | Erwartung |
|---|---|---|
| … | `<skill>` | … |
```

---

## Task 1: Register & verify new Gesetzesnummern (EStG, ASVG)

**Files:**
- Modify: `tools/ris_client.py` — `GESETZESNUMMER` (lines 49-67); `LAW_ARTIKEL` (lines 72-76) only if needed.

**Interfaces:**
- Produces: registry keys `ESTG`, `ASVG` usable as `ris_client.py norm <KEY> <§>` and resolvable by `verify.py`.

- [ ] **Step 1: Establish the failing baseline.**

```bash
python3 tools/ris_client.py norm ESTG 16
python3 tools/ris_client.py norm ASVG 45
```
Expected: fails/empty — neither key is in `GESETZESNUMMER` yet.

- [ ] **Step 2: Look up each Gesetzesnummer on RIS (never guess).** On `https://www.ris.bka.gv.at/` → Bundesrecht konsolidiert, read the `Gesetzesnummer` from document metadata:
  - EStG 1988 — Einkommensteuergesetz 1988 (BGBl 400/1988)
  - ASVG — Allgemeines Sozialversicherungsgesetz (BGBl 189/1955)

- [ ] **Step 3: Verify each candidate number resolves to HTTP 200** with the §§ this vertical will cite:

```bash
python3 tools/ris_client.py norm <CANDIDATE_GNR_ESTG> 16   # Werbungskosten (Abs 2: Rückzahlung)
python3 tools/ris_client.py norm <CANDIDATE_GNR_ESTG> 25   # Einkünfte nichtselbständige Arbeit
python3 tools/ris_client.py norm <CANDIDATE_GNR_ESTG> 67   # sonstige Bezüge / Jahressechstel
python3 tools/ris_client.py norm <CANDIDATE_GNR_ESTG> 77   # Lohnzahlungszeitraum/Aufrollung (steht so auf echten Abrechnungen: "LSt. § 77 Abs. 3")
python3 tools/ris_client.py norm <CANDIDATE_GNR_ASVG> 44   # allgemeine Beitragsgrundlage
python3 tools/ris_client.py norm <CANDIDATE_GNR_ASVG> 45   # Höchstbeitragsgrundlage
python3 tools/ris_client.py norm <CANDIDATE_GNR_ASVG> 69   # Rückforderung ungebührlich entrichteter Beiträge
```
Expected: each prints a `ris.bka.gv.at` NormDokument permalink and **HTTP 200**. If a law 404s despite a correct number, it is Artikel-addressed (like AngG/DHG/EFZG) — add to `LAW_ARTIKEL` and re-run. If a specific § does not exist / says something else than hypothesized, note it — the affected skill task must then cite the correct § found via RIS full text, or drop the cite.

- [ ] **Step 4: Add the verified entries** to `GESETZESNUMMER`, matching comment style:

```python
    "EFZG": "10008308",   # (existing last line stays)
    "ESTG": "<verified>",   # Einkommensteuergesetz 1988 (BGBl 400/1988) — verifiziert (§16/§25/§67/§77 HTTP 200)
    "ASVG": "<verified>",   # Allgemeines Sozialversicherungsgesetz (BGBl 189/1955) — verifiziert (§44/§45/§69 HTTP 200)
```

- [ ] **Step 5: Re-verify by short name + smoke.**

```bash
python3 tools/ris_client.py norm ESTG 16 && python3 tools/ris_client.py norm ESTG 25 && python3 tools/ris_client.py norm ESTG 67 && python3 tools/ris_client.py norm ESTG 77
python3 tools/ris_client.py norm ASVG 44 && python3 tools/ris_client.py norm ASVG 45 && python3 tools/ris_client.py norm ASVG 69
python3 tools/ris_client.py smoke
```
Expected: all permalinks HTTP 200; smoke `ALLE CHECKS BESTANDEN ✓`.

- [ ] **Step 6: Commit.**

```bash
git add tools/ris_client.py
git commit -m "feat(ris): register EStG/ASVG Gesetzesnummern (verifiziert)"
```

---

## Task 2: RIS-Doktrin-Recherche → lokales Memo (Sonnet-Subagenten, parallel)

**Files:**
- Create: `testakten/lohnzahlung/ris-recherche.md` (**gitignored — never staged**)

**Interfaces:**
- Consumes: registry keys from Task 1.
- Produces: memo sections `## Gutgläubiger Verbrauch`, `## Brutto oder Netto`, `## Verjährung & Verfall`, `## Konkludente Erhöhung (Anker aus Phase 6)`, `## Aufrechnung & Existenzminimum`, `## Steuer/SV (externe Autoritäten)` — each with **live-verified** RS-Nummern/GZ + permalink + one-line Leitsatz + Senat + `aktualitaet` result. Tasks 4-9 and 11 cite ONLY what stands in this memo (or re-verify live).

- [ ] **Step 1: Run the RIS sweeps** (Suchworte sind UND-verknüpft, max. 2 Wörter praktikabel):

```bash
python3 tools/ris_client.py linie "gutgläubiger Verbrauch" --gesetz ABGB --paragraf 1431
python3 tools/ris_client.py judikatur "Übergenuss Rückforderung" --gericht OGH
python3 tools/ris_client.py judikatur "Überzahlung gutgläubig" --gericht OGH
python3 tools/ris_client.py judikatur "Rückforderung brutto" --gericht OGH
python3 tools/ris_client.py judikatur "Verjährung Übergenuss" --gericht OGH
python3 tools/ris_client.py judikatur "Aufrechnung Existenzminimum" --gericht OGH
python3 tools/ris_client.py linie "konkludente Erhöhung" --gesetz ABGB --paragraf 863
python3 tools/ris_client.py norm ABGB 1431 && python3 tools/ris_client.py norm ABGB 1437 && python3 tools/ris_client.py norm EO 293
```
Expected: real RS-Nummern/GZ with permalinks. For each candidate Leitentscheidung run `leit "<GZ>"` (Stamm? Linientiefe?) and `aktualitaet <Gesetz> <§> --seit <Entscheidungsdatum>`; for the 2-3 tragende Entscheidungen read `volltext "<GZ>"` (mindestens die Begründung zum Prüfungsmaßstab „erkennen musste“ und zur Beweislast).

- [ ] **Step 2: Secondary-source sweep (Perplexity/WebSearch; als externe Autorität kennzeichnen, URL Pflicht):** AK/WKO/BMF/ÖGK zu: Rückzahlung von Arbeitslohn (§ 16 Abs 2 EStG — Werbungskosten im Jahr der Rückzahlung; Aufrollung durch DG), Nachsicht/Erlass einer Rückforderung als Vorteil aus dem Dienstverhältnis, SV-Beitragsgrundlagen-Berichtigung und Höchstbeitragsgrundlage. **Keine Aussage ohne URL; nichts davon als §-Zitat formatieren.**

- [ ] **Step 3: Write the memo** `testakten/lohnzahlung/ris-recherche.md` with the six sections above. Every judicial claim carries: RS-Nummer oder GZ + Permalink + Senat + Datum + `aktualitaet`-Befund. Every secondary claim carries: Quelle + URL + Abrufdatum. Unresolved questions land in a final section `## Offen / nicht belegbar` (diese dürfen NICHT als Fakten in Skills).

- [ ] **Step 4: Verify the memo stays local.**

```bash
git status --short | grep lohnzahlung
```
Expected: **no output** (directory is gitignored).

*(No commit — local file.)*

---

## Task 3: Plugin scaffold + marketplace registration

**Files:**
- Create: `arbeitsrecht-entgelt/.claude-plugin/plugin.json`
- Modify: `.claude-plugin/marketplace.json` (append 6th entry)

**Interfaces:**
- Produces: plugin `name: "arbeitsrecht-entgelt"`, `source: "./arbeitsrecht-entgelt"`.

- [ ] **Step 1: Write `plugin.json`:**

```json
{
  "name": "arbeitsrecht-entgelt",
  "version": "0.1.0",
  "description": "Entgelt-Überzahlung und Rückabwicklung im aufrechten Dienstverhältnis nach österreichischem Recht: Rückforderbarkeits-Gate (condictio indebiti § 1431 ABGB vs. gutgläubiger Verbrauch, OGH-Linie), Abgrenzung konkludente Gehaltserhöhung (§ 863 ABGB), Brutto/Netto-Rückabwicklung mit Lohnsteuer- und SV-Schicht (EStG/ASVG, Höchstbeitragsgrundlage, Erlass-Falle) und Rückzahlungsmodalitäten (Aufrechnung § 293 EO, Existenzminimum, Verjährung/Verfall, Anerkenntnis-Falle). Sechste Vertikale; Grundlagen unverändert.",
  "license": "Apache-2.0 OR MIT",
  "author": {
    "name": "RichardStahl99",
    "email": "RichardStahl99@users.noreply.github.com"
  },
  "homepage": "https://github.com/RichardStahl99/claude-fuer-oesterreichisches-recht",
  "keywords": [
    "arbeitsrecht", "entgelt", "lohnzahlung", "ueberzahlung", "rueckforderung",
    "condictio-indebiti", "gutglaeubiger-verbrauch", "estg", "asvg",
    "existenzminimum", "oesterreich"
  ]
}
```

- [ ] **Step 2: Append the marketplace entry** to `plugins` in `.claude-plugin/marketplace.json` (after `arbeitsrecht-vertragsaenderung`):

```json
    {
      "name": "arbeitsrecht-entgelt",
      "source": "./arbeitsrecht-entgelt",
      "description": "Entgelt-Überzahlung & Rückabwicklung: Rückforderbarkeits-Gate (§ 1431 ABGB vs. gutgläubiger Verbrauch), konkludente Erhöhung (§ 863 ABGB), Brutto/Netto + Lohnsteuer/SV (EStG/ASVG), Aufrechnung/Existenzminimum (§ 293 EO). Sechste Vertikale.",
      "version": "0.1.0",
      "author": "RichardStahl99"
    }
```

- [ ] **Step 3: Validate JSON.**

```bash
python3 -m json.tool arbeitsrecht-entgelt/.claude-plugin/plugin.json >/dev/null && echo OK
python3 -m json.tool .claude-plugin/marketplace.json >/dev/null && echo OK
```
Expected: `OK` twice.

- [ ] **Step 4: Commit.**

```bash
git add arbeitsrecht-entgelt/.claude-plugin/plugin.json .claude-plugin/marketplace.json
git commit -m "feat(plugin): scaffold arbeitsrecht-entgelt + marketplace entry"
```

---

## Task 4: Skill `einstieg-entgelt`

**Files:**
- Create: `arbeitsrecht-entgelt/skills/einstieg-entgelt/SKILL.md`

**Interfaces:**
- Consumes: registry keys (Task 1), memo anchors (Task 2).
- Produces: router targets `rueckforderung-gate`, `konkludente-erhoehung`, `brutto-netto-steuer-sv`, `rueckzahlung-modalitaeten`, `anschluss-routing` (exact dir names used by Tasks 5-9).

- [ ] **Step 1: Write the SKILL.md** using the *Shared skill template*:
  - **description:** Einstiegs-Triage bei Entgelt-Überzahlung/Rückforderung (Anwalts-Dashboard): erfasst Rolle, Verfahrensstand, Fristen, Rückforderbarkeit und Steuer-/SV-Folgen in einer scanbaren Tabelle und leitet weiter. + `Kein deutsches Recht.`
  - **Normen anchor:** § 1431 ABGB (GNR 10001622); § 863 ABGB (10001622); § 293 EO (10001700); § 16/§ 25 EStG (GNR aus Task 1); § 45 ASVG (Task 1); ASGG (10000813).
  - **Visueller Anker (ASCII-Routenkarte, ≤ 10 Zeilen):** `Überzahlung entdeckt → Rückforderungsverlangen DG → [Gate: gutgläubiger Verbrauch?] → verhandeln (Erlass/Raten/Steuerfolgen) → ASG-Klage/Aufrechnung → Exekution`, mit Norm-Zeile darunter.
  - **Sofort-Triage rows:** Rolle (DN verteidigt / DG fordert?); Verfahrensstand (innerbetrieblich / außergerichtlich / ASG); Eilfrist (Antwortfrist? droht einseitiger Lohnabzug? → `rueckzahlung-modalitaeten`); **Rückforderbarkeit** (Sprung erkennbar? verbraucht? → `rueckforderung-gate`); Vertragslage (Erhöhung gewollt? → `konkludente-erhoehung`); Steuer/SV (brutto/netto? Erlass? → `brutto-netto-steuer-sv`).
  - **Risiko-Ampel:** Frist (droht Abzug vom nächsten Gehalt); Beweis (Abrechnungen vollständig? DG-Aufstellung nachvollziehbar?); Wirtschaftlich (Rückforderungshöhe vs. Monatsnetto).
  - **Genau eine Rückfrage:** „Liegt das Rückzahlungsverlangen schriftlich vor — mit Zeitraum, Gesamtbetrag und Brutto/Netto-Angabe?“
  - **Judikatur-Anker (Block 6):** 3-4 Themenzeilen aus dem Memo (Task 2), Format *Thema — RS/GZ (live) — Senat — Aktualität*; keine GZ aus Modellwissen.
  - **Router:** all five downstream skills.
  - **Driver-Seat-Hinweis** am Ende (Konvention).

- [ ] **Step 2: Verify every cited norm resolves.**

```bash
for s in "ABGB 1431" "ABGB 863" "EO 293" "ESTG 16" "ESTG 25" "ASVG 45"; do python3 tools/ris_client.py norm $s; done
```
Expected: each HTTP 200.

- [ ] **Step 3: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 4: Commit.**

```bash
git add arbeitsrecht-entgelt/skills/einstieg-entgelt/SKILL.md
git commit -m "feat(skill): einstieg-entgelt (Anwalts-Dashboard)"
```

---

## Task 5: Skill `rueckforderung-gate` (Headline-Gate)

**Files:**
- Create: `arbeitsrecht-entgelt/skills/rueckforderung-gate/SKILL.md`

**Interfaces:**
- Consumes: memo section `## Gutgläubiger Verbrauch` (Task 2); router names (Task 4).

- [ ] **Step 1: Write the SKILL.md**:
  - **description:** Gate-Skill: Ist die irrtümliche Entgeltzahlung rückforderbar? Condictio indebiti (§ 1431 ABGB) vs. gutgläubiger Verbrauch (OGH-Linie, objektiver Maßstab); Beweislast; Teilbarkeit nach Zeitraum/Position. + `Kein deutsches Recht.`
  - **Normen anchor:** § 1431, § 1437 ABGB (GNR 10001622).
  - **Doctrine to encode (nur aus dem Memo / live re-verified):**
    - Anspruchsgrundlage condictio indebiti; Verhältnis zu § 1437 (Redlichkeit des Empfängers);
    - gutgläubiger Verbrauch schließt Rückforderung aus — **objektiver Maßstab**: Gutgläubigkeit entfällt, wenn der Empfänger die Überzahlung bei objektiver Beurteilung **erkennen musste** (Kriterien als Prüf-Tabelle: Höhe/Auffälligkeit des Sprungs, Abrechnungsbild inkl. Nachzahlungszeilen, Plausibilität aus Vertragslage — z. B. fällt eine Erhöhung in den Monat einer vertraglich fälligen variablen Auszahlung? —, Position/Einblick des DN, Hinweise des DG);
    - **Verbrauch** als eigene Voraussetzung (laufende Lebensführung vs. noch vorhandene Bereicherung) — wie die Linie ihn vermutet/verteilt, exakt aus dem Memo übernehmen;
    - **Beweislast** so formulieren, wie die Linie sie trägt (Memo!), nicht aus Modellwissen;
    - **Teilbarkeit:** Gate pro Zeitraum/Position (auffällige Nachzahlungszeile vs. unauffällige laufende Erhöhung) getrennt beantworten.
  - **Sofort-Triage:** Sprung in % und € / Monat sichtbar? · Nachzahlungszeile auf der Abrechnung? · plausibler Anlass (variable Auszahlung, KV-Erhöhung, Beförderung)? · Hinweis/Vorbehalt des DG? · Bereicherung noch vorhanden?
  - **Zwei Ausgänge (explizit):** A) gutgläubig verbraucht → Rückforderung scheitert; jedes Angebot des DG ist Verhandlungsmasse → `anschluss-routing`; B) rückforderbar (ganz/teilweise) → Höhe & Modalitäten → `brutto-netto-steuer-sv`, `rueckzahlung-modalitaeten`.
  - **Router:** → `konkludente-erhoehung` (wenn Erhöhung gewollt gewesen sein könnte), `brutto-netto-steuer-sv`, `rueckzahlung-modalitaeten`, `anschluss-routing`.

- [ ] **Step 2: Verify norms + live anchors.**

```bash
python3 tools/ris_client.py norm ABGB 1431 && python3 tools/ris_client.py norm ABGB 1437
python3 tools/ris_client.py linie "gutgläubiger Verbrauch" --gesetz ABGB --paragraf 1431
```
Expected: HTTP 200; `linie` returns the anchors already captured in the memo (use exactly those RS/GZ).

- [ ] **Step 3: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 4: Commit.**

```bash
git add arbeitsrecht-entgelt/skills/rueckforderung-gate/SKILL.md
git commit -m "feat(skill): rueckforderung-gate — § 1431 ABGB vs. gutgläubiger Verbrauch (Headline-Gate)"
```

---

## Task 6: Skill `konkludente-erhoehung`

**Files:**
- Create: `arbeitsrecht-entgelt/skills/konkludente-erhoehung/SKILL.md`

**Interfaces:**
- Consumes: memo section `## Konkludente Erhöhung`; existing grounded anchors in `arbeitsrecht-vertragsaenderung/skills/aenderungsregime/SKILL.md` (open it, reuse its verified RS/GZ — do not invent new ones).

- [ ] **Step 1: Write the SKILL.md**:
  - **description:** Abgrenzung irrtümliche Überzahlung ≠ schlüssige Gehaltserhöhung (§ 863 ABGB): Erklärungswert wiederholter Zahlung, Schriftformklausel und ihr konkludentes Abgehen; leitet für das volle Änderungsregime auf die Schwester-Vertikale weiter. + `Kein deutsches Recht.`
  - **Normen anchor:** § 863, § 914, § 915 ABGB (GNR 10001622).
  - **Doctrine to encode:** bloße (auch wiederholte) Zahlung ohne erkennbaren Erklärungswert bindet nicht — der Empfängerhorizont entscheidet (Anker aus Phase 6: vorbehaltlose wiederholte Erhöhung / Empfängerhorizont — GZ/RS aus `aenderungsregime` übernehmen und mit `leit` re-verifizieren); Unterschied Wissenserklärung/Versehen vs. Willenserklärung; **Schriftformklausel** im DV: Wirkung + konkludentes Abgehen (hohe Hürde); Konsequenz wenn KEINE Änderung: DG darf pro futuro auf das Vertragsgehalt zurückgehen, Rückforderung für die Vergangenheit läuft über das Gate; Konsequenz wenn Änderung: kein Rückforderungsanspruch, einseitige Absenkung wäre ihrerseits Vertragsänderung → Schwester-Vertikale.
  - **Sofort-Triage:** Anlass der Zahlung erkennbar? · Vorbehalt/Widmung? · Schriftformklausel im DV? · Dauer/Regelmäßigkeit? · Erklärungen des DG im Umfeld (Mail, Gespräch)?
  - **Router:** → `arbeitsrecht-vertragsaenderung` Skill `aenderungsregime` (volles Änderungsregime), `rueckforderung-gate` (wenn keine Änderung), `anschluss-routing`.

- [ ] **Step 2: Verify norms + reuse-check.**

```bash
for s in "ABGB 863" "ABGB 914" "ABGB 915"; do python3 tools/ris_client.py norm $s; done
grep -o "RS[0-9]*\|[0-9] Ob[A]* [0-9/]*[a-z]" arbeitsrecht-vertragsaenderung/skills/aenderungsregime/SKILL.md | sort -u
```
Expected: norms HTTP 200; the grep lists the phase-6 anchors — only these (re-verified via `leit`) may appear here.

- [ ] **Step 3: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 4: Commit.**

```bash
git add arbeitsrecht-entgelt/skills/konkludente-erhoehung/SKILL.md
git commit -m "feat(skill): konkludente-erhoehung — Überzahlung vs. § 863 ABGB"
```

---

## Task 7: Skill `brutto-netto-steuer-sv`

**Files:**
- Create: `arbeitsrecht-entgelt/skills/brutto-netto-steuer-sv/SKILL.md`

**Interfaces:**
- Consumes: memo sections `## Brutto oder Netto` + `## Steuer/SV (externe Autoritäten)`; registry keys `ESTG`, `ASVG` (Task 1).

- [ ] **Step 1: Write the SKILL.md**:
  - **description:** Rückabwicklungsschicht: Was ist zurückzuzahlen (brutto/netto, OGH-Linie), Lohnsteuer-Rückabwicklung (§ 16 Abs 2 EStG, Aufrollung), SV-Korrektur (ASVG, Höchstbeitragsgrundlage) und die Erlass-Falle (Nachsicht als Vorteil aus dem Dienstverhältnis). + `Kein deutsches Recht.`
  - **Normen anchor:** § 16 Abs 2, § 25, § 67, § 77 EStG (GNR aus Task 1 — nur die in Task 1 tatsächlich verifizierten §§); § 44, § 45, § 69 ASVG (Task 1); § 1431 ABGB (10001622).
  - **Doctrine/mechanics to encode:**
    - **Brutto oder netto:** die OGH-Linie exakt aus dem Memo; wer holt LSt/SV vom Fiskus/Träger zurück;
    - **LSt:** Rückzahlung von Arbeitslohn = Werbungskosten im Jahr der Rückzahlung (§ 16 Abs 2 EStG — verifizierter Wortlaut); Aufrollung durch den DG bei Rückzahlung im selben Kalenderjahr (§ 77 — verifizieren); Progressions-/Timing-Effekt (überzahlt zum Grenzsteuersatz von damals, Entlastung erst im Rückzahlungsjahr);
    - **Jahressechstel-Nebenwirkung** (§ 67 EStG): überhöhte laufende Bezüge haben das Sechstel aufgebläht — Rückabwicklung kann Sonderzahlungs-Besteuerung nachträglich verschieben (als Prüfpunkt, nicht als Rechenregel);
    - **SV:** Beitragsgrundlagen-Korrektur (§ 44 ASVG); **Höchstbeitragsgrundlagen-Effekt** (§ 45): lag das Entgelt schon ohne Überzahlung über der HBGl, fiel auf den Überzahlungsteil keine SV an → SV-seitig nichts rückabzuwickeln, „Brutto“-Forderung entsprechend korrigieren; sonst § 69 ASVG-Weg (Fristen aus dem verifizierten Wortlaut);
    - **Erlass-Falle:** Nachsicht eines Teils der Rückforderung kann **Vorteil aus dem Dienstverhältnis** (§ 25 EStG) sein → LSt/SV auf den erlassenen Teil; Quelle: BMF/LStR nur als **externe Autorität mit URL** (Global Constraint), formuliert als Prüfpunkt für den Steuerberater;
    - **Ausgabeform (Kern des Skills):** Rechentabelle `Position → brutto → LSt-Effekt → SV-Effekt → netto wirksam` + Textbaustein „Verhandlungsziel: Rückzahlung netto-für-netto bzw. DG übernimmt Aufrollung“.
  - **Sofort-Triage:** Rückzahlung im selben Kalenderjahr möglich (Aufrollung)? · Überzahlung über/unter HBGl? · Erlass Teil des Deals? · Sonderzahlungen betroffen? · Steuerberater eingebunden?
  - **Router:** → `rueckzahlung-modalitaeten`, `anschluss-routing` (Steuerberater-Zeile prominent).

- [ ] **Step 2: Verify norms.**

```bash
for s in "ESTG 16" "ESTG 25" "ESTG 67" "ESTG 77" "ASVG 44" "ASVG 45" "ASVG 69" "ABGB 1431"; do python3 tools/ris_client.py norm $s; done
python3 tools/ris_client.py aktualitaet ESTG 16 --seit 2020-01-01
```
Expected: all HTTP 200; `aktualitaet` prints Fassungsstand.

- [ ] **Step 3: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 4: Commit.**

```bash
git add arbeitsrecht-entgelt/skills/brutto-netto-steuer-sv/SKILL.md
git commit -m "feat(skill): brutto-netto-steuer-sv — Rückabwicklung, HBGl-Effekt, Erlass-Falle"
```

---

## Task 8: Skill `rueckzahlung-modalitaeten`

**Files:**
- Create: `arbeitsrecht-entgelt/skills/rueckzahlung-modalitaeten/SKILL.md`

**Interfaces:**
- Consumes: memo sections `## Aufrechnung & Existenzminimum` + `## Verjährung & Verfall`.

- [ ] **Step 1: Write the SKILL.md**:
  - **description:** Modalitäten der Rückzahlung: Aufrechnung gegen laufendes Entgelt nur bis zum Existenzminimum (§ 293 EO), Ratenvereinbarung, Anerkenntnis-Falle, Verjährung/Verfall. + `Kein deutsches Recht.`
  - **Normen anchor:** § 293 EO (GNR 10001700; falls die Linie § 290a/§ 291a EO als Basis der unpfändbaren Beträge trägt, genau die im Memo verifizierten §§ zitieren); § 1431, § 1438 ABGB (10001622).
  - **Doctrine/mechanics to encode:**
    - **Aufrechnung** des DG gegen laufendes Entgelt: nur bis zur Grenze des Existenzminimums (Pfändungsschutz analog Lohnexekution — genaue Normkette aus dem Memo); einseitiger voller Abzug ist der klassische Fehler des DG;
    - **Ratenvereinbarung:** Laufzeit, Fälligkeit, Endfälligkeitsklausel, Widerrufs-/Vorbehaltsklauseln;
    - **Anerkenntnis-Falle:** Unterschrift unter eine „Rückzahlungsvereinbarung“ kann konstitutives Anerkenntnis sein und das Gate (Skill `rueckforderung-gate`) nachträglich entwerten → vor Unterschrift Gate-Ergebnis dokumentieren, ausdrücklichen Vorbehalt („ohne Anerkennung einer Rechtspflicht, zur Vermeidung von Nachteilen“) aufnehmen; Gegenstück: DG-Verzicht schriftlich fixieren;
    - **Verjährung/Verfall:** die für Entgelt-Übergenüsse einschlägige Frist exakt so, wie die Memo-Linie sie trägt (allgemeine Bereicherungsverjährung vs. kürzere Frist bei periodischen Bezügen — KEINE Zahl aus Modellwissen); KV-/vertragliche Verfallklauseln: gelten sie auch für DG-Rückforderungen? (Memo; sonst Prüfpunkt);
    - **Sicherung des DN:** Beweise (alle Abrechnungen, DG-Aufstellung, eigene Gegenrechnung), schriftliche Fassung des Angebots verlangen.
  - **Sofort-Triage:** Abzug bereits angekündigt/erfolgt? · Existenzminimum unterschritten? · Vereinbarungstext liegt vor? · Anerkenntnis-Formulierungen enthalten? · Verjährungs-/Verfallfenster geprüft?
  - **Router:** → `brutto-netto-steuer-sv` (Steuerwirkung jeder Variante), `anschluss-routing` (ASG/AK/Anwalt), `rueckforderung-gate` (zurück, wenn Anerkenntnis droht bevor Gate geklärt).

- [ ] **Step 2: Verify norms.**

```bash
for s in "EO 293" "ABGB 1431" "ABGB 1438"; do python3 tools/ris_client.py norm $s; done
python3 tools/ris_client.py judikatur "Aufrechnung Existenzminimum" --gericht OGH
```
Expected: HTTP 200; judikatur returns the memo anchors.

- [ ] **Step 3: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 4: Commit.**

```bash
git add arbeitsrecht-entgelt/skills/rueckzahlung-modalitaeten/SKILL.md
git commit -m "feat(skill): rueckzahlung-modalitaeten — Aufrechnung, Existenzminimum, Anerkenntnis-Falle"
```

---

## Task 9: Skill `anschluss-routing`

**Files:**
- Create: `arbeitsrecht-entgelt/skills/anschluss-routing/SKILL.md`

- [ ] **Step 1: Write the SKILL.md**:
  - **description:** Abschluss-Router der Entgelt-Vertikale: verweist auf die Schwester-Vertikalen (Vertragsänderung, Beendigung, Zivilprozess/Exekution), AK/Arbeitsrechtsanwalt und Steuerberater. + `Kein deutsches Recht.`
  - **Normen anchor:** keiner nötig über die Routing-Zeilen hinaus; falls §§ zitiert werden, nur bereits registrierte.
  - **Router table:**
    - Erhöhung könnte gewollt (gewesen) sein / Änderungsregime → Plugin `arbeitsrecht-vertragsaenderung` (`aenderungsregime`);
    - Konflikt eskaliert Richtung Kündigung/Entlassung/Austritt → Plugin `arbeitsrecht-beendigung` (`einstieg-arbeitsrecht`);
    - DG klagt / DN wehrt Klage ab / Exekution → Plugin `zivilprozess-exekution` (`einstieg-zivilverfahren`);
    - verbindliche Beurteilung / Vertretung → AK bzw. Arbeitsrechtsanwalt;
    - Aufrollung, Werbungskosten, Arbeitnehmerveranlagung, Erlass-Besteuerung → Steuerberater.
  - **Driver-Seat-Hinweis** am Ende.

- [ ] **Step 2: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 3: Commit.**

```bash
git add arbeitsrecht-entgelt/skills/anschluss-routing/SKILL.md
git commit -m "feat(skill): anschluss-routing (entgelt)"
```

---

## Task 10: Plugin docs — schnellstart, werkstatt, README

**Files:**
- Create: `arbeitsrecht-entgelt/arbeitsrecht-entgelt-schnellstart.md`
- Create: `arbeitsrecht-entgelt/arbeitsrecht-entgelt-werkstatt.md`
- Create: `arbeitsrecht-entgelt/README.md`

- [ ] **Step 1: Read the three phase-6 docs** to copy structure/tone exactly:

```bash
cat arbeitsrecht-vertragsaenderung/arbeitsrecht-vertragsaenderung-schnellstart.md
cat arbeitsrecht-vertragsaenderung/arbeitsrecht-vertragsaenderung-werkstatt.md
cat arbeitsrecht-vertragsaenderung/README.md
```

- [ ] **Step 2: Write `schnellstart.md`** — the 6-skill flow: einstieg-entgelt → rueckforderung-gate → konkludente-erhoehung → brutto-netto-steuer-sv → rueckzahlung-modalitaeten → anschluss-routing, one-line purpose each (mirror format).

- [ ] **Step 3: Write `werkstatt.md`** — worked walkthrough on the **anonymized** Überzahlungs-case (referencing the test-akte from Task 12; fiktive Beträge only).

- [ ] **Step 4: Write `README.md`** — purpose; boundary vs `arbeitsrecht-vertragsaenderung` (prospektive Änderung) und `arbeitsrecht-beendigung` (Ende des Verhältnisses); skill list; grounding note (RIS + BMF/ÖGK/KV als externe Autorität); disclaimer.

- [ ] **Step 5: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 6: Commit.**

```bash
git add arbeitsrecht-entgelt/arbeitsrecht-entgelt-schnellstart.md arbeitsrecht-entgelt/arbeitsrecht-entgelt-werkstatt.md arbeitsrecht-entgelt/README.md
git commit -m "docs(plugin): schnellstart, werkstatt, README für arbeitsrecht-entgelt"
```

---

## Task 11: Private Fallanalyse (lokal, NIE committen)

**Files:**
- Create: `testakten/lohnzahlung/analyse.md` (**gitignored**)

**Interfaces:**
- Consumes: memo (Task 2), skills (Tasks 4-8) as method; real documents in `testakten/lohnzahlung/` (Dienstvertrag inkl. Anlage A, 6 Nettoabrechnungen — PDF-Texte bereits extrahiert).

- [ ] **Step 1: Write `analyse.md`** with this exact structure (real figures allowed — file stays local):
  1. **Kopf:** „Private Fallanalyse — KEINE RECHTSBERATUNG; Vorbereitung für AK-/Anwalts-/Steuerberater-Gespräch. Nicht committen (gitignored).“
  2. **Sofort-Triage-Dashboard** (Konvention): Rolle DN; Stand: mündliches Angebot vom 08.07.2026 (2/3 Erlass, 1/3 Rückzahlung); Eilfrist: keine gesetzte Frist bekannt, aber vor nächster Gehaltsabrechnung klären (einseitiger Abzug?); Risiko-Ampel.
  3. **Sachverhalts-Rekonstruktion + Kontrollrechnung** (Tabelle aus den Abrechnungen): Fixum lt. DV/Anlage A 14 × 8.571,43; ab Abrechnung Juli 2025: 10.005,67 (+1.434,24) **rückwirkend per April 2025** (NZ Grundgehalt 4.302,72 = 3 × 1.434,24; NZ 14. MG 1.202,41); April 2026 weiterhin 10.005,67. Hochrechnung Apr 2025–Jun 2026 (15 Monate × 1.434,24 = 21.513,60 brutto laufend) + Sonderzahlungs-Delta (13./14. Bezug zum erhöhten Satz; Juli-2025-Zeile 1.202,41 belegt anteilig) ⇒ Größenordnung **~24-25 T€ brutto** `[gegen Excel des DG abzugleichen — liegt noch nicht vor]`. Fehlende Abrechnungen (Aug 2025–März 2026, Mai/Jun 2026) als Lücke ausweisen.
  4. **Frage 1 — Gutgläubiger Verbrauch?** Subsumtion nach `rueckforderung-gate` (Memo-Kriterien): pro Gutgläubigkeit (Juli = vertraglicher Auszahlungsmonat des variablen Gehalts lt. Anlage A Pkt 2.2.1 → Gehaltssprung im Juli plausibel als Variablen-/Prämieneffekt; stark schwankende Auszahlungsbeträge März-Juli 2025 durch Reisekosten/Sachbezug/SZ machen den Sprung unauffällig; kein Hinweisschreiben des DG; DN hat Erhöhung nicht bewusst bemerkt); contra (Director-Position; +16,7 % Fixum; NZ-Zeilen auf der Juli-Abrechnung lesbar); Zwischenergebnis + Teilbarkeits-Betrachtung (NZ-Zeilen vs. laufende Erhöhung; Zeiträume). **Ausdrücklich: Beweislast-/Maßstabs-Aussagen nur aus dem Memo.**
  5. **Frage 2 — Konkludente Erhöhung?** Subsumtion nach `konkludente-erhoehung`: kein erkennbarer Erklärungswert, Schriftformklausel Pkt 16 DV, keine begleitende Erklärung bekannt ⇒ voraussichtlich **nein** — aber als Verhandlungsargument zweiter Linie dokumentieren; Konsequenz: DG darf pro futuro auf 8.571,43 (+ etwaige KV-Erhöhungen) zurückgehen `[prüfen: wurde ab Juli 2026 bereits abgesenkt?]`.
  6. **Frage 3 — Steuer/SV-Folgen des Angebots** nach `brutto-netto-steuer-sv`: (a) SV: SV-Grundlage war durchgehend an der HBGl gedeckelt (6.450,00 in 2025; 6.930,00 in 2026, lt. Abrechnungen) → auf das Delta fiel **keine SV** an → SV-neutral, Rückforderung darf keinen SV-Anteil enthalten; (b) LSt: Delta wurde mit Grenzsteuersatz versteuert; Rückzahlung 2026 → Entlastung via Aufrollung (nur für 2026er-Monate) bzw. Werbungskosten (§ 16 Abs 2 EStG) — Timing-/Progressionsnachteil beziffern; (c) **Erlass von 2/3** als möglicher Vorteil aus dem Dienstverhältnis → LSt-Risiko auf den erlassenen Teil, unbedingt vor Unterschrift mit Steuerberater klären + Klausel „DG trägt allfällige Lohnabgaben aus dem Erlass“; (d) Netto-Rechnung des Angebots in Tabelle: „1/3 brutto zurück“ vs. „1/3 netto zurück“ vs. „netto-für-netto + Aufrollung durch DG“.
  7. **Frage 4 — Vorgehen** (Stufenplan): (1) nichts unterschreiben, kein Anerkenntnis (auch nicht per Mail „passt“); (2) schriftliche Fassung des Angebots + Excel + Salary Sheet anfordern, gegen Kontrollrechnung abgleichen; (3) Gate-Position festhalten (gutgläubiger Verbrauch) — Verhandlungshebel: Angebot ist Ausgangspunkt, nicht Obergrenze des Nachlasses; (4) Steuerklausel + Ratenklausel (Existenzminimum) in jede Vereinbarung; (5) AK/Arbeitsrechtsanwalt für verbindliche Beurteilung, Steuerberater für Aufrollung/Erlass — **dieser Text ist Vorbereitung, nicht Entscheidung**; (6) Fristenlage im Auge behalten (Verjährungs-/Verfallfenster aus dem Memo; keine Hektik des DG übernehmen).
  8. **`[noch zu klären]`-Liste:** Salary Sheet (unterfertigt), Excel des DG, schriftliches Angebot, DG-Zeitraum/Gesamtbetrag brutto/netto, fehlende Abrechnungen, Gehaltshöhe ab Juli 2026, etwaige interne Kommunikation zur Erhöhung.
  Alle Judikatur-/Norm-Aussagen mit Permalink aus dem Memo; Sekundärquellen mit URL.

- [ ] **Step 2: Cross-check figures** against the extracted PDF texts (March-July 2025, April 2026) — every number in section 3 must trace to a payslip line or be marked `[hochgerechnet]`.

- [ ] **Step 3: Verify the file stays local.**

```bash
git status --short | grep lohnzahlung
```
Expected: **no output**.

*(No commit — local file. Send the analysis to the user via SendUserFile when done.)*

---

## Task 12: Anonymized test-akte + anonymization gate

**Files:**
- Create: `testakten/entgelt-ueberzahlung/sachverhalt.md`
- Create: `testakten/entgelt-ueberzahlung/loesung.md`

**Interfaces:**
- Consumes: skills (Tasks 4-9) as method; memo anchors (Task 2).

- [ ] **Step 1: Read an existing test-akte** for the two-file format:

```bash
cat testakten/dienstvertrag-nachtrag-aenderungsangebot/sachverhalt.md
cat testakten/dienstvertrag-nachtrag-aenderungsangebot/loesung.md
```

- [ ] **Step 2: Write `sachverhalt.md`** — the fictional twin (mark figures `(fiktiv/illustrativ)`):
  - Angestellter „Mandant (Angestellter, IT-Branche), Wien“ bei `MUSTER IT Consulting AG, Niederlassung Wien`; IT-KV; Dienstbeginn 1. März.
  - DV: Jahreszielgehalt 96.400 € = Fixum **14 × 5.100 €** + variables Gehalt **25.000 €/Jahr**, Auszahlung des variablen Gehalts im Juli fürs abgelaufene Geschäftsjahr; Schriftformklausel.
  - Ab der Juli-Abrechnung des ersten Jahres: Fixum kommentarlos **5.950 €** (+850 €/Monat) inkl. Nachzahlungszeile rückwirkend per April (3 × 850 = 2.550 €); läuft ~15 Monate unbemerkt weiter.
  - HBGl-Variante einbauen: Fixum liegt **unter** der HBGl (SV fiel auf das Delta an) — im Unterschied zum Realfall, damit die Lösung beide SV-Szenarien zeigt (die loesung behandelt „über HBGl“ als Variante).
  - Entdeckung durch DG nach ~15 Monaten; mündliches Angebot: **2/3 Erlass, 1/3 Rückzahlung**; Excel des DG weicht von eigener Aufstellung ab; DN hat die Erhöhung nicht bewusst bemerkt und verbraucht.
  - Fragestellungen = die vier Fallfragen (gutgläubiger Verbrauch / konkludente Erhöhung / LSt+SV / Vorgehen).

- [ ] **Step 3: Write `loesung.md`** — Musterlauf der Skill-Kette: einstieg-Dashboard → Gate-Subsumtion (Teilbarkeit NZ-Zeile vs. laufend) → § 863-Abgrenzung → Steuer/SV-Tabelle (beide HBGl-Szenarien; Erlass-Falle) → Modalitäten (Existenzminimum, Anerkenntnis-Vorbehalt) → Routing. Nur RIS-auflösbare Zitate (aus dem Memo); Sekundärquellen als externe Autorität mit URL.

- [ ] **Step 4: Anonymization gate — grep for forbidden strings** (real names, employer, IDs, password, real figures):

```bash
grep -rEi "NTT|Stahl|Richard|Schönbrunner|Handelskai|Procurator|GBMS|Presales|139823|10423|1419 04|AT67|BAWAATWW|pHL7|8\.?571|10\.?005|1\.?434|4\.?302|1\.?202|6\.?450|6\.?930|170\.000|120\.000|50\.000|Rotter|Schoon" testakten/entgelt-ueberzahlung/ arbeitsrecht-entgelt/
```
Expected: **no matches** (exit code 1). Any hit must be removed before continuing.

- [ ] **Step 5: Confirm no real-akte path staged.**

```bash
git status --short | grep lohnzahlung
```
Expected: **no output**.

- [ ] **Step 6: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 7: Commit.**

```bash
git add testakten/entgelt-ueberzahlung/
git commit -m "test(akte): anonymisierte Test-Akte entgelt-ueberzahlung"
```

---

## Task 13: Cross-links + README roadmap

**Files:**
- Modify: `arbeitsrecht-vertragsaenderung/skills/anschluss-routing/SKILL.md` (one router row)
- Modify: `arbeitsrecht-beendigung/skills/anschluss-routing/SKILL.md` (one router row)
- Modify: `README.md` (plugin table, roadmap, counts)

- [ ] **Step 1: Add back-pointer rows** (open each file first, match its table format): „Entgelt wurde irrtümlich über-/nachgezahlt, DG fordert zurück → Plugin `arbeitsrecht-entgelt` (`einstieg-entgelt`)“.

- [ ] **Step 2: Update `README.md`:**
  - Plugin table: add row 5 (`arbeitsrecht-vertragsaenderung` — fehlt dort bisher! Headline-Gate **Änderungsregime**) and row 6 (`arbeitsrecht-entgelt` — Headline-Gate **Rückforderbarkeit (gutgläubiger Verbrauch)**).
  - `## Aufbau` tree: add `arbeitsrecht-vertragsaenderung/` + `arbeitsrecht-entgelt/` lines.
  - Roadmap: add missing `- [x] **Phase 6 — arbeitsrecht-vertragsaenderung**` line and new `- [x] **Phase 7 — arbeitsrecht-entgelt** (ABGB § 1431/EStG/ASVG) + Test-Akte`.
  - Stand-Zeile: recount (Plugins, Skills, Test-Akten, verifizierte Gesetzesnummern) — count live: `ls */skills/ | …`, `python3 -c "import tools.ris_client as r; print(len(r.GESETZESNUMMER))"` — no guessed numbers.

- [ ] **Step 3: Run harness.** `python3 tools/verify.py` → `0 failures`.

- [ ] **Step 4: Commit.**

```bash
git add arbeitsrecht-vertragsaenderung/skills/anschluss-routing/SKILL.md arbeitsrecht-beendigung/skills/anschluss-routing/SKILL.md README.md
git commit -m "feat(routing): cross-links zu arbeitsrecht-entgelt + README-Roadmap (Phase 6+7)"
```

---

## Task 14: Adversarial legal review + fixes

**Files:**
- Modify: any file under `arbeitsrecht-entgelt/`, `testakten/entgelt-ueberzahlung/` flagged by review; `testakten/lohnzahlung/analyse.md` (local) if flagged.

- [ ] **Step 1: Dispatch adversarial reviewer subagents** (Sonnet; one per dimension, parallel): brief = „Du bist strenge:r österreichische:r Arbeitsrechts-/Steuerrechts-Praktiker:in. Prüfe <files> auf: (a) falsche/veraltete §-Nummern oder Gesetz-Zuordnungen; (b) deutsches Recht ohne `(DE)`-Markierung (insb. § 812 BGB-Denke bei Bereicherung, dt. ‚Entreicherung‘-Terminologie); (c) dogmatisch falsche Aussagen (gutgläubiger Verbrauch: Maßstab/Beweislast; brutto/netto; § 16 Abs 2 EStG; HBGl-Logik; Existenzminimum bei Aufrechnung; Verjährung/Verfall); (d) GZ/RS-Nummern, die nicht in RIS auflösen; (e) Anonymisierungslecks in den committbaren Dateien. Liefere MUST-FIX vs. MINOR mit file:line und korrekter Aussage + Beleg.“
- [ ] **Step 2: Verify each flagged correction live** (`norm`, `leit`, `judikatur`) — auch Reviewer-Korrekturen nie aus Modellwissen übernehmen.
- [ ] **Step 3: Fold in MUST-FIX** (and cheap MINOR). Re-run anonymization grep (Task 12 Step 4 command). `python3 tools/verify.py` → `0 failures`.
- [ ] **Step 4: Commit.**

```bash
git add -A && git status --short | grep -v lohnzahlung
git commit -m "fix(review): adversariale Rechts-Review eingearbeitet (entgelt)"
```
(Before committing confirm `git status --short` shows no `testakten/lohnzahlung` path.)

---

## Task 15: Full verification + foundation-freeze proof + PR

- [ ] **Step 1: Prove foundations untouched.**

```bash
git diff --stat main -- references/zitierweise.md references/methodik-buergerliches-recht.md
```
Expected: **empty**.

- [ ] **Step 2: Full harness.**

```bash
python3 tools/verify.py
```
Expected: `0 failures`; counts increased; smoke green; sha256 pins intact.

- [ ] **Step 3: Final privacy sweep over everything staged in this branch.**

```bash
git diff main --name-only | grep lohnzahlung; git log main..HEAD --name-only | grep lohnzahlung
```
Expected: **no output** for both.

- [ ] **Step 4: Push branch + open PR** (title: „feat: Vertikale arbeitsrecht-entgelt (Phase 7) — Überzahlung/Rückforderung, RIS-gegroundet“; body: spec link, verification evidence, Anonymisierungs-Gate-Ergebnis). After bots run: **read CodeRabbit/Codex threads before merge** (project memory rule).

- [ ] **Step 5: Update project memory** — 6th vertical, verified ESTG/ASVG GNRs, HBGl lesson, foundations frozen.

---

## Self-Review

**1. Spec coverage:** Kontext/4 Fallfragen (Spec §1) → Task 11 (analyse.md §§ 4-7). Scope/Naht (Spec §2) → Task 3 description, Task 6 cross-route, Task 9 + Task 13 back-pointers. 6-Skill-Spine (§3) → Tasks 4-9 (1:1, Slugs identisch). Test-Akte + Fuzzing + HBGl-Variante (§4) → Task 12; private Analyse lokal (§4) → Task 11 + gitignore (bereits committet, `b9af0f4`). GNRs EStG/ASVG + externe-Autoritäten-Wrinkle (§5) → Task 1 + Global Constraints. Invarianten/Gates (§6) → Tasks 12 (grep gate), 14 (Review), 15 (freeze proof, verify, PR); Marketplace (§7) → Task 3. Build-Sequenz (§8) → Task-Reihenfolge 1-15 (gitignore war Schritt 0). Offene Punkte (§9) → Task 11 §8 + Task 4 Rückfrage. ✓

**2. Placeholder scan:** deliberate `<verified>`/`<CANDIDATE_GNR_*>` placeholders exist only where quellenhygiene forbids inventing numbers; each has a verification step producing the real value. No TODO/TBD. ✓

**3. Name consistency:** Slugs `einstieg-entgelt`, `rueckforderung-gate`, `konkludente-erhoehung`, `brutto-netto-steuer-sv`, `rueckzahlung-modalitaeten`, `anschluss-routing` identical in File Structure, Task 4 router, Tasks 5-9, Task 10 schnellstart, Task 12 loesung. Registry keys `ESTG`/`ASVG` consistent Tasks 1/4/7. Testakte dir `testakten/entgelt-ueberzahlung/` consistent Tasks 12/14 and spec. Memo path `testakten/lohnzahlung/ris-recherche.md` consistent Tasks 2/5/7/8/11. ✓
