# Depot-Rechner – Projektkontext für Claude

Offline-fähige Web-App (PWA) für Sparraten-Rebalancing ETF-Depot. Gehostet über GitHub Pages
aus diesem Repository (Branch `main`, Ordner `/`), auf dem Handy (Google Pixel 7 Pro, Chrome) als App installiert.
Sprache der App und der Kommunikation: **Deutsch**.

## Wichtig: Datenschutz
- Das Repository ist **öffentlich**. Niemals echte Depotwerte, Kontostände, Sparraten oder
  persönliche Daten in Code, Vorbelegungen, Tests oder Commit-Nachrichten schreiben.
- Das Repository muss **öffentlich bleiben**: Mit kostenlosem GitHub-Konto schaltet GitHub Pages bei einem privaten
  Repository ab – die App bekommt dann keine Updates mehr (Dez. 2026 passiert, Version blieb auf altem Stand).
  Prüfen: `gh api repos/JoMaKi2009/Depot --jq '{has_pages,visibility}'` und ob nach dem Push ein Lauf
  „pages build and deployment“ erscheint (`actions/runs`).
- Alle Nutzerdaten liegen nur im `localStorage` des jeweiligen Geräts. Übertragung zwischen
  Geräten nur über Export/Import (JSON). Kein Server, keine externen Requests.

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App: HTML, CSS und JavaScript in einer Datei |
| `html2pdf.bundle.min.js` | html2pdf.js 0.10.1 (MIT), lokal für PDF-Export offline – nicht ändern |
| `sw.js` | Service Worker: Cache-first, Liste `FILES`, Konstante `VERSION`; lädt beim Installieren mit `cache: "reload"` (nie aus dem HTTP-Cache). Die App prüft beim Start und beim Zurückholen aus dem Hintergrund (`visibilitychange`, höchstens 1×/Minute) auf eine neue Version |
| `manifest.webmanifest` | PWA-Manifest (Name, Icons, Farben) |
| `icon-v2-*.png` | App-Icons (Pfeil-Diagramm in Mint auf Grün→Nachtblau-Verlauf) |
| `ANLEITUNG.md` | Anleitung für Nutzer (Hosting, Installation, Datenübernahme) |

## Bei jeder Änderung an der App
1. `VERSION` in `sw.js` hochzählen (Schema `depot-JJJJ-MM-TT-n`), sonst bekommen installierte Apps das Update nicht.
   Die App zeigt dann „Neue Version verfügbar“ → „Aktualisieren“.
2. Neue Dateien in `FILES` in `sw.js` aufnehmen. Geänderte Icons bekommen **neue Dateinamen**,
   damit Chrome/Android das Icon aktualisiert.
3. Gespeicherte Daten bestehender Nutzer müssen weiter funktionieren: Datenstruktur nur mit
   Migration beim Laden ändern (siehe `loadCore()` und die Migrationen direkt danach).
4. Vor dem Commit im Handy-Viewport testen (z. B. Playwright mit `devices["Pixel 7"]`):
   Laden, Offline-Neuladen, alle Reiter durchklicken, PDF-Export, keine `pageerror`.

## Reiter (Tabs)
0. **Info** (`#tab-daten`) – Infokasten, Sicherung (Export/Import, letzte Sicherung), CSV/PDF, „Alle Daten zurücksetzen“
1. **Risikoreich** (`#tab-vorsorge`, Speicherschlüssel `depot-rechner-v1`) – Name frei wählbar – *generisch überarbeitet, fertig*
2. **Risikoarm** (`#tab-safe`) – Konten und ETFs/Fonds – Name frei wählbar – *generisch überarbeitet, fertig*
3. **Übersicht Altersvorsorge** (`#tab-av`) – Verhältnis Reiter 1 / Reiter 2, optionales Rebalancing der Gesamtrate – Name frei wählbar – *generisch überarbeitet, fertig*
4. **Spielgeld ETFs** (`#tab-etfs`) – nur Erfassung, Depots frei festlegbar, Obergrenze – Name frei wählbar – *generisch überarbeitet, fertig*
5. **Spielgeld Aktien** (`#tab-spiel`) – nur Erfassung, Einstand, Obergrenze – Name frei wählbar – *generisch überarbeitet, fertig*
6. **Übersicht Gesamt** (`#tab-gesamt`) – Name frei wählbar – *generisch überarbeitet, fertig*

