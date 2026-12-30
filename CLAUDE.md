# CLAUDE.md – Website Heinz Personnel Solutions

Diese Datei liest Claude (Claude Code und Cowork) bei jeder Arbeit an diesem Repo zuerst.
Sie ist die verbindliche Arbeitsgrundlage. Bei Widersprüchen gilt: Anweisung von Ivo im Chat > diese Datei > alles andere.

## 1. Projekt in Kürze

- Website: https://pflegekraftvermittlung.com (GitHub Pages, Domain über `CNAME`). **Hauptadresse ist OHNE www**:
  www leitet auf die Adresse ohne www weiter. Canonical, hreflang, Sitemap, og:url und JSON-LD daher immer
  `https://pflegekraftvermittlung.com/...`, nie mit www (sonst meldet Google "Seite mit Weiterleitung").
  `wechsel.html` ist bewusst `noindex` und steht deshalb nicht in der Sitemap.
- Inhaber / Ansprechpartner: Ivo Straßenburg (Geschäftsführung), nicht technisch, braucht klare Schritt-für-Schritt-Anleitungen
- Technik: statisches HTML, kein Build-Schritt. Jede Seite ist eine eigenständige Datei mit eigenem `<style>`-Block im `<head>`. Kein externes Stylesheet, kein Framework.
- Alles, was auf `main` gepusht wird, geht automatisch live.

## 2. Arbeitsweise (wer macht was)

1. **Konzept, Texte, Recherche:** Ivo stimmt Änderungen mit Claude in Cowork ab.
2. **Umsetzung:** Cowork bearbeitet die Dateien direkt in diesem lokalen Ordner
   (`~/Documents/GitHub/Homepage`) und führt die Pflicht-Checks aus Abschnitt 6 aus.
3. **Veröffentlichen:** Ivo öffnet GitHub Desktop, prüft die geänderten Dateien, schreibt eine kurze
   Beschreibung, klickt **Commit to main** und dann **Push origin**.
4. **Kleine Änderungen über Claude Code im Browser** sind möglich. Danach muss Ivo in GitHub Desktop
   **Fetch origin / Pull** klicken, bevor Cowork wieder lokal arbeitet. Sonst entstehen Konflikte.

Hinweis für Cowork: Im Sandbox-Container **keine git-Befehle** ausführen (auch nicht `git status`).
Die Sandbox kann `.git/index.lock` anlegen, aber nicht löschen, das blockiert GitHub Desktop.
Für Vergleiche `diff` verwenden. Commit und Push macht immer Ivo.

## 3. Markenregeln (verbindlich, keine Ausnahmen)

- **Keine Gedankenstriche:** weder `—` noch `–`, nirgends. Satz neu bauen (Punkt, Komma, Doppelpunkt),
  Zahlenspannen mit "bis" ("3 bis 6 Monate"), Titel-Trenner `|`.
- **Firmenname im Text immer "Heinz"**, niemals "HPS". Juristisch voll: "Heinz Personnel Solutions GmbH".
- **Sie-Anrede** auf Deutsch. Ton: ehrlich, menschlich, anpackend, direkt, warm. Kein Agentur-Deutsch,
  keine Buzzwords (ganzheitlich, auf Augenhöhe, maßgeschneidert, Synergien), keine Kampf-Rhetorik.
- **Positive Direktaussagen statt Verneinung.** Kontrastformel "Kein X. Nur Y." höchstens 1 bis 2 Mal pro Seite.
- **Beweis statt Behauptung:** Jede Qualitätsaussage braucht Zahl, Siegel oder konkreten Prozessschritt.
  Fehlende Fakten nie erfinden, sondern Ivo fragen.
- **CTA-Texte:** "Rufen Sie durch." (eher Arbeitgeber) und "Kennenlernen." (eher Fachkräfte/allgemein).
  Englisch: "Call us directly." / "Let's talk.". "Sprechen wir." nicht mehr verwenden.
- **"Digital"** nie als alleinstehendes Wort, immer mit Nutzen (Tempo, Transparenz).
- Buttons nie in derselben Farbe wie ihr Hintergrund. Kein Flieder-Ton.
- **Nebeneinanderliegende Blöcke schließen immer bündig ab** (gleiche Höhe, gleiche Ober- und Unterkante).
  Bei Grids `align-items:stretch`, nie `start`. Gleich gemeinte Buttons haben gleiche Größe und Abmaße.
