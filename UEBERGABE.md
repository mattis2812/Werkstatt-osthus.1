# Übergabe: Website Meisterwerkstatt Osthus

Stand: 29.11.2026

## Was fertig ist

- Website mit 9 Seiten: Start, Leistungen, Werkstatt, Termin, Kontakt & Anfahrt, Impressum, Datenschutz, Rechtliche Hinweise, Hinweis HU/AU (dazu eine 404-Seite).
- Gehostet bei Netlify im Konto der Werkstatt („Andi's team“), automatisch veröffentlicht aus GitHub (`main`).
- Keine Formulare, keine eigenen Cookies, kein Tracking, keine Datenbank, kein Admin-Bereich. Cookie-Banner nur für die Einwilligung in Google Maps.
- Sicherheits-Header und gesperrte Admin-Pfade (`_headers`, `_redirects`).
- Fotos: Kennzeichen, mögliche Personen, Unterlagen im Büro und fremde Logos sind unkenntlich gemacht.
- Rechtstexte: Impressum (mit USt-IdNr. und Handwerkskammer Dortmund), Datenschutz (Netlify, Google Maps per Klick), Rechtliche Hinweise (DSA statt TMG), Hinweis HU/AU (DEKRA, KÜS).

## Vor dem Livegang erledigen (Abmahnrisiko)

1. **Firmenname klären.** Auf der Website steht „Meisterwerkstatt Osthus“. An der Stele steht „Andre Osthus – Carservice, Beratung bei Unfällen, Glasreparatur“, an der Eingangstür „Crash Hamm“. Der Name auf der Website muss zur Gewerbeanmeldung passen. Weicht er ab, Website oder Gewerbeanmeldung angleichen.
2. **Bildrechte schriftlich festhalten.** Wer die Fotos gemacht hat, räumt Andre Osthus schriftlich das Nutzungsrecht für die Website ein (eine kurze, unterschriebene Erklärung reicht).
3. **Nachweise aufbewahren:** Meisterbrief, Eintragung in die Handwerksrolle, Hochvolt-Qualifikation von Andre Osthus, Zusammenarbeit mit DEKRA und KÜS.
4. **Netlify-Adresse in der Datenschutzerklärung** mit https://www.netlify.com/privacy/ abgleichen. Den Netlify-Vertrag zur Auftragsverarbeitung (https://www.netlify.com/pdf/netlify-dpa.pdf) und einen Screenshot des Data-Privacy-Framework-Eintrags (https://www.dataprivacyframework.gov/participant/6208) ablegen. Netlify muss sich bis 17.12.2026 neu zertifizieren: danach nachsehen.
5. **Berufsbezeichnung im Impressum prüfen:** „Kraftfahrzeugtechnikermeister“ muss genau so im Meisterbrief stehen.
6. **Öffnungszeiten prüfen:** Mo–Fr 09:00–17:30 (änderbar in `assets/js/main.js`).
7. **Rechtliche Prüfung:** Texte von einem Anwalt oder der Handwerkskammer Dortmund prüfen lassen, ggf. eRecht24 (nach Domain-Verbindung).

## Technische Übergabe

1. Pull Request auf GitHub in `main` übernehmen, Netlify veröffentlicht automatisch.
2. Domain `werkstatt-osthus.de` in Netlify verbinden (A-Eintrag `@` und CNAME `www` beim Domain-Anbieter, E-Mail-Einträge nicht ändern).
3. Altes Vorschau-Projekt `osthus-werkstatt-vorschau` im Konto des Designers löschen.
4. Andre Osthus ändert das Passwort des Google-Kontos und aktiviert die Bestätigung in zwei Schritten.
5. Zwei-Faktor-Anmeldung auch bei GitHub aktivieren.
6. Optional: GitHub-Repo an Andre Osthus übertragen oder ihm die ZIP-Datei übergeben.

## Nicht auf die Website übernommen (bewusst)

- Fotos mit den Schildern „Werkstatt des Vertrauens 2009–2018“ und „Würth Partnerbetrieb 2018“: veraltete Auszeichnungen und fremde Marken. Werbung damit wäre irreführend (§ 5 UWG), solange nicht geklärt ist, dass sie diesem Betrieb verliehen wurden und noch gültig sind.
- Foto der Eingangstür mit „Crash Hamm“: fremder bzw. abweichender Name.
- Foto mit dem Schild von „KS Autoglas“: fremdes Unternehmen.