Reiter 2–6 speichern unter `depot-rechner-extra-v1` (Objekt `X`).

## Fachliche Regeln (nicht ändern ohne Rückfrage)
- Rebalancing **nur über die Sparrate**, niemals Verkauf.
- Toleranzband in Prozentpunkten; innerhalb des Bands Standardaufteilung nach Ziel,
  optional „Feinausgleich“. Außerhalb: Lücken zum Ziel auffüllen (`corrected()`).
- Jeder Baustein bekommt mindestens die Mindestrate (n Bausteine × Mindestrate ≤ Sparrate).
- Mehrere besparte ETFs in einem Baustein: Betrag wird **gleichmäßig** aufgeteilt
  (eine Gewichtung wurde bewusst verworfen – zu unübersichtlich). Gilt ebenso für mehrere
  besparte Positionen einer Art in Reiter 2.
- Reiter 3 (Verhältnis Reiter 1 / Reiter 2): ebenfalls Ziel ± Toleranzband, optional Feinausgleich.
- Baustein ohne besparten ETF (Reiter 1) bzw. ohne besparte Position (Reiter 2) wird **pausiert**: 0 €, keine
  Mindestrate; die übrigen Bausteine teilen die Sparrate im Verhältnis ihrer Ziele (z. B. 20/30 → 40/60), Band/Feinausgleich
  unter ihnen. ⚠️-Hinweis im Fazit (`pauseNote()`). Zählt in der Ist-Verteilung weiter mit. Nichts bespart → Hinweis ohne Rechnung.
  Pausierte Baustein-Karte orange (`.group.paused`) mit „⚠️ Wird nicht bespart – pausiert …“, wird bei jedem Zeichnen aktualisiert.

## Stand Reiter 1 „Risikoreich“ (abgeschlossen)
- Beliebig viele Bausteine (max. 8), Farben aus `PALETTE` rotierend.
- ETF-Felder: **Depot** (Bank) und **Anbieter** (ETF-Anbieter), WKN, Typ (optional: –/Ausschütter/Thesaurierer), Wert, „wird bespart“.
  Altes Feld `anbieter` (war die Bank) wird beim Laden nach `depot` migriert.
- Festgelegtes Ziel `CS.zielRef` (je Baustein-Key) statt fester 50/20/30; Warnung bei Abweichung
  mit „Als neues Ziel festlegen“ / „Auf festgelegtes Ziel zurücksetzen“.
- Neue Nutzer (kein gespeicherter Stand): Vorlagenauswahl (1 ETF / 70-30 / 50-20-30 / Leer),
  neutrale Startwerte (Sparrate leer, Mindestrate 25 €, Band 5).
- Reitername (`CS.tab.t1` Oberzeile, `CS.tab.t2` Name) über ✎ in der Kopfzeile des Reiters;
  wirkt auf Reiterleiste, Fazit, Gesamtübersicht, PDF, CSV.
- **Zielverteilung** (`#coreZiel`, Karte unter der Einleitung, über der Warnkarte) mit ✎/✓ wie Reiter 2
  (`buildCoreZiel()`/`renderCoreZiel()`): Ziel % je Baustein nur dort, vom festgelegten Ziel abweichende Felder orange,
  Bestätigen nur bei 100 %. Warnkarte „Als neues Ziel festlegen / zurücksetzen“ bleibt. Baustein-Karten ohne Ziel.
  **Bausteine werden dort angelegt:** je Zeile Name + Ziel % + ×, „+ Baustein hinzufügen“ (`#czAdd`, max. 8);
  Bestätigen nur mit Namen für alle. Karten in „Bestände (€)“ übernehmen den Namen (kein Namensfeld, kein ×,
  kein „+ Baustein“ mehr unten) – dort nur noch ETFs. Vorlage „Leer“ öffnet die Zielverteilung.
- `CS.zielRef` wird in `loadCore()` aus dem Speicher übernommen (fehlte früher – Ziel ging beim Neuladen verloren).