- **Neben breiten CTA-Buttons stehen NIEMALS Textlinks.** Zusätzliche Links (z. B. "Passt die Pflege zu mir?",
  "So läuft es ab") gehören immer in eine eigene Zeile darunter (`.hero-paths`), nie in dieselbe Zeile wie der Button
  (`.hero-actions`, `.cta-actions`, `.cta-row` enthalten nur Buttons).
- **Ruhige Typografie, wenig Wechsel:** Anton in Großbuchstaben nur für Überschriften. Alles andere Inter:
  Fließtext normal, Buttons und Formular-Beschriftungen halbfett, in normaler Schreibweise (keine Großbuchstaben,
  kein Sperrsatz). Über einer Kasten-Überschrift keine zusätzliche kleine Großbuchstaben-Zeile, die dasselbe sagt.
  Links im Text normal unterstrichen, nicht fett.
- **Keine Kicker-Zeilen** (kleine gesperrte Großbuchstaben) über Überschriften (Entscheidung Ivo, 30.12.2026). Nur wenn eine
  Zeile echte Information trägt (z. B. Referenz, Garantie, Report), bleibt sie, in normaler Schreibweise.
- **Niemals Schwarz auf Blau**, auch nicht im Hover-Zustand: keine schwarze Schrift, kein schwarzer Rahmen und
  kein schwarzer Button auf blauen Flächen. Auf Blau gilt: weißer Button mit dunkelblauer Schrift, Hover
  transparent mit weißer Schrift und weißem Rahmen (oder umgekehrt). Bei jeder Änderung auch `:hover` prüfen.

## 4. Feste Fakten (nur diese Zahlen verwenden)

- Heinz Personnel Solutions GmbH, Am Eichenhain 32, 13465 Berlin · info@hpstalent.de
- Geschäftsführung: Ivo Straßenburg · Team: Sören Heinz (Key Account & Vertrieb), Tabeia Antonio (Integrationsmanagerin), Tanja Grabow (Fachkräftebetreuung), Madlen Röder (Integrationsmanagerin Süddeutschland, seit 07.12.2026 auf der Teamseite)
- 30 Jahre Erfahrung im Gesundheitswesen, seit 2018 internationale Vermittlung
- 400+ vermittelte Pflegefachkräfte · 92 % bleiben länger als 3 Jahre · 98 % erfolgreiche Berufsanerkennungen
- RAL-Gütezeichen "Faire Anwerbung Pflege" (vergeben durch GAPA) · Mitglied im bvifg
- Garantie: 18 Monate (neue Suche ohne Zusatzkosten bei Eigenkündigung) · Zahlung 50/50 (nach Vermittlung / nach Start)
- Triple-Win, Employer-pays-Prinzip: Fachkräfte und Auszubildende zahlen nichts, keine Rückzahlungsklauseln
- Fachkräfte überwiegend aus den Philippinen und Indien
- **Auszubildende** in vielen Ausbildungsberufen, auf der Seite immer nur als Beispiele genannt: Pflege, Handwerk
  (z. B. Zimmerei), Logistik, Büro (Entscheidung Ivo, 13.10.2026). Andere Berufe nie ausschließen, "in vielen Berufen" beibehalten. aus Asien, Deutsch B2, Wohnungssuche bei Bedarf,
  ca. 3 bis 6 Monate von Auswahl bis Ausbildungsstart, gleiche Garantie und Konditionen.
  Für Bewerber:innen empfiehlt Heinz 12 Jahre Schule (Empfehlung, keine Pflicht; gesetzlich gilt für die Pflege
  10 Jahre Schule nach § 11 PflBG, für duale Ausbildungen entscheidet der Betrieb). Deutschkurs bis B2 organisiert Heinz, kostenfrei.
  Wichtig: Das RAL-Gütezeichen gilt nur für die Anwerbung von Pflegefachkräften. Auf Azubi-Seiten (`ausbildung`,
  `ausbildung-bewerbung`, Azubi-Blogartikel) KEIN Siegel, kein Badge, keine RAL/GAPA-Logos und kein Siegelbezug im Text.
  Erlaubt ist nur die Selbstverpflichtung ohne Siegel: "Für Auszubildende gelten bei uns dieselben Grundsätze wie bei unseren
  Pflegefachkräften: keine Kosten für die Auszubildenden, keine Rückzahlungsklauseln, transparente Verträge und persönliche Begleitung."
  Auf Azubi-Seiten und Azubi-Artikeln (`ausbildung*`, `blog-post-11`, `blog-post-12`) steht im JSON-LD der Firma kein `hasCredential`
  und keine Siegelaussage in der description. Laut Entwurf (KDA, Anforderungskatalog 4.0)
  wird das Gütezeichen ab 1.1.2027 auf Ausbildungssuchende ausgeweitet, aber erst nach bestandener Prüfung nutzbar.
  Die 92 % gelten für Fachkräfte, nie im Azubi-Kontext nennen.
