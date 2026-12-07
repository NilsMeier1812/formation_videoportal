# Formation-App

Choreo-Planer und Trainingsvideos der Formation – eine App unter `formation.nils-meier.de`.
Wohin es geht, steht in [`docs/zielbild.md`](docs/zielbild.md); der Plan fürs Videoportal in
[`docs/umsetzungsplan.md`](docs/umsetzungsplan.md).

**Aufbau:** Ein Cloudflare Worker liefert Frontend (`public/`, reines HTML/CSS/JS ohne Build)
und API (`src/`) aus. Daten liegen in D1 (`migrations/`), Videos und Musik in R2.

Die App ist **eine Seite** (`public/index.html`): Choreo, Videos und Hochladen liegen darin
nebeneinander und werden nur umgeschaltet – beim Wechsel lädt nichts neu.

```
public/index.html    die App (alle Bereiche)      public/js/app.js     Einstieg
public/js/router.js  Adresse ↔ Bereich            public/js/session.js Anmeldung (gilt überall)
public/js/views/     Videothek, Player, Upload    public/js/choreo/    Planer + Menü (Aufbau: docs/zielbild.md)
public/css/          theme, shell, choreo, app    public/vendor/       Bibliotheken (npm run vendor)
public/sw.js         Service Worker der PWA       src/index.js         Router der API (src/routes/, src/lib/)
migrations/          D1-Schema                    test/                Tests (Workers-Laufzeit)
scripts/             vendor.mjs, Übernahme aus Supabase (migrate-from-supabase.mjs)
```

## Stand

**Bereiche und Adressen:**

| Adresse | Bereich | früher |
| --- | --- | --- |
| `/` | Choreo (Planer) | `/choreo/` |
| `/videos` | Videothek | `/` |
| `/videos/<id>` | Player | `/video?id=<id>` |
| `/upload` | Hochladen | `/upload` |
| `/verwalten` | Verwalten (nur Trainer) | `/zuordnen` |

Alte Adressen (geteilte Links, installierte App) funktionieren weiter und werden umgeschrieben.

**Menü** (☰ oben links, in jedem Bereich; im Planer auch über den Titel): Anmeldung, Choreo wählen
(gilt für die ganze App), neue Choreo anlegen (Trainer), Hell/Dunkel.

**Anmeldung** (`/api/session`): einmal Code eingeben → HttpOnly-Cookie für ein Jahr; gilt für die ganze App.
Die App ist **privat**: Ohne Code gibt es nur den Anmeldebildschirm, und jede Anfrage außer der Anmeldung
braucht mindestens den Gruppen-Code. Höchstens 10 Anmeldeversuche pro Minute und IP.
- **Gruppen-Code** (Secret `GROUP_CODE`): ansehen, Training, Videos hochladen
- **Trainer-Code** (Secret `TAGGER_CODE`): zusätzlich Choreos bearbeiten – im Planer erscheint dann oben
  rechts **Bearbeiten** (setzt die Bearbeitungssperre, „Fertig“ gibt sie wieder frei)

**Choreo-Planer:** vom alten Repo `choreoplanner` übernommen und in Module zerlegt, Funktionen unverändert
(Taktraster, Schritte, Gruppen, Sprungmarken, Bearbeitungssperre, Offline-Betrieb). Daten in D1, Musik in R2,
API unter `/api/choreo/…`. Übernahme der alten Daten aus Supabase: siehe `docs/zielbild.md`.
**Langsamer üben:** Tempo-Knopf in der Steuerleiste (Menü: Prozent, BPM der Tänze umgerechnet, −/+ je 1 %, halten =
schnell, 100 % = Reset; 75–125 %, gilt für die Sitzung). Beim Öffnen wird die Audio einmal dekodiert, daraus
eine WAV erzeugt (exakte Zeitachse wie Welle und Raster, anders als MP3 im `<audio>`) und über `<audio>` mit
„Tonhöhe beibehalten“ abgespielt – bei jedem Tempo derselbe Weg, Wechsel ohne Neuladen. Lässt sich die Datei
nicht dekodieren, spielt die Originaldatei. Alles im Planer hängt an der Musik-Zeit; nur die Playhead-Uhr
rechnet mit dem Faktor (`lib/speed.js`).
Reiter unten: **Schritte & Gruppen** (Training: „Ich tanze“ + eigener Gruppen-Verlauf; das Paar ist automatisch gewählt, wenn es nur eines gibt oder der beim Anmelden angegebene Name eindeutig zu einem Paar-Namen passt – `lib/pairs.js`, eigene Wahl geht vor; Bearbeiten mit
Unter-Reitern *Schritte* – Gruppe für neue Schritte direkt wählen –, *Gruppen* – Zeitstrahl, „Abschnitt hier“,
Gruppen als Chips, Paare antippen zum Zuteilen – und *Paare*) und **Sprungmarken** (antippen springt hin,
Schalter „Sprungmarken anzeigen“; Bearbeiten: „Marke hier“, Beschreibung bei der aktuellen Marke).