## Stand Reiter 2 „Risikoarm“ (abgeschlossen)
- Reitername `X.safeTab` (t1/t2) über ✎ wie Reiter 1. Bestehende Daten: „Altersvorsorge / Risikoarm“,
  neue Nutzer: „Sparplan / Sicherheitsbaustein“.
- **Bausteine** `X.sg` (max. 8) mit Name und Ziel %, Bearbeiten-Muster ✎/✓ wie Reiter 1.
  Kein festgelegtes Ziel (`zielRef`) – vorerst bewusst weggelassen.
- **Produkt je Baustein** (`g.typ`, Tabelle `PT`): `tg` Tagesgeld / Konto, `fg` Festgeld, `aetf` Anleihen-ETFs,
  `anl` Anleihen, `sonst` Sonstiges. Auswahl in der Zielverteilung statt Freitext; jedes Produkt nur einmal
  (außer Sonstiges, dann mit eigenem Namen). Name des Bausteins = Produktname (bei Sonstiges frei).
- **Positionen** `pos` je Baustein, Felder je Produkt:
  Tagesgeld: Bank · Kontostand · Zins | Festgeld: Bank · Betrag · Zins · Fällig am (`due`) |
  Anleihen-ETFs: Name · WKN · Wert (kein Zins) | Anleihen: Name · WKN · Wert · Kupon · Fällig am |
  Sonstiges: Name · Anbieter / WKN · Wert · Zins (optional). Dazu jeweils „wird bespart“.
  Bei Tagesgeld/Festgeld steht die Bank in `name`. Verzinst wird jede Position mit Zins > 0, sofern das Produkt
  einen Zins hat (Ø-Zins, Steuer, 12-Monats-Vorschau). Fälligkeit ≤ 90 Tage oder vorbei: ℹ️-Hinweis bei der
  Position und gesammelt unter der Zinsberechnung.
- „Wird bespart“ bei Festgeld und Anleihen standardmäßig **aus** (Einmalanlage) → Baustein wird pausiert.
- Rebalancing je Baustein (`gRebal`/`gStd`/`gMonths`, n-stellig), Toleranzband, Feinausgleich,
  Mindestrate **je Baustein**; Betrag eines Bausteins gleichmäßig auf seine besparten Positionen.
  Warnungen: Zielsumme ≠ 100 %, Baustein ohne besparte Position, Sparrate < n × Mindestrate.
- Neue Nutzer (keine Bausteine): Vorlagenauswahl (Nur Tagesgeld / Tagesgeld + Anleihen-ETFs /
  Tagesgeld + Festgeld + Anleihen-ETFs / Leer). Noch keine Werte: Aufteilung nach Ziel mit ℹ️-Hinweis.
- Migrationen (vor dem ersten Zeichnen der Karten): alte flache Liste `X.safe` + Ziel „Konto %“
  → Bausteine „Konto“ und „ETF / Fonds“ (auch beim Import alter Sicherungen); Feld `art` wird
  entfernt, ehemalige ETF-Positionen ohne Zins; Baustein-Name → Produkt (Konto/Tagesgeld → `tg`, Etf/ETF / Fonds/
  Anleihen-ETF → `aetf`, Festgeld → `fg`, Anleihen → `anl`, sonst `sonst` mit Namen; doppelte → `sonst`);
  bei Tagesgeld/Festgeld wird der bisherige Anbieter (`wkn`) als Bank in `name` übernommen.
- **Zielverteilung** (`#safeZiel`, Karte vor „Bestände (€)“) mit ✎/✓: Ziel % je Baustein **nur dort**
  (`buildSafeZiel()`/`renderSafeZiel()`), Summe live, Bestätigen nur bei 100 %; Hinweis bei Summe ≠ 100 % und bei
  Bausteinen mit 0 %. Baustein-Karten zeigen kein Ziel mehr. In der Vorlagenauswahl ausgeblendet.
  **Bausteine werden dort angelegt** wie Reiter 1: Produkt + Ziel % + ×, „+ Baustein hinzufügen“ (`#szAdd`);
  Karten in „Bestände (€)“ ohne Namensfeld/×/„+ Baustein“ – dort nur Positionen. Vorlage „Leer“ öffnet die Zielverteilung.
