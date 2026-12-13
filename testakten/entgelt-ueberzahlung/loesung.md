# Lösung / Triage — Entgelt-Überzahlung: Fixum-Erhöhung, Nachzahlung und Erlass-Angebot

> Musterlauf der Plugin-Pipeline `arbeitsrecht-entgelt` gegen `sachverhalt.md`. **Jede** Norm-Fundstelle ist über RIS auflösbar (Permalinks unten, HTTP 200 geprüft); RS-Nummern/GZ stammen ausschließlich aus den sechs Skills des Plugins. Sekundärquellen (WKO/ÖGK) sind ausdrücklich als **externe Autorität — kein Primärrecht** gekennzeichnet. Alle Zahlen fiktiv/illustrativ. Keine Rechtsberatung.

---

## (1) Einstieg-Dashboard — Sofort-Triage (`einstieg-entgelt`)

| Punkt | Befund | Quelle |
|---|---|---|
| Rolle | Dienstnehmer verteidigt sich gegen ein (bislang nur mündliches) Rückforderungsverlangen | Mandantengespräch |
| Verfahrensstand | Innerbetrieblich — mündliches Erlass-/Rückzahlungsangebot, **kein** schriftliches Dokument | Gesprächsnotiz |
| **Eilfrist** | Keine Abzugsdrohung von der nächsten Abrechnung; keine förmliche Frist gesetzt — aber vor jeder Reaktion Vorbehalt sichern | Mandantenangabe → `rueckzahlung-modalitaeten` |
| **Rückforderbarkeit** | Gesonderte Nachzahlungszeile (auffällig) vs. unauffällig eingearbeitete laufende Erhöhung — getrennt zu beurteilen | Abrechnungshistorie → `rueckforderung-gate` |
| Vertragslage | Erhöhung „aus heiterem Himmel", kein plausibler Anlass, keine Bestätigung im Umfeld, Schriftformklausel unangetastet | Dienstvertrag, Sachverhalt → `konkludente-erhoehung` |
| Steuer/SV | DG-Aufstellung nennt eine (nicht als solche bezeichnete) Bruttosumme; 2/3-Erlass mündlich im Raum; HBGl-Frage aktenkundig | DG-Excel, Sachverhalt → `brutto-netto-steuer-sv` (Brutto/Netto: externe Autorität, kein Primärrecht; Erlass-Folge: vollständig offener Prüfpunkt) |

### Risiko-Ampel

- 🔴 **Abweichende Aufstellungen** — die DG-Aufstellung (€ 15.900, fiktiv) weicht von der eigenen Gegenrechnung (€ 15.300, fiktiv) um € 600 ab; ohne Klärung dieser Differenz ist keine Zahl aus diesem Verfahren belastbar.
- 🔴 **DG-Angebot behandelt den Gesamtbetrag als einheitlich geschuldet** — das 2/3-Erlass-Angebot setzt voraus, dass die volle Summe dem Grunde nach rückforderbar wäre; das ist nach dem Gate (Schritt 2) gerade **nicht** gesichert.
- 🟠 **Erlass-Angebot steuerlich ungeprüft** — der 2/3-Erlass (fiktiv) könnte als Vorteil aus dem Dienstverhältnis (§ 25 EStG) nachversteuert werden; vollständig offener Prüfpunkt.
- 🟠 **Kein schriftliches Angebot** — mündliche Zusagen sind im Streitfall nicht beweisbar; schriftliche Fassung vor jeder weiteren Erklärung verlangen.

---

## (2) Rückforderungs-Gate (`rueckforderung-gate`)

### Anspruchsgrundlage