**Choreos, Tänze, Audios, Tags:**
```
Choreo (z. B. „Kür 2026“) ── genau eine Hauptaudio
 ├─ Tänze    (z. B. Standard, Latein)
 ├─ Audios   (= Planer-Projekte; Abschnitte von–bis mit Tanz – oder keinem, z. B. Intro –, BPM, Taktart)
 └─ Videos   (je Video: eine Choreo, mehrere Tänze, mehrere Tags, Stelle von–bis in einer Audio)
```

**Videos:**
- **Hochladen:** nur Datei(en) und optional der Name. Aufnahmezeit und Länge liest der Browser aus den
  Metadaten (MP4/MOV; sonst Dateidatum), das Vorschaubild erzeugt er selbst. Neue Videos landen im Eingang.
- **Verwalten** (Reiter nur für Trainer, mit Zahl der neuen Videos): Eingang nach Tag und Uhrzeit, Videos mit
  überlappender Aufnahmezeit als „gleichzeitig gefilmt“ gruppiert. Eines oder mehrere wählen → Choreo, Tänze,
  Tags und die **Stelle in der Musik**: Der Planer öffnet sich mit „Stelle wählen“, das Video läuft mit,
  Start und Ende werden auf die Position gesetzt; die **Tänze kommen dabei aus den Abschnitten** der Musik
  (änderbar). Einzelne Videos lassen sich aus der Auswahl nehmen. Außerdem Choreos (Tänze, Hauptaudio) und
  Tags verwalten, **Audios hochladen, duplizieren und löschen** (Löschen mit Trainer-Code), Videos in den
  Papierkorb legen. **Start-Audio** („Als Start-Audio“ an einer Audio, höchstens eine; `projects.is_start`):
  Wer die App zum allerersten Mal öffnet, sieht diese statt der neuesten – wer schon da war, behält seine
  zuletzt geöffnete. **Tänze & Takt** einer Audio (Titel, privat, Abschnitte mit Tanz, BPM, Taktart) öffnet sich
  von hier aus im Planer, weil das Einstellen des Takts Welle und Raster braucht; „Fertig“ führt zurück.
  „Tänze & Takt“ ist ein Blatt unten (Welle und Raster bleiben oben sichtbar) mit drei Reitern:
  **Abschnitte** (Zeitstrahl, „Hier teilen“, je Abschnitt Tanz, BPM, Taktart, „Takt 1 hier“ und
  „Taktanfang hier“ – die BPM rechnet die App aus), **Audio** und **Übernehmen**.
  Dort außerdem: **Audio austauschen** (neue Fassung, z. B. mit Intro: Datei + wie viel vorne dazugekommen
  ist; alles wandert mit, danach „Alles verschieben“ zum Feinjustieren) und **Aus anderer Audio übernehmen**
  (Schritte, Notizen, Sprungmarken, Paare/Gruppen; Zeit hier = Zeit dort + Versatz, optional nur ein Bereich).