- Steuer auf Zinsen fest 26,375 % (nur Info, kein Eingabefeld); Freibetrag `X.safeFrei` (leer = 0).

## Info-Reiter und Zurücksetzen
- Keine Werkzeugleiste mehr; Kopfzeile nur „Depot-Rechner“ + Stand. „Letzte Datenänderung“ im Infokasten.
- Zeitpunkt der letzten Sicherung unter `depot-rechner-lastexport` (Hinweis, wenn nie oder > 30 Tage).
- „Alle Daten zurücksetzen“: Dialog mit „Erst sichern“, dann „LÖSCHEN“ eintippen; löscht alle
  `localStorage`-Schlüssel, die mit `depot-rechner` beginnen.
- Reiter 1, 2, 4, 5: Link „„Name“ zurücksetzen …“ am Ende (nur dieser Reiter, mit Rückfrage);
  ausgeblendet, wenn leer bzw. Vorlagenauswahl, sowie im PDF/Druck. Texte ohne das Wort „Reiter“.
- Reiter Info erscheint nicht im PDF/Druck.

## UI-Konventionen
- Karte mit den erfassten Werten heißt in Reiter 1, 2, 4, 5 einheitlich **„Bestände (€)“**.
  Reihenfolge in Reiter 1, 2, 4, 5: erst „Bestände (€)“, dann die Ist-Verteilung (bewusst so, Ringe nicht nach oben holen;
  Ausnahme Reiter 4: „Ist-Verteilung nach Depot“ steht oben, weil dort die Depots bearbeitet werden).
  Die Ist-Karte heißt in Reiter 1, 2, 3, 5 einheitlich **„Ist-Verteilung“**, in Reiter 4 „Ist-Verteilung nach Depot“ / „… nach ETF“.
- Zielverteilung in Reiter 1/2/3 als **Ring** (`ring()`; SVG braucht feste `width`/`height`, sonst fehlt der Ring im PDF): Segmente mit 2px Lücke, Mitte „x Bausteine“, Legende mit Name + %; kein Toleranzband-Text (steht nur im Sparplan).
  Ist-Verteilung in Reiter 1/2/3 ebenfalls als Ring (Ist %), darunter „Toleranzband ± x pp je Baustein.“ (`ring(..., note)`).
  Verteilung in Reiter 4 ebenfalls als Ring: „Ist-Verteilung nach Depot“ (`#ringDep`, oben im Reiter, nur bei mehr als einem
  Depot) und „Ist-Verteilung nach ETF“ (`#ringEtf`, unten nach den Beständen, Mitte „x ETFs“, Summe je ETF über alle Depots).
  Depots haben eine **eigene Farbpalette** `--d1`…`--d5` (`dcol()`; Magenta, Hellgrün, Anthrazit, Orange, Rot – je für
  hell, dunkel und PDF), die nie mit den ETF-/Baustein-Farben `--c1`…`--c7` (`col()`) übereinstimmt; gilt auch für die
  Depot-Schilder.
  Reiter 6 „Nach Topf“ ebenfalls als Ring (`#ringTopf`, Mitte „x Töpfe“, Legende mit Kurznamen, Tabelle mit vollen Namen).
  Sparrate-Aufteilung (Reiter 3) bleibt Balken (`bar()`).
- Breite Tabellen (`.scroll`): erste Spalte bleibt beim Wischen stehen (sticky, Schatten bei `.more-l`), rechts Verlauf
  (`mask-image`, Klasse `.more-r`), solange noch Spalten folgen; Klassen setzt ein `ResizeObserver`/`scroll`-Handler am Ende
  des Skripts. Im PDF/Druck ohne Verlauf. Ist-Tabellen in Reiter 1/2/3: Spalte **Status** direkt nach dem Namen.
- Bearbeiten-Muster: Ansicht mit ✎ → Felder → ✓ oder Enter bestätigt.
- Hinweis-Farben einheitlich: grün ✅ = in Ordnung, orange ⚠️ = Handlungsbedarf, blau ℹ️ = Info
  (Klassen `.card.st-ok/.st-warn/.st-info`, `.stbox.ok/.warn/.info`).