**§ 1431 ABGB** (condictio indebiti) ist die Anspruchsgrundlage; **§ 1437 ABGB** bestimmt die Rechtsfolge für den Empfänger (redlicher oder unredlicher „Besitzer" der Zahlung). Bei objektiv erkennbarem Irrtum **und** tatsächlichem Verbrauch schließt die Jud-33-neu-Linie (RIS-Justiz **RS0010271**, Stamm OGH Präs 1025/28, 23.04.1929) die Rückforderung aus: „Die … auf Grund irrtümlicher Berechnung … ausbezahlten Beträge können in dem Falle redlichen Verbrauches nicht zurückgefordert werden." Maßstab ist **objektiv** (RIS-Justiz **RS0033826**, Stamm OGH 4 Ob 42/69, 15.07.1969): „… er ist vielmehr schon dann nicht mehr anzunehmen, wenn der Bedienstete — nicht nach seinem subjektiven Wissen, sondern objektiv beurteilt — an der Rechtmäßigkeit des ihm ausgezahlten Bezuges auch nur Zweifel hätte haben müssen." Tragende Rationale (Beisatz **T10**, OGH 4 Ob 101/84, zu RS0010271): keine echte Bereicherung bei gutgläubigem Verbrauch — **nicht** ein Schuldmoment des Dienstgebers.

**Abgrenzung zum Vorschuss:** Eine bewusste, im Einvernehmen getroffene Vorschuss-Vereinbarung (RIS-Justiz **RS0033749**, OGH 4 Ob 92/72; **RS0033892**, OGH 9 ObA 1002/94, Provisionsaconto) liegt nach Aktenlage **nicht** vor — die Erhöhung war unkommentiert und unerklärt; die Jud-33-neu-Linie bleibt einschlägig.

### Erkennbarkeits-Prüftabelle, getrennt nach Position

| Kriterium | Nachzahlungszeile (€ 2.550, Juli-Abrechnung, rückwirkend April–Juni) | Laufende Erhöhung (€ 850/Monat, 15 Monate) |
|---|---|---|
| Sprunghöhe | punktuell, drei Monate rückwirkend in einer Zeile gebündelt | ca. **+16,7 %** gegenüber dem bisherigen Fixum (€ 850/€ 5.100) — spürbar, aber in den laufenden Betrag eingearbeitet; nicht „unverhältnismäßig hoch" iSd Beisatz **T1** (OGH 5 Ob 33/69 zu RS0010271) |
| Abrechnungsbild | **gesondert ausgewiesene Zeile** „Nachzahlung Fixum 04–06" — strukturell nahe an der Doppelzahlungs-Konstellation aus Beisatz **T8** (OGH 4 Ob 108/81 zu RS0010271: Auffälligkeit bei untypischer, gesondert erkennbarer Zahlung) | unauffällig in den laufenden Fixum-Betrag eingearbeitet, keine Kennzeichnung |
| Plausibler Anlass | keiner (keine Beförderung, keine KV-Erhöhung dieser Größenordnung, kein Gehaltsgespräch) | ebenso keiner |
| Position/Einblick | keine Personalverrechnungs- oder Lohnbuchhaltungsfunktion des Mandanten | dito |
| Hinweis des Dienstgebers | keiner — „kommentarlos" | keiner |
| Verbrauch | für den gewöhnlichen Lebensunterhalt verwendet — genügt nach Beisatz **T6** (OGH 4 Ob 36/78 zu RS0010271): „muss wenigstens wirtschaftlich gesehen die Funktion haben, dem Lebensunterhalt des Empfängers zu dienen" | dito |

**Vorläufige Einschätzung (Prüfpunkt, keine Entscheidung):** Die **Nachzahlungszeile** trägt mit der gesonderten, auffälligen Ausweisung das stärkste Erkennbarkeitsindiz und tendiert zu **Ausgang B** (rückforderbar) — ein einziges stark belastendes Kriterium kann die Erkennbarkeit für sich allein begründen. Die **unauffällige laufende Erhöhung** spricht dagegen mangels eines einzigen durchschlagenden Kriteriums eher für **Ausgang A** (gutgläubiger Verbrauch). Das Gate ist damit **teilbar** — keine pauschale Antwort für den Gesamtbetrag von € 15.300 (fiktiv).

### Beweislast (direkter Rechtssatz + flankierende Synthese)

Für die Beweislastverteilung existiert ein **eigener arbeitsrechtsspezifischer OGH-Rechtssatz** (RIS-verifiziert 2026-07-11): RIS-Justiz **RS0010182** (Stamm OGH 4 Ob 68/77, 03.05.1977, Normen § 328, § 1437 ABGB) — „Der einen zu Unrecht ausgezahlten Dienstbezug rückfordernde Dienstgeber hat die Unredlichkeit des Dienstnehmers zu beweisen." Linie mit 16 Entscheidungen, u. a. 8 ObA 9/16f (27.04.2016: dreimalige Nachfrage + Zusicherung der Richtigkeit → Gutgläubigkeit bejaht, Klage abgewiesen), zuletzt 8 Ob 38/19z (2019). Flankierend (nachrangig) die bisherige Synthese: § 1437 ABGB qualifiziert den Empfänger als „redlichen oder unredlichen **Besitzer**"; der allgemeine besitzrechtliche Grundsatz (RIS-Justiz **RS0010185**, Stamm OGH 6 Ob 331/63, Norm § 328 ABGB, **nicht** arbeitsrechtsspezifisch) legt nahe, dass nicht der Besitzer seine Redlichkeit, sondern der Gegner dessen Unredlichkeit zu beweisen hat. **Übertragen (Synthese):** Der Dienstgeber trägt die Beweislast dafür, dass der Mandant die Unrechtmäßigkeit der Überzahlung objektiv hätte erkennen müssen. **Bestätigt durch externe Autorität (kein Primärrecht):** WKO, „Rückforderung irrtümlicher Zahlungen" (wko.at/entlohnung/rueckforderung-irrtuemlicher-zahlungen, Abrufdatum 2026-07-08) — der Dienstgeber muss die Umstände der Unredlichkeit behaupten und beweisen.

### Verjährung

Bei Entdeckung nach ~15 Monaten (frühestes betroffenes Auszahlungsdatum: **Juli, Jahr 1** — die Frist läuft ab **Auszahlung**, nicht ab dem wirtschaftlichen Bezugsmonat; die rückwirkende Nachzahlung für April–Juni floss erst mit der Juli-Abrechnung, s. Abschnitt (4)) ist die 3-Jahres-Frist (**OGH 9 ObA 157/97x**, 26.11.1997, analog § 1486 Z 5 ABGB statt der allgemeinen 30-jährigen Frist des § 1479 ABGB: „Der auf § 1431 ABGB gestützte Anspruch … ist … ein Bereicherungsanspruch aus einem … Geschäft des täglichen Lebens … dem in § 1486 Z 5 ABGB genannten Anspruch des Dienstgebers auf Rückforderung eines Vorschusses nicht unähnlich.") **bei weitem nicht erreicht** — kein Verjährungseinwand zum jetzigen Zeitpunkt, aber im Auge zu behalten, falls sich die Verhandlung über Jahre hinzieht.

### Zwischenergebnis Gate

| Position (fiktiv) | Betrag | Tendenz | Weiterleitung |
|---|---|---|---|
| Nachzahlungszeile (April–Juni) | € 2.550 | tendenziell **Ausgang B** — Erkennbarkeit wahrscheinlich zu bejahen | `brutto-netto-steuer-sv`, `rueckzahlung-modalitaeten` |
| Laufende Erhöhung (15 Monate) | € 12.750 | tendenziell **Ausgang A** — gutgläubiger Verbrauch wahrscheinlich | → weiter zu Schritt (3): war die Erhöhung womöglich doch gewollt? |
| Verjährung | — | (noch) kein Thema bei ~15 Monaten | — |

---

## (3) Konkludente Erhöhung (`konkludente-erhoehung`)

Für den Teil, der im Gate zu Ausgang A tendiert (laufende Erhöhung, € 12.750), ist zusätzlich zu prüfen, ob die Erhöhung nicht doch **gewollt** — also zu einer schlüssigen Vertragsergänzung nach **§ 863 ABGB** geworden — war; sonst dürfte der Dienstgeber pro futuro nicht einfach auf € 5.100 zurückgehen.

### RS0014526-Tatbestand — Prüftabelle

| Kriterium (RS0014526, Stamm OGH 9 ObA 205/89, 13.09.1989) | Verlangt von der Linie | Vorliegender Fall | Einschätzung |
|---|---|---|---|
| Anzahl der Erhöhungen | mehrfach (Fallbeispiel: sechsmal) | genau **einmal** | Tatbestandsmerkmal **nicht erfüllt** |
| Zeitspanne | mehrjährig (Fallbeispiel: vier Jahre) | ~15 Monate, einmaliger Vorfall | ebenso **nicht erfüllt** |
| Regelmäßigkeit/Muster | „alljährlich" (Folgeentscheidung 9 ObA 66/93) | kein wiederkehrendes Muster | ebenso **nicht erfüllt** |

**RS0014526 („Jahrelange Aufrechterhaltung einer ziffernmäßig bestimmten überkollektivvertraglichen Entlohnung [sechsmalige Erhöhung in vier Jahren] führt zu einer entsprechenden schlüssigen Ergänzung des Einzelarbeitsvertrages.") deckt die vorliegende, einmalige Fixum-Erhöhung nicht** — die Übertragbarkeit auf einen Einzelfall ist durch diese Linie nicht gedeckt.

### Empfängerhorizont (RS0014154) und Schweigen (RS0047273)

RIS-Justiz **RS0014154** (Stamm OGH 4 Ob 35/79, 08.05.1979): Entscheidend ist, „was der Partner bei sorgfältiger Würdigung dem Erklärungsverhalten entnehmen kann, welchen Eindruck [der] Arbeitnehmer von dem schlüssigen Verhalten des Arbeitgebers haben **mussten**, nicht aber das tatsächliche Vorhandensein eines Erklärungswillens auf Seiten des Arbeitgebers." Der Dienstgeber hat die Erhöhung **nie** angekündigt, erläutert oder in einem Gehaltsgespräch bestätigt — „kommentarlos" spricht objektiv **gegen** den Eindruck einer gewollten Erhöhung. Ergänzend RIS-Justiz **RS0047273** (Stamm OGH 10 Ob 511/95, 09.05.1995; Beisatz **T2**, OGH 9 ObA 182/00f): „Der bloßen Entgegennahme … kommt allein noch kein Erklärungswert im Sinne eines Einverständnisses … zu." Die bloße vorbehaltlose Entgegennahme der höheren Zahlung ist damit für sich genommen **keine** Willenserklärung des Mandanten.

### Schriftformklausel

Die im Dienstvertrag vereinbarte Schriftformklausel (§ 884 ABGB) bindet grundsätzlich beide Seiten; nach RIS-Justiz **RS0038673** (Stamm OGH 7 Ob 509/56, 17.10.1956; Beisatz **T1**, OGH 1 Ob 657/37, SZ 19/214) können die Parteien vom Formvorbehalt „nicht einseitig, wohl aber einverständlich … auch konkludent" abgehen — das setzt aber voraus, dass **die Klausel selbst**, nicht nur die einzelne Abweichung, als einverständlich fallen gelassen erkennbar ist. Eine einmalige, unkommunizierte Fixum-Erhöhung überwindet diese hohe Hürde **nicht**.

### Ergebnis: Ausgang A — keine schlüssige Änderung

Der Dienstgeber darf **pro futuro** auf das ursprüngliche Fixum (€ 5.100) zurückgehen; die Rückforderung **für die Vergangenheit** bleibt ausschließlich eine Frage des Gate-Ergebnisses aus Schritt (2). Kein Wechsel zur Schwester-Vertikale `arbeitsrecht-vertragsaenderung` — dort erst relevant, wenn der Dienstgeber das Entgelt künftig formal (mit Nachtrag oder Änderungskündigung) anpassen will (Kontrastfolie: RIS-Justiz **RS0109380**, OGH 8 ObA 35/98z, 12.02.1998 — betrifft die *Verschlechterung* der Entgeltbedingungen, hier nicht die Weiche).

---

## (4) Brutto-Netto-Steuer-SV (`brutto-netto-steuer-sv`)

Dieser Schritt betrifft **nur** den Teil, der im Gate zu Ausgang B tendiert — die **Nachzahlungszeile (€ 2.550, fiktiv)**. Die laufende Erhöhung (€ 12.750, Ausgang A) entfällt hier, da die Rückforderung für diesen Teil bereits am gutgläubigen Verbrauch scheitert.

### Brutto oder Netto — Prüfpunkt, KEINE gesicherte Rechtslage

**Kein OGH-Fund** zur Frage, ob der Bereicherungsanspruch (§ 1431 ABGB) brutto oder netto bemessen wird. Einzige verfügbare Quelle — **externe Autorität, kein Primärrecht**: WKO, „Rückforderung irrtümlicher Zahlungen" (wko.at/entlohnung/rueckforderung-irrtuemlicher-zahlungen, Abrufdatum 2026-07-08) rechnet den Bereicherungsanspruch in **Brutto**-Differenzbeträgen. Die DG-Aufstellung (€ 15.900, fiktiv) ist folglich **nicht unwidersprochen** als Brutto-Rechenbasis zu akzeptieren — insbesondere nicht, bevor der Höchstbeitragsgrundlagen-Effekt (unten) geprüft ist.

### HBGl-Effekt — zwei Szenarien für dieselbe Nachzahlungszeile (€ 2.550, fiktiv)

**§ 45 Abs 1 ASVG:** „Die allgemeine Beitragsgrundlage … darf die Höchstbeitragsgrundlage nicht überschreiten." Daraus folgt als eigenständige Ableitung aus dem Beitragsrecht (nicht durch eine zitierte Entscheidung, sondern durch den Normwortlaut selbst getragen): Lag das Fixum bereits ohne die Erhöhung über der monatlichen HBGl, fiel auf den (weiteren) Überzahlungsteil **keine** SV-Pflicht an — SV-seitig gibt es dann nichts rückabzuwickeln.

| Szenario | Monatliche HBGl (fiktiv) | Fixum alt/neu | SV-pflichtiger Anteil der Nachzahlungszeile | SV-freier Anteil |
|---|---|---|---|---|
| **A — Aktenlage** (`sachverhalt.md`): Fixum durchgehend **unter** HBGl | € 6.400 | € 5.100 / € 5.950 — beide unter € 6.400 | volle **€ 2.550** (3 × € 850, keine Kappung) | € 0 |
| **B — Variante** (rein hypothetisch, zur Illustration; **nicht** Teil der Aktenlage): Fixum liegt **über** HBGl | € 5.500 | € 5.100 unter, € 5.950 über HBGl (+ € 450 über der Kappungsgrenze) | 3 × (€ 5.500 − € 5.100) = **€ 1.200** | 3 × € 450 = **€ 1.350** (bereits über der HBGl gedeckelt, SV-neutral) |

**Konsequenz:** In Szenario A entspricht der SV-pflichtige Rückforderungsteil der vollen Nachzahlungszeile; in Szenario B wäre nur ein Teilbetrag (€ 1.200 von € 2.550) überhaupt SV-relevant — der Rest hätte, weil er ohnehin oberhalb der Kappungsgrenze lag, **keinen** SV-Effekt gehabt. Welches Szenario zutrifft, ist anhand der **tatsächlich aktuell geltenden** monatlichen HBGl **live bei der ÖGK** zu verifizieren (externe Autorität, kein Primärrecht) — die hier verwendeten Zahlen sind fiktiv und dienen ausschließlich der Illustration der Rechenlogik aus § 45 Abs 1 ASVG. **Szenario A — SV-Korrekturweg:** Da hier tatsächlich SV-Beiträge auf die volle Nachzahlungszeile entrichtet wurden, läuft die SV-seitige Korrektur über **§ 69 Abs 1 ASVG** (Rückforderung zu Ungebühr entrichteter Beiträge; Verjährung **5 Jahre** ab Zahlung) — gesondert von, und mit längerer Frist als, der zivilrechtlichen 3-Jahres-Verjährung (§ 1486 Z 5 ABGB analog, s. Schritt 2).

### Lohnsteuer — Aufrollung und Kalenderjahr-Grenze

**§ 16 Abs 2 EStG** (Wortlaut): „Zu den Werbungskosten zählt auch die Erstattung (Rückzahlung) von Einnahmen … Steht ein Arbeitnehmer in einem aufrechten Dienstverhältnis zu jenem Arbeitgeber, dem er Arbeitslohn zu erstatten (rückzuzahlen) hat, so hat der Arbeitgeber die Erstattung (Rückzahlung) beim laufenden Arbeitslohn als Werbungskosten zu berücksichtigen." Satz 2 ist **gesetzliche Pflicht** des Dienstgebers — unabhängig davon, in welchem Kalenderjahr die Rückzahlung erfolgt.

**Kalenderjahr-Problem der Nachzahlungszeile:** Die € 2.550 wurden im **Juli (Jahr 1)** ausbezahlt; eine Rückzahlung im Zuge der jetzigen Verhandlung würde erst im **Herbst (Jahr 2)** erfolgen — ein **anderes** Kalenderjahr. **§ 77 Abs 3 EStG** erlaubt dem Dienstgeber die Aufrollung „im laufenden Kalenderjahr" — für eine Rückzahlung im Folgejahr ist diese Aufrollungsbefugnis **nicht ohne Weiteres** einschlägig; der Progressions-/Timing-Effekt (Versteuerung damals zum Grenzsteuersatz Jahr 1, Entlastung erst im Jahr der Rückzahlung) bleibt insoweit bestehen und ist mit Lohnverrechnung/Steuerberater zu klären. Die **gesetzliche Pflicht** aus § 16 Abs 2 Satz 2 EStG, die Rückzahlung beim laufenden Arbeitslohn zu berücksichtigen, besteht davon **unabhängig** fort. Die Aufrollungsfrist **15. Februar des Folgejahres** hat für Vorjahres-Bezüge einen Primärrechts-Anker in **§ 77 Abs 5 EStG** (Nachbar-Tatbestand, nicht deckungsgleich mit dem Übergenuss-Fall); die 31.-Mai-Frist ist nur über WKO-Praxis belegt. Beides für Übergenuss-Rückzahlungen nicht spezifisch bestätigt — **Prüfpunkt, keine Rechtsregel**.

### Erlass-Falle (§ 25 EStG) — VOLLSTÄNDIG OFFEN

**Keine belastbare österreichische Quelle gefunden** — weder bejahend noch verneinend —, ob ein (Teil-)Erlass der Rückforderung (hier: € 10.600, fiktiv, bezogen auf die DG-Summe von € 15.900) einen **Vorteil aus dem Dienstverhältnis** (§ 25 Abs 1 Z 1 lit a EStG) darstellt und damit selbst lohnsteuer-/SV-pflichtig würde. Dieser Punkt ist **vor jeder Unterschrift** mit dem Steuerberater zu klären — als offener Punkt, nicht als geklärte Unbedenklichkeit.

### Rechentabelle (Kern-Deliverable, nur Nachzahlungszeile — Gate-Ausgang B)

| Position (fiktiv) | Brutto | LSt-Effekt | SV-Effekt | Netto wirksam |
|---|---|---|---|---|
| Nachzahlungszeile (€ 2.550, April–Juni Jahr 1) | € 2.550 (Brutto-Bemessung: externe Autorität, kein Primärrecht) | Aufrollung im selben Kj (§ 77 Abs 3 EStG) **nicht** ohne Weiteres möglich (Rückzahlung fällt in Jahr 2); § 16 Abs 2 Satz 2 EStG-Pflicht des DG besteht unabhängig davon | Szenario A (HBGl-fiktiv € 6.400): volle € 2.550 SV-pflichtig · Szenario B (HBGl-fiktiv € 5.500): nur € 1.200 SV-pflichtig | mit Lohnverrechnung/Steuerberater konkret zu beziffern |
| Laufende Erhöhung (€ 12.750, Ausgang A) | entfällt — Ausgang A schließt Rückforderung für diesen Teil aus | entfällt | entfällt | € 0 |
| **Angebotener Erlass (€ 10.600, fiktiv)** | bezogen auf DG-Summe € 15.900 — Prämisse durch das Gate **nicht** gedeckt (s. u.) | § 25 EStG-Anwendung auf den erlassenen Teil: **vollständig offen**, Steuerberater vor Unterschrift | — | — |

### Strategische Einordnung

Das Erlass-Angebot des Dienstgebers (2/3 Erlass : 1/3 Rückzahlung, bezogen auf € 15.900) unterstellt, dass die **gesamte** Summe dem Grunde nach rückforderbar wäre und lediglich aus Kulanz teilweise erlassen wird. Nach dem Gate-Ergebnis aus Schritt (2) trifft das **nicht** zu: Der weit überwiegende Teil (€ 12.750, laufende Erhöhung) tendiert bereits **ohne jeden Erlass** zu Ausgang A (nicht rückforderbar). Realistischerweise steht nach heutigem Kenntnisstand allenfalls die Nachzahlungszeile (€ 2.550, ggf. SV-seitig noch geringer) zur Debatte — das vom Dienstgeber verlangte Drittel (€ 5.300) liegt damit bereits **über** dem, was bei konsequenter Anwendung des Gates realistisch geschuldet wäre. Diese Einschätzung ist **vor** jeder Erklärung gegenüber dem Dienstgeber offenzulegen.

---

## (5) Rückzahlungsmodalitäten (`rueckzahlung-modalitaeten`)

### Aufrechnung gegen laufendes Entgelt — nur bis zum Existenzminimum

Bislang ist **kein** Abzug angekündigt oder erfolgt. Sollte der Dienstgeber künftig eine Aufrechnung ankündigen, gilt **§ 293 Abs 3 EO** (Wortlaut): Die Aufrechnung gegen den der Exekution entzogenen Teil ist „nur zulässig zur Einbringung eines Vorschusses, einer im rechtlichen Zusammenhange stehenden Gegenforderung oder einer Schadenersatzforderung, wenn der Schade vorsätzlich zugefügt wurde." Keine der drei Ausnahmen greift hier: kein Vorschuss (s. o.), kein vorsätzlicher Schaden des Mandanten. Ob der **Übergenuss selbst** „im rechtlichen Zusammenhange" steht, ist durch **keine** OGH-Entscheidung geklärt — die Nachbarfälle RIS-Justiz **RS0003964** (Stamm OGH 9 ObA 25/88, 16.03.1988: keine Kompensation der unpfändbaren Urlaubsabfindung mit einer Überzahlung an Krankengeldzuschuss) und **RS0125436** (Stamm OGH 9 ObA 50/09g, 29.10.2009: kein rechtlicher Zusammenhang zwischen Konventionalstrafen-Schadenersatz und Lohnanspruch) zeigen nur, wie **eng** der OGH diesen Begriff auslegt. **Externe Autorität (kein Primärrecht):** WKO, „Aufrechnung mit Entgeltansprüchen" (wko.at/entlohnung/aufrechnung-entgeltanspruechen, Abrufdatum 2026-07-08) listet „bei irrtümlich zu viel bezahltem Entgelt" ausdrücklich **ohne** rechtlichen Zusammenhang — eine Aufrechnung wäre danach nur gegen den **pfändbaren** Teil des laufenden Entgelts zulässig, der Rest bis zum Existenzminimum (§§ 290a/291a EO) bliebe geschützt.

### Anerkenntnis-Falle — hier besonders scharf

**Zentrales Risiko:** Da das Gate **gemischt** ausfällt (Nachzahlungszeile tendenziell Ausgang B, laufende Erhöhung tendenziell Ausgang A), darf das mündliche 2/3-Erlass-Angebot — sollte es schriftlich nachgereicht werden — **nicht vorbehaltlos** unterschrieben werden. Eine vorbehaltlose Unterschrift könnte als **konstitutives Anerkenntnis** (RIS-Justiz **RS0032496**, Stamm OGH 1 Ob 41/61, 08.02.1961, Norm § 1375 ABGB) gewertet werden — Beisatz **T1** (OGH 8 Ob 220/71): „Das konstitutive Anerkenntnis setzt die Absicht des Erklärenden voraus, unabhängig von dem bestehenden Schuldgrund eine neue selbständige Verpflichtung zu schaffen"; Beisatz **T2** (OGH 8 Ob 144/72): es ist ein **Vertrag**, der die übereinstimmende Willenserklärung beider Seiten voraussetzt. Eine solche Unterschrift würde den bereits erarbeiteten günstigen Teil des Gate-Ergebnisses (Ausgang A für die laufende Erhöhung, € 12.750) **nachträglich entwerten**.

**Vorbehaltsformel zwingend:** „ohne Anerkennung einer Rechtspflicht, zur Vermeidung von Nachteilen" — vor jeder Unterschrift, solange das Gate-Ergebnis nicht abschließend dokumentiert ist.

### Verjährung/Verfall

Wie bereits in Schritt (2): 3 Jahre analog § 1486 Z 5 ABGB (**OGH 9 ObA 157/97x**) — bei ~15 Monaten kein aktuelles Thema, aber zu dokumentieren, falls sich die Verhandlung verzögert.

### Beweise sichern

Eigene Abrechnungshistorie, vollständige DG-Aufstellung (€ 15.900, fiktiv), eigene Gegenrechnung (€ 15.300, fiktiv) — die € 600-Differenz **vor** jeder weiteren Erklärung aufklären; ohne diese drei Unterlagen bleibt weder das Gate noch die Rechentabelle aus Schritt (4) belastbar. Schriftliche Fassung des vollständigen Angebots (Betrag, Zeitraum, Brutto/Netto-Angabe, Raten, Vorbehalte) verlangen, bevor über Inhalte weiterverhandelt wird.

---

## (6) Routing / Nächste Schritte (`anschluss-routing`)

| Handlungsbedarf | Stelle | Begründung |
|---|---|---|
| **Schriftliche Fassung des Angebots verlangen** | Dienstgeber | mündliche Zusagen (2/3-Erlass, Ratenmodell) sind im Streitfall nicht beweisbar |
| **Vorbehalt vor jeder Unterschrift** | schriftlich an Dienstgeber | sichert das gemischte Gate-Ergebnis, verhindert konstitutives Anerkenntnis (RS0032496) |
| **Differenz DG-Aufstellung vs. eigene Aufstellung (€ 600, fiktiv) klären** | eigene Gegenrechnung vertiefen | ohne aufgeklärte Differenz ist keine Zahl aus diesem Verfahren belastbar |
| Verbindliche rechtliche Beurteilung, Verhandlungsstrategie | **AK Wien** / Arbeitsrechtsanwalt | keine verbindliche Subsumtion ohne Anwaltsmandat; Teilbarkeit des Gates verhandeln |
| Steuerliche Prüfung des Erlasses, HBGl-Meldemechanik, Aufrollung über Kalenderjahresgrenze | **Steuerberater** / Lohnverrechnung | § 25 EStG-Erlass-Falle vollständig offen; HBGl-Effekt und § 77 EStG-Kalenderjahresgrenze fachkundig klären |

**Kein Kündigungs-/Entlassungsszenario, keine Klage anhängig** → weder `arbeitsrecht-beendigung` noch `zivilprozess-exekution` derzeit aktiv; Beweissicherung und Steuerprüfung sind vorrangig. Auch `arbeitsrecht-vertragsaenderung` derzeit **nicht** aktiv — Ausgang A (Schritt 3) bedeutet, dass keine schlüssige Vertragsänderung vorliegt; relevant erst, wenn der Dienstgeber das Fixum künftig formal per Nachtrag oder Änderungskündigung anpassen will.

---

## Verifizierte Quellen (RIS)

**Normen (alle aus den sechs Skills des Plugins `arbeitsrecht-entgelt`; Permalinks HTTP 200 geprüft):**

- § 1431 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=1431
- § 1437 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=1437
- § 1486 Z 5 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=1486
- § 1479 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=1479
- § 328 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=328
- § 863 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=863
- § 884 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=884
- § 1375 ABGB — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001622&Paragraf=1375
- § 293 Abs 3 EO — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001700&Paragraf=293
- §§ 290a/291a EO — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10001700&Paragraf=290a bzw. …Paragraf=291a
- § 16 Abs 2 EStG — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10004570&Paragraf=16
- § 25 EStG — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10004570&Paragraf=25
- § 77 Abs 3 EStG — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10004570&Paragraf=77
- § 45 Abs 1 ASVG — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10008147&Paragraf=45
- § 44 ASVG — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10008147&Paragraf=44
- § 69 Abs 1 ASVG — https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10008147&Paragraf=69

**Judikatur (Existenz/Permalink über RIS geprüft; Leitsatz vor Verwendung lesen; Arbeitsrecht = 8./9. Senat ObA):**

- Objektiver Maßstab gutgläubiger Verbrauch — RS0033826 (Stamm OGH 4 Ob 42/69, 15.07.1969) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19690715_OGH0002_0040OB00042_6900000_001
- Rückforderungsausschluss bei redlichem Verbrauch, Jud 33 neu — RS0010271 (Stamm OGH Präs 1025/28, 23.04.1929), Beisätze T1 (OGH 5 Ob 33/69), T6 (OGH 4 Ob 36/78), T8 (OGH 4 Ob 108/81), T10 (OGH 4 Ob 101/84) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19290423_OGH0002_000PRA01025_2800000_001
- Abgrenzung Vorschuss — RS0033749 (Stamm OGH 4 Ob 92/72) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19721205_OGH0002_0040OB00092_7200000_001
- Provisionsaconto als Vorschuss — RS0033892 (Stamm OGH 9 ObA 1002/94) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19940316_OGH0002_009OBA01002_9400000_001
- Beweislast direkt (arbeitsrechtsspezifisch) — RS0010182 (Stamm OGH 4 Ob 68/77, 03.05.1977) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19770503_OGH0002_0040OB00068_7700000_001
- Zusicherung wahrt Redlichkeit — OGH 8 ObA 9/16f (27.04.2016, Volltext-verifiziert) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJT_20160427_OGH0002_008OBA00009_16F0000_000
- Beweislast-Synthesebaustein (nicht arbeitsrechtsspezifisch, flankierend) — RS0010185 (Stamm OGH 6 Ob 331/63) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19640212_OGH0002_0060OB00331_6300000_001
- Verjährung — analog 3 Jahre § 1486 Z 5 ABGB — OGH 9 ObA 157/97x (26.11.1997, Volltext-verifizierte Folgeentscheidung, kein eigener RS-Stamm) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJT_19971126_OGH0002_009OBA00157_97X0000_000
- Konkludente Bindung durch wiederholte Erhöhung (enger Tatbestand) — RS0014526 (Stamm OGH 9 ObA 205/89, 13.09.1989) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19890913_OGH0002_009OBA00205_8900000_001
- Empfängerhorizont bei schlüssigem Verhalten — RS0014154 (Stamm OGH 4 Ob 35/79, 08.05.1979) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19790508_OGH0002_0040OB00035_7900000_002
- Schweigen/bloße Entgegennahme kein Erklärungswert — RS0047273 (Stamm OGH 10 Ob 511/95), Beisatz T2 (OGH 9 ObA 182/00f) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19950509_OGH0002_0100OB00511_9500000_001
- Formvorbehalt/konkludentes Abgehen — RS0038673 (Stamm OGH 7 Ob 509/56), Beisatz T1 (OGH 1 Ob 657/37) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19561017_OGH0002_0070OB00509_5600000_002
- Änderungsregime (Kontrastfolie, Verschlechterung) — RS0109380 (Stamm OGH 8 ObA 35/98z, 12.02.1998)
- Aufrechnung/enge Auslegung „im rechtlichen Zusammenhange" — RS0003964 (Stamm OGH 9 ObA 25/88) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19880316_OGH0002_009OBA00025_8800000_001
- dito, Konventionalstrafen-Fall — RS0125436 (Stamm OGH 9 ObA 50/09g) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_20091029_OGH0002_009OBA00050_09G0000_001
- Konstitutives Anerkenntnis — RS0032496 (Stamm OGH 1 Ob 41/61), Beisätze T1 (OGH 8 Ob 220/71), T2 (OGH 8 Ob 144/72) — https://www.ris.bka.gv.at/Dokument.wxe?Abfrage=Justiz&Dokumentnummer=JJR_19610208_OGH0002_0010OB00041_6100000_002

**Externe Autoritäten (kein Primärrecht, Abrufdatum jeweils 2026-07-08):**

- WKO, „Rückforderung irrtümlicher Zahlungen" — https://www.wko.at/entlohnung/rueckforderung-irrtuemlicher-zahlungen (Beweislast, Brutto-Bemessung, Verjährung 3 Jahre)
- WKO, „Aufrechnung mit Entgeltansprüchen" — https://www.wko.at/entlohnung/aufrechnung-entgeltanspruechen (Konnexität/Existenzminimum, 14-Tage-Widerspruchsrecht)
- ÖGK, „Höchstbeitragsgrundlagen" — automatische Rückerstattung übersteigender Beiträge seit dem Beitragsjahr 2019; die konkrete, aktuell geltende monatliche HBGl ist im Einzelfall live zu erheben (hier durch fiktive Werte ersetzt, s. Schritt 4)

Reproduzieren (zur Laufzeit ausführen): `python3 tools/ris_client.py judikatur "gutgläubiger Verbrauch Übergenuss" --gericht OGH`; `python3 tools/ris_client.py norm ABGB 1431`; `python3 tools/ris_client.py aktualitaet ABGB 1437 --seit 1969-07-15`.

> Hinweis: Diese Triage ist Vorbereitung, nicht Entscheidung. Der Anwalt führt das Mandat. Keine deutsche Terminologie verwendet („Entreicherung", „betriebliche Übung" — kein österreichisches Recht).