- **Finden:** im Planer der Tab **Videos** (Videos an der aktuellen Stelle; nur Vorschaubilder, das Video lädt
  erst im Player) und die **Videothek** mit Suche, Menü „Filtern“ (Tag, Choreo, Tanz; Training nur, wenn oben eins gewählt ist; aktive als Pillen) und Menü „Sortieren“ (Aufnahme, Upload, Länge, Titel – wird gemerkt). Oben die Leiste **„Letztes Training“**: alle Videos des
  letzten Trainingstags (Aufnahmezeit, Berliner Datum; sonntags ab 1 Video, sonst ab 2 – `lib/trainings.js`),
  mit ‹ › zu den Trainings davor; Trainer blenden einen Tag mit „Kein Training“ für alle aus
  (`training_exclusions`, zurückholen: „Letztes Training“ antippen, dann im Filter-Menü). Im Player: „In der Musik
  zeigen“ und für Trainer „Zuordnung bearbeiten“; Tempo 0,5 · 0,7 · 0,9 · 1×, ±1 s und ±1 Bild (am PC auch ← → , .).
- API: `POST /api/videos` (+ `/complete`, `/thumb`), `GET /api/videos[/:id]`, `POST /api/videos/assign`,
  `DELETE /api/videos/:id` (Papierkorb), `GET /api/library`, `/api/choreos`, `/api/dances`, `/api/audios`, `/api/tags`.

**Videos und Bilder** liefert der Worker unter `/media/<key>` aus (mit Range für das Springen im Video) –
nur für Angemeldete. Der Bucket selbst ist nicht öffentlich erreichbar.

**Nutzung** (Verwalten → Mehr, nur Trainer): Geräte pro Tag der letzten 8 Wochen und Ø je Wochentag.
Die App meldet sich still beim Öffnen/Zurückholen (höchstens alle 30 min je Gerät, `public/js/usage.js`);
gespeichert wird je Tag nur ein Hash aus zufälliger Geräte-Kennung und Datum (`usage_days`, keine Namen,
über Tage nicht verfolgbar), nach ~1 Jahr löscht der Cron.

**Fernsteuerung des Musik-Players** (nur Trainer, Menü → „Fernsteuerung“):
- PC an der Anlage: „Musik an diesem Gerät“ einschalten – gilt, solange die Seite offen ist; der Bildschirm bleibt an.
  Ein zweiter PC, der das einschaltet, übernimmt (der erste schaltet ab).
- Handy: „Mit diesem Gerät fernsteuern“ – derselbe Planer, reduziert (nur Sprungmarken, kein Bearbeiten/Tempo).
  Das Handy spielt nichts selbst, es spiegelt den PC; Play/Pause, Tippen in Welle/Spuren, Sprungmarken
  und Choreo-Wahl gehen an den PC. „Beenden“ in der Kopfzeile führt zurück.
- Technik: `GET /api/remote?as=host|ctrl` (WebSocket) → ein Durable Object `RemoteRoom` (`src/remote-room.js`,
  SQLite-Variante, läuft auch im Free-Tarif) leitet Befehle an den PC und dessen Stand an die Handys weiter.
  Lebenszeichen alle 3 s; bricht das WLAN weg, verbinden sich beide selbst wieder. Befehle bleiben vorgemerkt,
  bis der PC antwortet – sonst wird neu verbunden und der Befehl hinterhergeschickt.
- Uhr (z. B. Galaxy Watch), Sperrbildschirm, Kopfhörer: Im Fernsteuer-Modus meldet sich das Handy als Musik-App an
  (Media Session, Titel = Lied am PC). Dafür spielt es eine stille Tonspur, solange der PC spielt. Play und Pause
  schalten beide um. Das Handy darf gesperrt sein, die Seite muss offen bleiben.
  Client: `public/js/choreo/features/remote-control.js`.

**Aufrufe je Video** (nur Trainer sehen sie: Auge mit Zahl oben rechts auf dem Vorschaubild, „Aufrufe“ im Player):
insgesamt, nicht pro Tag. Der Player meldet beim ersten Abspielen je Öffnen `POST /api/videos/:id/view`
(Spalte `video.view_count`); gezählt werden alle Angemeldeten, auch Trainer. Die Zahl liefert der Server nur an Trainer aus.

**Papierkorb und Speicher** (Verwalten → Mehr): gelöschte Videos 30 Tage zurückholbar – oder sofort endgültig löschen (je Video „Löschen“ oder „Papierkorb leeren“, `DELETE /api/videos/:id/purge` bzw. `/api/videos/trash`), Anzeige des belegten
Speichers (Deckel `QUOTA_BYTES` = 200 GB, einzelne Datei höchstens `MAX_FILE_BYTES` = 5 GB).