- **MTA / Medizinische Technologen (seit 18.11.2026, `mta(-en).html`):** aus Indien und von den Philippinen, Schwerpunkt Labor (MTL) und
  Radiologie (MTR). Laut Ivos Briefing: ca. 5 bis 7 Monate vom ersten Interview bis zum Start, Deutsch B2 vor der Einreise.
  Wie bei Physiotherapie: KEIN RAL-Gütezeichen und keine Pflege-Kennzahlen (92 %, 400+, 98 %) als MTA-Leistung, nur mit dem Hinweis,
  dass sie aus der Pflege stammen. Erlaubt ist der Grundsätze-Satz ("dieselben Grundsätze wie bei unseren Pflegefachkräften ...").
  Zahlung 50/50 und Garantie wie oben (nicht die abweichenden Formulierungen aus dem Briefing). Keine Telefonnummer auf diesen Seiten.
- **Hotellerie und Gastronomie (seit 30.11.2026, `azubis-hotellerie-gastronomie(-en).html`):** eigene Azubi-Seite, DE für Betriebe,
  EN für Bewerber:innen. Berufe als Beispiele: Köchin/Koch, Hotelfachleute, Fachleute für Restaurants und Veranstaltungsgastronomie,
  Fachkraft für Gastronomie. Herkunft: Asien, zum Beispiel Indien und Philippinen. **Vietnam NICHT nennen** (Entscheidung Ivo, 30.11.2026).
  Es gelten alle Azubi-Regeln oben (B2, 3 bis 6 Monate, kein Siegel, keine 92 %). Keine Telefonnummer und keine Kontaktadressen aus dem
  Drive-Briefing (heinz-personal.de o. Ä. sind falsch). "Jetzt bewerben" auf der EN-Seite geht wie auf `ausbildung-bewerbung` an recruiting@hpstalent.de.
- **Physiotherapie (Stand 30.11.2026):** nur Philippinen, ca. 6 Monate bis zur Einreise mit A2, B2 für die Berufserlaubnis, Einsatz vor der
  Erlaubnis nur "im Einzelfall". Kein RAL-Gütezeichen, keine Pflege-Kennzahlen als Physio-Leistung, **kein Preismodell / keine 50/50 auf
  Physio-Seiten** (Entscheidung Ivo). Keine "WHO-Richtlinien", "100 % Ethik", "0 % Risiko". Seiten sind seit 30.11.2026 indexierbar.
- **Offizielle Schreibweise:** Gütezeichen „Faire Anwerbung Pflege Deutschland" (auch auf Englisch, nie übersetzen).
- Kunden (Auswahl): Sana Kliniken, Diakonie, Helios, AWO, DRK, Main-Kinzig-Kliniken
- Partner: Lingoda, Ankaadia, Akademie der Gesundheit Berlin/Brandenburg, GAPA

## 5. Aufbau der Website

- **Sprachpaare:** Jede Seite gibt es auf Deutsch (`seite.html`) und Englisch (`seite-en.html`).
  Ausnahmen (nur DE): `wechsel.html`, `pflegefachkraefte-berlin-brandenburg.html` (hat hreflang de und x-default auf sich selbst).
  Inhaltliche Änderungen immer in **beiden** Sprachen.