- Mobil zuerst: Eingabefelder ≥ 16 px (kein iOS-Zoom), `inputmode="decimal"`, Reiterleiste sticky.
- Export auf dem Handy über das Teilen-Menü (`deliver()`), sonst Download.

## Arbeitsweise mit der Nutzerin / dem Nutzer
- Erst **Vorschläge** machen (was ist fest eingebaut, wie generischer), dann nach Freigabe
  **Schritt für Schritt** umsetzen.
- **Vor jeder Änderung fragen**: nichts umsetzen oder committen ohne ausdrückliche Freigabe.
- **„commit“ heißt: committen und pushen** – auf den Arbeitszweig und nach `main` (damit die App das Update bekommt).
- Nach jedem Schritt: kurze Rückmeldung mit Screenshot (Handy-Viewport) und Ankündigung des nächsten Schritts.
- Nach dem Push daran erinnern, in der App „Aktualisieren“ zu tippen.
- **Antworten kurz**: aufs Wesentliche beschränken, stichwortartig.

## Stand Reiter 3 „Übersicht“ (abgeschlossen)
- **A (fertig):** Alle Texte nutzen die aktuellen Namen aus Reiter 1/2 (`coreShort()`/`safeShort()`) statt
  „risikoreich/risikoarm“; Einleitung nennt die eingestellten Zielwerte statt fest 60/40 – 70/30.
- **B (fertig):** Reitername `X.avTab` (t1/t2) über ✎ (`avName()`/`avShort()`/`avLink()`). Bestehende Daten
  (`X.mixZiel` gespeichert): „Übersicht / Altersvorsorge“, neue Nutzer: „Übersicht / Sparpläne“.
  Wirkt auf Reiterleiste, PDF, Kennzahl, Fazit, Links in Reiter 1/2 und „Anteil …“ in Reiter 6.
- **C (fertig):** Ziel ± Toleranzband wie Reiter 1/2: `X.mixZiel` (% für Reiter 1, Rest Reiter 2; `null` = noch
  nicht festgelegt → ℹ️-Hinweis, kein Vorschlag), `X.mixBand` (± pp, Standard 5), `X.mixFine` (Feinausgleich).
  Im Band Aufteilung nach Ziel (`gStd`), außerhalb oder mit Feinausgleich Lücken zum Ziel füllen (`gRebal`).
  Migration: altes `mixZiel`/`mixMax` → Mitte ± halbe Breite (60/70 → 65 ± 5), `mixMax` wird gelöscht.
  Neue Nutzer: Ziel leer, Band 5. (Früher: Korridor nur vom Ziel nach oben – mit Nutzerin/Nutzer geändert.)
- **Feinschliff (fertig):** Kein Statuskasten mehr unter „Ist-Verteilung“ – Aussage zum Vermögen steht im Fazit unten
  (wie Reiter 1/2). Feld „Mindestrate risikoarm“ (`X.avMinArm`) entfernt und beim Laden gelöscht; es gelten die
  Mindestraten aus Reiter 1/2. Text unter „Sparrate – Aufteilung“ wie Reiter 1/2 (Standardaufteilung / Zurück im
  Band nach … / Auf Ziel nach …). Begriff einheitlich „Band“ statt „Korridor“.
  Ist-Verteilung mit Spalte „Status“ (✅ im Band / ⚠️ außerhalb) wie Reiter 1/2; Feinausgleich-Checkbox immer sichtbar.
- **Zielverteilung + Mindestrate (fertig):** Karte „Zielverteilung“ (`#avZiel`, unter den Kennzahlen) mit ✎/✓:
  Balken + Toleranzband-Text; Bearbeiten nur Anteil Reiter 1 (`mixZiel`), Rest automatisch. Ohne Ziel sofort offen.
  Sparplan: Sparrate gesamt, **Mindestrate je Baustein** `X.avMin` (Start 0 €; zählt **nur für den Vorschlag**,
  Mindestraten aus Reiter 1/2 werden hier nicht berücksichtigt), Toleranzband, Feinausgleich.