**Umwandlung** (`.github/workflows/process-video.yml`, `scripts/process-video.sh`): nach jedem Upload stößt der
Worker einen GitHub-Actions-Lauf an. Schon passende Videos (H.264, 8 Bit, SDR, ≤ 1080p) werden nur umverpackt,
alles andere in 1080p H.264 umgewandelt (HDR → SDR, ohne GPS/Metadaten). Rückmeldung an
`/api/internal/processed` (Secret `CALLBACK_SECRET`). Originale werden 7 Tage danach gelöscht.

**Upload in Teilen** (`src/routes/multipart.js`, `public/js/lib/multipart-upload.js`): Videos ab 32 MB in
10-MiB-Teilen direkt nach R2, drei gleichzeitig, jeder Teil mit Wiederholung. Nach einem Abbruch dieselbe Datei
noch einmal auswählen → es geht an der Stelle weiter.
**Abbrechen:** je Video („Abbrechen“, auch solange es noch wartet) und „Alle abbrechen“ für die ganze Reihe –
bis die fertige Datei geprüft wird. Der laufende Teil stoppt sofort, der angefangene Upload wird auf dem
Server verworfen (`DELETE /api/videos/:id/upload`, nur solange das Video noch hochlädt).

**E-Mails** (`src/mails.js`, Resend): an `MAIL_TO` nach jedem Upload – eine Mail je Upload-Reihe mit allen Videos
und dem Stand „noch nicht zugeordnet“ (`POST /api/videos/notify` am Ende der Reihe; Übriggebliebenes holt der
stündliche Cron nach, `video.notified_at`) – und montags eine Wochenübersicht.

**Zeitgesteuert** (`src/cron.js`, Cloudflare Cron Triggers in `wrangler.toml`):
- stündlich: abgebrochene Uploads aufräumen (älter als 24 h), Umwandlung anstoßen/wiederholen (max. 3 Versuche)
- täglich: Papierkorb nach 30 Tagen endgültig leeren, Originale 7 Tage nach der Umwandlung löschen
- montags: Wochenübersicht per Mail

**Einrichtung** von Schutz, Umwandlung, Upload in Teilen und E-Mails: [`docs/einrichtung.md`](docs/einrichtung.md).

**Rahmen:** gleiche Kopfzeile in allen Bereichen (☰ oben links, `.appbar` in `shell.css`), untere Navigation
(Choreo · Videos · Hochladen, für Trainer · Verwalten), Hell/Dunkel wählbar (im Menü).

**Planer-Bedienung am PC:** in der Welle kurz klicken = an die Stelle springen, gedrückt halten und ziehen =
Welle verschieben, Mausrad über Welle oder L/F/N-Leiste = zoomen (Stelle unter der Maus bleibt; Strg+Rad bzw.
Touchpad-Zoom ebenso; Umschalt+Rad oder seitlich wischen = verschieben). Schritt-Anzeige startet mit „123“.
**Am Handy:** ein Finger wischt/tippt wie gewohnt, zwei Finger auf Welle oder Leiste zoomen (nur die Welle,
nicht die Seite; die Stelle zwischen den Fingern bleibt). Zoom-Logik: `features/gestures.js`, Rechnung in
`lib/zoom.js` – angewendet höchstens einmal pro Bildschirm-Frame.
Farben in `public/css/theme.css`.

**PWA:** ein Manifest und ein Service Worker für alles; startet im Planer, startet offline an jeder Adresse.
Bei jeder Änderung an `public/` den Stand hochzählen – an drei Stellen gleich (ein Test prüft das):
`public/js/build.js` (`BUILD`), `public/index.html` (`<html data-build>`) und `public/sw.js` (`VERSION`).
Kommt beim Start die Seite aus dem Cache, das Programm aber schon frisch vom Server, merkt die App das
und lädt einmal neu (statt mit halb alter Seite hängenzubleiben).

## Bibliotheken aktualisieren

Versionen stehen in `package.json` (`alpinejs`, `dexie`, `wavesurfer.js`).
Nach einem Update `npm run vendor` ausführen und `public/vendor/` mit committen.

## Lokal entwickeln

Voraussetzung: Node.js 20 oder neuer.