- **Hauptseiten:** `index`, `fuer-einrichtungen` (Für Arbeitgeber), `ausbildung` (Ausbildung für Betriebe),
  `physiotherapie` (DE für Einrichtungen, EN für Fachkräfte), `mta` (DE für Einrichtungen, EN für Fachkräfte),
  `azubis-hotellerie-gastronomie` (DE für Betriebe, EN für Bewerber:innen), `fuer-fachkraefte`, `ueber-uns`, `blog` + `blog-post-1` bis `blog-post-15` + `physiotherapeuten-aus-dem-ausland`, `soziale-verantwortung-faire-anwerbung`, `scholarship-pflegestudierende-philippinen`, `faq`, `downloads`, `presse`,
  `kontakt`, `impressum`, `datenschutz`, `beschwerdeformular`.
- **Navigation** steht in **jeder** HTML-Datei dreimal: `.nav-links` (Desktop), `.mobile-nav` und im Footer.
  Footer (5 Spalten, gleiche Gliederung wie oben): Logo + Kontakt · Arbeitgeber · Zukunftskräfte (inkl. "Stelle wechseln")
  · Heinz (Über uns, Hintergründe, FAQ, Downloads, Presse) · Rechtliches (inkl. Cookie-Einstellungen).
  Neue Menüpunkte in allen Dateien ergänzen. Aktive Seite bekommt `class="is-active"`.
  Oben genau 4 Punkte: **Arbeitgeber ▾** · **Zukunftskräfte ▾** · Team · **Hintergründe ▾** (EN: Employers ▾ · Talent ▾ · Team · Insights ▾).
  Hintergründe ist ebenfalls ein Aufklappmenü `.nav-drop` mit "Blog" (`blog`) und "Soziale Verantwortung" (`soziale-verantwortung-faire-anwerbung`, eine eigene Seite, kein Blogartikel; Entscheidung Ivo, 17.11.2026). Im Footer stehen beide Links in der Spalte "Heinz".
  Beide sind Aufklappmenüs `.nav-drop` mit je "Pflegefachkräfte" und "Auszubildende":
  Arbeitgeber → `fuer-einrichtungen` / `ausbildung` / `azubis-hotellerie-gastronomie` ("Hotellerie & Gastronomie", seit 30.11.2026) / `physiotherapie` / `mta` (Entscheidung Ivo, 18.11.2026: Physiotherapeuten
  und MTA gehören zu Arbeitgeber); Zukunftskräfte (`data-nav="talent"`) → `fuer-fachkraefte` / `ausbildung-bewerbung`
  (Bewerberseite für Auszubildende) / `physiotherapie` (bleibt zusätzlich dort). EN: Employers zeigt Hospitality trainees, Physio und MTA mit Hinweis
  "in German" auf die DE-Seiten, Talent zeigt `azubis-hotellerie-gastronomie-en` (Hospitality training), `physiotherapie-en` und `mta-en` (Seiten für Fachkräfte). Gleiche Gliederung im Footer und mobil. Aktueller Unterpunkt `class="is-current"`.
  "Zukunftskräfte" ist das eigene Heinz-Wort für Bewerber:innen (statt "Talente"), nur als Oberbegriff, nie als Unterpunkt.
  Mobil: Gruppen `.mobile-group` mit je zwei `.mobile-sub`-Links. Alles bleibt auf pflegekraftvermittlung.com
  (Entscheidung Ivo, Oktober 2026: keine eigene Domain/Seite für Ausbildung).
- **Bilder** liegen in `images/`. Die Bild- und `.py`-Dateien im Hauptordner sind Altbestand: nicht löschen,
  ohne Ivo zu fragen, aber auch nicht für neue Seiten verwenden.
- **Kopf jeder Seite** (Reihenfolge beibehalten):
  1. `<script src="js/cookie-consent.js"></script>` direkt nach `<head>`
  2. Meta charset/viewport, Content-Security-Policy, google-site-verification
  3. title, description, canonical, hreflang (de/en/x-default), Open Graph, Twitter
  4. Google Fonts (Anton, Inter), `<style>`
  5. JSON-LD: EmploymentAgency (`@id …/#organization`), BreadcrumbList, je nach Seite Article / FAQPage / Service