- **D (fertig):** Noch keine Werte und Sparraten in Reiter 1/2 → Klasse `#tab-av.leer` blendet Kennzahlen,
  Ist-Verteilung und Sparrate-Aufteilung (`.av-hide`) aus; Fazit zeigt ℹ️-Hinweis mit Links zu Reiter 1/2.

## Stand Reiter 4 „Spielgeld ETFs“ (abgeschlossen)
- Nur Erfassung, kein Rebalancing. ETFs `X.etfs` mit Name, Anbieter (`anbieter`), WKN, Typ (`typ`: –/Ausschütter/
  Thesaurierer wie Reiter 1, `typLabel()`) – alle über ✎/✓ in `headItem()` –, Wert je Depot `e.w` (`{depotId: €}`) und
  **einer** Sparrate je ETF `e.rate` (nicht je Depot). Summe je ETF `eSum(e)`. Tabelle „Verteilung“ zeigt unter dem
  Namen „WKN · Anbieter · Typ“ (`etfLabel()`). Bestehende ETFs ohne Anbieter/Typ werden beim Laden auf "" gesetzt
  (sonst stand „undefined“ in der Ansicht).
- **„wird bespart“** `e.spar` je ETF (wie Reiter 1): Feld „Sparrate (€/Monat)“ nur bei Häkchen; neue ETFs ohne Häkchen.
  Gezählt wird nur `eRate(e)` (= `e.rate`, wenn `e.spar`) – Sparplan, Reiter 6, CSV. Häkchen aus: Betrag bleibt
  gespeichert, zählt aber nicht. Migration: `spar` fehlt → `true`, wenn `rate` > 0.
- Aufbau: Kopfzeile → **„Ist-Verteilung nach Depot“** (`#etfDep`, oben) → „Bestände (€)“ → **„Ist-Verteilung nach ETF“**
  (`#etfVert`: ETF-Ring, Tabelle ohne Sparraten-Spalten; nur sichtbar, wenn ETFs erfasst sind) →
  **„Sparplan“** (`#etfPlan`: „Sparrate gesamt: x € / Monat · y € / Jahr“, Tabelle ETF | € / Monat | € / Jahr | Anteil
  nur mit besparten ETFs, **kein Ring** – so gewünscht; ℹ️-Hinweis bei Häkchen ohne Betrag; ohne Sparrate ausgeblendet) →
  **„Obergrenze“** (`#etfCap`, ganz am Ende: Grenzwert `X.capEtf` und Hinweis `#capnoteEtf`; nur mit ETFs) → Zurücksetzen-Link.
- **Depots** `X.etfDepots` (`[{id, name}]`, max. 5) werden über ✎ der Karte „Ist-Verteilung nach Depot“ bearbeitet
  (✎/✓ wie Zielverteilung, `buildEtfDep()`/`renderEtfDep()`): anlegen, umbenennen, entfernen (mit Rückfrage, wenn dort
  Werte stehen – die werden gelöscht); jedes Depot braucht einen Namen. Ansicht: Depot-Ring (`#ringDep`) bei mehr als
  einem Depot mit Werten, sonst Depot-Schilder (`#etfDepChips`) mit Hinweis. Bei nur einem Depot keine Depot-Spalten, nur „Wert“.
- Migration: alte Felder `comd`/`scal` → Depots „comdirect“ (`dA`) und „Scalable“ (`dB`), nur bei gespeicherten Daten.
  Neue Nutzer: ein Depot „Depot“, keine ETFs (keine Platzhalter mehr); Karte „Ist-Verteilung nach ETF“ (`#etfVert`) erst mit ETFs.
- Reitername `X.etfTab` (t1/t2, Start „Spielgeld / ETFs“) über ✎ (`eTabName()`/`eTabShort()`/`renderEtfName()`);
  wirkt auf Reiterleiste, PDF, Zurücksetzen-Link, Grenzwert-Hinweis, CSV und Reiter 6 (Topf, Sparplan).
- CSV wie Reiter 1: eine Zeile je ETF und Depot mit Wert, Position „Name – Anbieter – Depot …“, Art = Typ,
  Sparrate in der ersten Zeile des ETFs.
- Zahlenformat: `z0()` setzt Werte, die beim Anzeigen auf 0 gerundet würden, auf 0 (kein „-0 €“ / „-0,00“ / „+0 €“).