```bash
npm install
cp .dev.vars.example .dev.vars     # lokale Codes, Dev-Modus an
npm run db:migrate:local           # Schema in die lokale D1
npm run dev                        # http://localhost:8787
npm test                           # Tests
```

Lokal gibt es kein echtes R2 mit S3-Endpunkt. Im Dev-Modus (`DEV_MODE=1` in `.dev.vars`) läuft der
Upload deshalb über den Worker (`/api/dev-upload/…`) und die Videos kommen über `/api/dev-media/…`.
In Produktion sind diese Routen abgeschaltet.

## Deployment

Alles läuft über den Browser: GitHub Actions (`.github/workflows/deploy.yml`) testet jeden Push und
deployt `main` nach Cloudflare – erst die D1-Migrationen, dann den Worker. Ein Merge nach `main`
ist also ein Deploy.

### Einmalig einrichten

1. **Cloudflare-API-Token** – Cloudflare-Dashboard → Profil (oben rechts) → *API Tokens* →
   *Create Token* → Vorlage **Edit Cloudflare Workers** → *Use template*.
   - Unter *Permissions* eine Zeile ergänzen: **Account · D1 · Edit**.
   - *Account Resources*: dein Account. *Zone Resources*: *Specific zone* → `nils-meier.de`.
   - *Continue to summary* → *Create Token* → Token kopieren (wird nur einmal angezeigt).
2. **Token bei GitHub hinterlegen** – Repo → *Settings* → *Secrets and variables* → *Actions* →
   *New repository secret*: Name `CLOUDFLARE_API_TOKEN`, Wert = der Token.
3. **Branch `main` anlegen** – Repo → *Branches* (bzw. Branch-Auswahl oben links) → *New branch*:
   Name `main`, Quelle `claude/sleepy-hamilton-7guj78`. Danach unter *Settings* → *General* →
   *Default branch* auf `main` umstellen. Das Anlegen von `main` löst das erste Deployment aus
   (Tab *Actions*).
4. **Secrets des Workers** – nach dem ersten erfolgreichen Deploy im Cloudflare-Dashboard →
   *Workers & Pages* → `formation-portal` → *Settings* → *Variables and Secrets* → *Add*,
   jeweils Typ **Secret**:
   - `GROUP_CODE` – Gruppen-Code: App öffnen, ansehen, hochladen
   - `TAGGER_CODE` – Trainer-Code: zusätzlich bearbeiten und zuordnen
   - `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` – aus dem R2-API-Token
   - `GH_TOKEN`, `CALLBACK_SECRET`, `RESEND_API_KEY`, `MAIL_TO` – siehe [`docs/einrichtung.md`](docs/einrichtung.md)

   Die Secrets bleiben bei späteren Deploys erhalten.

Danach unter https://formation.nils-meier.de/upload ein Video hochladen – zuerst vom PC-Browser.
Klappt der Upload nicht („Verbindung abgebrochen“), ist fast immer CORS am Bucket der Grund:
F12 → Reiter *Konsole* zeigt dann einen roten CORS-Fehler.

### Später: Änderungen

Neue Arbeit kommt als Pull Request. Die Tests laufen automatisch; *Merge* im Browser deployt.

### Alternativ vom eigenen Rechner

```bash
npm ci
npx wrangler login
npm run db:migrate:remote
npx wrangler secret put GROUP_CODE   # usw.
npm run deploy
```

## iPhone-Test

Siehe Plan, Abschnitt „iPhone-Test“. Kurz:

1. Vom iPhone über Safari hochladen – einmal aus „Fotos“, einmal aus „Dateien“. Dasselbe vom Android-Handy.
2. Originale im Cloudflare-Dashboard (R2 → Bucket → `raw/`) herunterladen und prüfen:
   ```bash
   ffprobe -v error -select_streams v:0 \
     -show_entries stream=codec_name,width,height,pix_fmt,color_transfer -of default=nw=1 datei.mov
   ```
   `codec_name=hevc` → Safari hat nicht umgewandelt. `color_transfer=arib-std-b67` → HDR (HLG).
3. Das Original durch den ffmpeg-Befehl aus dem Plan (Abschnitt „Workflow“) schicken und die
   Abspielfassung auf Android und iPhone ansehen – stimmen die Farben?