- **Einwilligungsbanner** (`js/cookie-consent.js`): erste Ebene "Alle akzeptieren" und "Nur notwendige Cookies"
  gleich groß und gleich gestaltet, dazu "Einstellungen". Kategorien: Notwendig (nur die Auswahl selbst in localStorage
  `heinz_consent`, 12 Monate), Statistik (Google Analytics 4, Mess-ID G-PB43PKLVEL, ohne Google Signals) und
  Marketing (Google Ads Conversion-Tracking). Checkboxen nie vorausgewählt. Neue Zwecke = `VERSION` erhöhen (erneute Abfrage).
  Google Consent Mode v2 Basis-Modus, `ad_personalization` immer `denied` (kein Remarketing).
  "Cookie-Einstellungen" im Footer jeder Seite (`data-cookie-settings`) und als Button unten links.
  Banner-Text und Datenschutzerklärung Ziffer 6 müssen immer zusammenpassen.
- **Google Ads (AW-18457911738) und Google Analytics (G-PB43PKLVEL)** werden ausschließlich über `js/cookie-consent.js` nach Einwilligung geladen.
  Das Google-Tag nie direkt in eine Seite einbauen. Neue externe Skripte brauchen eine CSP-Anpassung und
  eine Prüfung, ob die Datenschutzerklärung sie abdeckt.
- **Firmenadresse (Entscheidung Ivo, 17.11.2026):** Straße und PLZ stehen nur in Impressum, AGB und (als Pflichtangabe) Datenschutzerklärung.
  Sonst nirgends: nicht im sichtbaren Text, nicht in `llms.txt`, nicht in Blogartikeln. Im JSON-LD (`address`) nur `addressLocality` "Berlin"
  und `addressCountry` "DE", kein `streetAddress`, kein `postalCode`. Im Text höchstens "Berlin" nennen.
- **Telefon:** Nummer nur auf `fuer-einrichtungen`, `ausbildung`, `pflegefachkraefte-berlin-brandenburg` und `kontakt`
  (jeweils DE/EN), nie in Header, Footer, Fachkräfte-Seiten, Blog, JSON-LD oder `llms.txt`. Sie steht nie im Klartext im Code:
  Baustein `.phone-box` mit Button `data-phone-reveal`, die Nummer liegt verschlüsselt in `js/phone.js` (Liste `D`).
  Auf der Website steht die Telekom-030-Festnetznummer (dauerhaft). Das Umleitungsziel wird bei der Telekom geändert,
  nicht auf der Website. Nummer ändern: nur `js/phone.js` neu verschlüsseln.
  Telefonzeiten auf der Seite: Mo bis Fr, 9 bis 17 Uhr.
- **Formulare:** Formspree. Kontakt `xwvgzjkz`, Beschwerde `xqerjoee`.
- **Conversion-Tracking** (`js/conversions.js`, eingebunden auf `kontakt` und `kontakt-en`): meldet nur mit
  Marketing-Einwilligung zwei Google-Ads-Conversions: "Kontaktformular gesendet" (`AW-18457911738/usTaCLPe1JYdELrDteFE`,
  primär) nach erfolgreichem Absenden und "Terminbuchung geklickt" (`AW-18457911738/EH2oCLbe1JYdELrDteFE`, sekundär)
  beim Klick auf den Google-Kalender-Link. Formulare mit `data-conversion="lead"` werden per fetch an Formspree
  geschickt (deshalb `https://formspree.io` in `connect-src` der CSP), danach erscheint `.form-success`.
  Fällt fetch aus, wird klassisch abgeschickt. Neues Lead-Formular: `data-conversion="lead"`, Skript einbinden, CSP prüfen.
- **Bewerbung Fachkräfte:** Ankaadia-Link auf `fuer-fachkraefte.html`.
- **Neue Seite?** Dann zusätzlich: Eintrag in `sitemap.xml` (mit hreflang), Eintrag in `llms.txt`,
  Menü/Footer-Links prüfen, Blogkarte in `blog.html`/`blog-en.html` bei Artikeln.