## Stand Reiter 5 „Spielgeld Aktien“ (abgeschlossen)
- Nur Erfassung: Aktien `X.stocks` mit Name, WKN (✎/✓ in `headItem()`), Wert, Stück, Kaufkurs → Einstand, G/V.
  Kein Depot, keine Sparrate je Aktie (bewusst weggelassen).
- Reitername `X.stockTab` (t1/t2, Start „Spielgeld / Aktien“) über ✎ (`sTabName()`/`sTabShort()`/`renderStockName()`,
  IDs `#stockHead`, `#akh1/#akh2`, `#akhEdit/#akhOk`); wirkt auf Reiterleiste, PDF, Zurücksetzen-Link,
  Grenzwert-Hinweis, CSV und Reiter 6 (Topf).
- Neue Nutzer starten leer („Noch keine Aktien erfasst“) – früher Platzhalter „Aktie 1/2“.
- Aufbau: Kopfzeile → „Bestände (€)“ → **„Ist-Verteilung“** (`#stockVert`: Ring `#ringStock`, Mitte „x Aktien“, Tabelle)
  → **„Obergrenze“** (`#stockCap`: `X.cap`, `#capnote`) → Zurücksetzen-Link. Verteilung/Obergrenze nur mit Aktien.

## Stand Reiter 6 „Übersicht Gesamt“ (abgeschlossen)
- **A (fertig):** Kennzahl „Anteil …“ (Reiter 4 + 5) über `spielLabel()`: gleiche Oberzeile in Reiter 4/5 → diese
  („Anteil Spielgeld“), sonst beide Namen („Anteil Trading ETFs + Zocken Aktien“).
- **B (fertig):** Reitername `X.gesTab` (t1/t2, Start „Übersicht / Gesamt“) über ✎ (`gesName()`/`gesShort()`/`renderGesName()`,
  IDs `#gesHead`, `#gh1/#gh2`, `#ghEdit/#ghOk`, `#navGes`, `#pdfGes`); wirkt auf Reiterleiste und PDF.
- **C (fertig):** Noch keine Werte und Sparraten → Klasse `#tab-gesamt.leer` blendet `.ges-hide` aus; ℹ️-Hinweis
  (`#gesLeer`) mit Links zu Reiter 1, 2, 4, 5.
- **D (fertig):** Töpfe ohne Wert fehlen in „Nach Topf“, Sparpläne ohne Rate in „Monatliche Sparraten“;
  gibt es nirgends Sparraten, ist die ganze Karte `#rateCard` ausgeblendet.
- **E (fertig):** Fazit-Karte `#gesFazitCard`/`#gesFazit` am Ende: Obergrenzen aus Reiter 4/5 (`X.capEtf`, `X.cap`)
  je Zeile ✅/⚠️, ⚠️ zuerst (Karte wird nach erstem Zeichen eingefärbt); ohne gesetzte Grenze ausgeblendet.
- **Ring (fertig):** „Nach Topf“ als Ring `#ringTopf` statt Balken (Kurznamen `coreShort()`/`safeShort()`/
  `eTabShort()`/`sTabShort()` in der Legende); Töpfe ohne Wert fehlen.
- **F (fertig):** `#rateNote` unter „Monatliche Sparraten“: ℹ️ Reiter 5 hat keine Sparrate (nur wenn Aktien erfasst).

## Nächster Schritt (To-do für die nächsten Sitzungen)
Alle Reiter generisch überarbeitet. Offen:
1. **Reiter 1:** Tabelle „Übersicht Einzel-ETFs“ (`#coreEtfTable`) – Spalte „Bespart“ nach vorne (direkt nach der ersten Spalte),
   wie Status in den Ist-Tabellen.
2. **Reiter 2:** Karte „Übersicht Einzelpositionen“ – Balken `#barSafe` entfernen; Spalte „bespart“ in `#safeTable` nach vorne.
3. **Reiter 4:** Tabelle unter „Ist-Verteilung nach ETF“ (`#xetfTable`) um den Bespar-Status ergänzen (`e.spar`, wie Reiter 1),
   ebenfalls vorne.
