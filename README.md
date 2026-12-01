# Website Meisterwerkstatt Osthus

Statische Website (HTML, CSS, JavaScript) für den Kfz-Meisterbetrieb Andre Osthus, Klutestraße 5, 59063 Hamm.
Gehostet bei Netlify im Konto der Werkstatt (AV-Vertrag: netlify.com/pdf/netlify-dpa.pdf).
Kein Build-Schritt nötig: Ordnerinhalt auf einen beliebigen Webspace hochladen (z. B. IONOS, Strato, GitHub Pages, Netlify).

## Seiten

| Datei | Inhalt |
| --- | --- |
| `index.html` | Startseite: Hero mit Typenschild, Leistungsübersicht, Galerie, Ablauf, Öffnungszeiten, Kontakt |
| `leistungen.html` | Alle Leistungen im Detail, jeweils mit Button „Termin anfragen“ |
| `werkstatt.html` | Über uns, Galerie |
| `termin.html` | Termin vereinbaren per Telefon |
| `anfahrt.html` | Kontakt, Google-Maps-Route, Karte (lädt erst nach Klick), Öffnungszeiten |
| `impressum.html`, `datenschutz.html` | Rechtstexte (Platzhalter gelb markiert) |
| `rechtliche-hinweise.html` | Haftung für Inhalte und Links, Urheberrecht, Bildnachweis (unten auf jeder Seite verlinkt) |
| `hinweis-hu-au.html` | Rechtlicher Hinweis zur HU/AU (§ 29 StVZO, DEKRA und KÜS), verlinkt unten auf jeder Seite |

## Vor dem Livegang ausfüllen

Alle Einstellungen stehen oben in `assets/js/main.js` im Objekt `CONFIG`.

1. **Öffnungszeiten**: eingetragen (Mo–Fr 09:00–17:30). Änderungen nur in `oeffnungszeiten` vornehmen, sie gelten dann automatisch auf allen Seiten, im Info-Schild und in der Anzeige „Jetzt geöffnet / Geschlossen“.
2. **Terminvereinbarung**: bewusst ohne Online-Formular. `termin.html` verweist auf Telefon und Öffnungszeiten.
3. **Gutachten-Link**: Sobald das Gutachterbüro eine eigene Website hat, in `leistungen.html` beim Abschnitt „Gutachten“ den Anruf-Link durch den Link zur Website ersetzen.
4. **Fotos**: Alle Platzhalter sind durch echte Fotos ersetzt. Kennzeichen, mögliche Personen, Unterlagen im Büro und fremde Logos (Micha's, DEKRA, Firmenwagen) sind unkenntlich gemacht.
   - Noch empfehlenswert: ein Foto von Andre Osthus (nur mit seiner schriftlichen Einwilligung).
5. **Impressum/Datenschutz**: USt-IdNr., Handwerkskammer Dortmund und Hoster (Netlify) sind eingetragen. Gelb markierte Stellen ergänzen und rechtlich prüfen lassen.
6. **Aussagen prüfen** (Wettbewerbsrecht, § 5 UWG):
   - „Meisterbetrieb“ nur mit Eintragung in die Handwerksrolle.
   - „Steuergeräteoptimierung laut Herstellervorgaben“ nur, wenn tatsächlich im Rahmen der Herstellervorgaben gearbeitet wird.
   - HU/AU: Die Seite stellt klar, dass die Hauptuntersuchung (§ 29 StVZO) von einer Überwachungsorganisation durchgeführt wird und kein Bezug zu den TÜV-Gesellschaften besteht.
   - Vor dem Livegang alle Texte von einem Anwalt oder der Handwerkskammer prüfen lassen.

## Gestaltung

Farben: warmes Hellgrau, Anthrazit und Werkstatt-Rot (`--accent` in `assets/css/style.css`). Alle Farben stehen oben in der CSS-Datei.

## Fotos

Liegen in `assets/img/` als JPG und WebP. Alle Kennzeichen sind verpixelt, Metadaten (EXIF/GPS) entfernt.

## Datenschutz-Hinweise zur Technik

- Schriften liegen lokal in `assets/fonts/`, es gibt keine Verbindung zu Google Fonts.
- Google Maps wird erst nach Klick auf „Karte anzeigen“ geladen.
- Keine Cookies, kein Tracking. Ein Cookie-Banner fragt nur die Einwilligung für Google Maps ab; die Auswahl wird im localStorage gespeichert (Schlüssel `osthus-einwilligung`). Widerruf über „Cookie-Einstellungen“ im Footer.

## Sicherheit

Die Website ist rein statisch: kein Admin-Bereich, kein Login, keine Datenbank, keine Preise, keine KI, keine Server-Schlüssel.

- `_headers`: Sicherheits-Header für Netlify (Content-Security-Policy, Schutz vor Einbetten in fremde Seiten, HSTS u. a.).
- `_redirects`: `/admin`, `/login`, `/wp-admin`, `/.env`, `/.git`, `README.md` usw. liefern immer „Seite nicht gefunden“ (`404.html`).
- Kein Formular und keine Eingabefelder: Es gibt keine Stelle, an der Besucher Daten oder Code einschleusen können.
- Kein Formulardienst und keine API-Schlüssel im Browser.
- `.gitignore` schließt `.env` und Schlüsseldateien aus. Geheimnisse gehören nie ins Repo.