- **Google-Ads-Zielseiten (seit 22.12.2026):** `fuer-einrichtungen`, `physiotherapie`, `ausbildung`, `ueber-uns` und `faq` (DE/EN) haben dieselbe
  Hero-Bildwand wie die Startseite (`.ank-wall`, Bilder in `images/hero-wand/`). Änderungen an der Bildwand immer auf `index` und diesen Seiten machen.
  Aktive Ads-Keywords stehen in Titel, kleiner Zeile über der H1 und im Text weiter unten. Die Hero-Überschriften und Hero-Texte bleiben in Heinz-Sprache,
  nie auf Keywords umschreiben (Entscheidung Ivo, 22.12.2026). Pausierte Keywords nicht verwenden
  (Stand 22.12.2026: Kfz-Mechatroniker, "Physiotherapeuten finden", "Physiotherapeuten Praxis finden", "Pflegefachkräfte Altenpflege vermitteln").
  Sprungziele für Anzeigen: `fuer-einrichtungen.html#krankenhaus`, `#pflegeheim`, `#herkunft`, `#ral-guetezeichen`.

## 6. Pflicht-Checks vor jedem Push

```bash
# 1. HTML parsebar
python3 -c "import glob,lxml.html as l; [l.fromstring(open(f,encoding='utf-8').read()) for f in glob.glob('*.html')]; print('HTML ok')"
# 2. Sitemap gültig
python3 -c "import lxml.etree as e; e.parse('sitemap.xml'); print('Sitemap ok')"
# 3. Keine Gedankenstriche, kein HPS im sichtbaren Text
grep -l -- "—\|–" *.html llms.txt || echo "Keine Gedankenstriche"
python3 -c "import glob,re; print([f for f in glob.glob('*.html') if re.search(r'\bHPS\b', re.sub(r'<[^>]+>','',open(f,encoding='utf-8').read()))] or 'Kein HPS')"
# 4. Jede DE-Seite hat ihr EN-Gegenstück (außer den DE-only-Seiten)
```

Zusätzlich: geänderte Seiten am Handy und am Desktop ansehen, Umlaute korrekt (ä ö ü ß, nie ae/oe/ue).

## 7. Offene Punkte

- **Downloads:** Die PDFs liegen seit 13.10.2026 in `downloads/` (Dateinamen ohne "HPS") und sind auf `downloads(-en)` verlinkt.
  Neue Fassung einer Datei: unter demselben Namen ersetzen, dann bleiben alle Links gültig.
- Blogartikel 1 bis 9, Blog-Übersicht, Downloads und Kontakt haben unter 300 Wörter Inhalt. Nur mit echten Inhalten von Ivo erweitern.
- Liste alter WordPress-URLs (Ubersuggest, Search Console 404) fehlt noch. Zuordnung alt zu neu vor dem Anlegen mit Ivo abstimmen.

- **Auftrag v2 (12.10.2026), noch offen:** sameAs um XING, Google Business, wer-liefert-was, Kununu ergänzen (URLs von Ivo);
  Weiterleitung personnel-solutions.de beim Domain-Anbieter von 302 auf 301 umstellen (nicht im Repo);
  Lighthouse/PageSpeed nach dem Push prüfen (WebP ist seit 13.10.2026 umgesetzt); Blogartikel zu Azubis (Ablauf, Pflege-Azubis, unbesetzte Plätze)
  und Artikel zur Ausweitung des RAL-Gütezeichens (nur Fakten aus dem KDA-Text, mit Quelle und Datum).
  `wechsel.html` (noindex) wird im Footer verlinkt: Entscheidung Ivo offen, ob das so bleibt.

- **Neue Blogartikel bekommen sprechende Dateinamen** (z. B. `physiotherapeuten-aus-dem-ausland.html`), nie `blog-post-N`. Die alten
  `blog-post-1` bis `15` umzubenennen ist offen (mit Weiterleitungsseiten über `_werkzeuge/weiterleitungen.csv`).
- Physio-Seiten: versteckte Platzhalter-Abschnitte (`hidden`) für Wort von Ivo, Ansprechpartner und Zitat warten auf Inhalte von Ivo.
- Blog Faith (`blog-post-12(-en).html`) ist live (Oktober 2026). Zitate von Faith freigegeben, Name geändert, Klinikname wird bewusst nicht genannt.
- `blog-post-11(-en).html` ist bewusst allgemein gehalten (Entscheidung Ivo, Oktober 2026: keine rechtlich bindenden Auskünfte, im Zweifel ungenauer). Keine exakten Beträge oder Fristen ergänzen; Hinweis "keine Rechtsberatung" beibehalten. Formulierung "etwas über 1.000 € brutto" jährlich prüfen.

- Bewerberseite `ausbildung-bewerbung(-en).html`: "Jetzt bewerben" geht vorläufig per E-Mail an recruiting@hpstalent.de.
  Sobald das Ankaadia-Formular für Auszubildende steht, beide Buttons (Hero und Abschluss, DE/EN) auf den neuen Link umstellen, ebenso die zwei Buttons auf `azubis-hotellerie-gastronomie-en.html`.
  Der Entscheidungskompass (nur Pflege) liegt jetzt dort; auf `fuer-fachkraefte` steht nur noch ein Hinweis mit Link.
- `ausbildung(-en).html` nennt bewusst keine exakten Rechtswerte mehr ("etwas über 1.000 € brutto", "in der Regel ein niedrigeres Niveau" als B2). Grundsatz (Ivo, Oktober 2026): keine rechtlich bindenden Auskünfte, im Zweifel ungenauer. Jährlich prüfen, ob "etwas über 1.000 €" noch stimmt.
- Wohnraum-Absatz auf `pflegefachkraefte-berlin-brandenburg.html` noch allgemein gehalten.
- Google Fonts werden noch von Google-Servern geladen (ohne Einwilligung, IP-Übermittlung). Empfehlung: Schriften
  Anton und Inter lokal in `fonts/` hosten, dann CSP und Datenschutzerklärung Ziffer 7 anpassen.
- Datenschutzerklärung Ziffer 7 nennt Dienste, die aktuell nicht eingebunden sind (Google Analytics, Maps, HubSpot,
  Vimeo, Social-Plugins). Mit Datenschutzberatung prüfen und bereinigen.

## 8. SEO- und Technik-Standards (seit 13.10.2026)

- **Titel:** immer "Seitentitel | Heinz", höchstens 60 Zeichen, keine Duplikate, DE und EN unterschiedlich.
  og:title und twitter:title = title. **Description:** 70 bis 160 Zeichen, eigene pro Seite, og:/twitter:description identisch.
- **JSON-LD:** jede indexierbare Seite hat EmploymentAgency + BreadcrumbList + WebPage (bzw. FAQPage mit url, name, isPartOf).
  Schema-Logo der Firma ist `images/logo-heinz.png` (nie das RAL-Logo). FAQ-Texte im Schema immer wortgleich mit dem sichtbaren Text.
- **Bilder:** jedes `<img>` mit width/height (Originalmaße) und `loading="lazy"` ab dem zweiten Bild. Fotos in `images/` bekommen
  eine WebP-Fassung (gleicher Name, `.webp`) und werden als `<picture><source srcset="….webp" type="image/webp"><img …></picture>`
  eingebunden (CSS `picture{display:contents;}` und `:where(img){height:auto;}` stehen im `<style>`). Dekorative Bilder: `alt=""` und `aria-hidden="true"`.
- **Prüfskript:** `python3 _werkzeuge/audit.py` erzeugt `_werkzeuge/audit-report.md` (nur lesen). Der Ordner `_werkzeuge` wird von
  GitHub Pages nicht veröffentlicht. Vor jedem größeren Push laufen lassen.
- **Hosting GitHub Pages:** keine echten 301. Alte Adressen über `_werkzeuge/weiterleitungen.csv` eintragen und mit
  `python3 _werkzeuge/weiterleitungen.py --anlegen` Weiterleitungsseiten erzeugen (noindex, canonical, meta refresh). `404.html` ist die
  Fehlerseite (noindex, alle Links mit führendem `/`).
- **wechsel.html** wird im Footer mit `rel="nofollow"` verlinkt und bleibt noindex.
- **Impressum** verweist auf § 5 DDG (nicht mehr TMG).
