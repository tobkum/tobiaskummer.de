# tobiaskummer.de

Der Schirm über den Apps: Startseite, Impressum, Datenschutz der Website, ein
gemeinsames Stylesheet aus den Farben von Theme.kt, und je App ein Ordner.

Diese Seite baut nichts. Jedes App-Repo erzeugt seinen Ordner selbst, mit seinem
Erzeuger und seinen Wachen; hier wird er per Subtree in seinen Pfad geholt:

    git subtree pull --prefix=bzf-pruefung https://github.com/tobkum/bzf-pruefung-web.git main --squash

(Das ist `store/pages/` des App-Repos BZF-Pruefung, dort mit
`git subtree push --prefix=store/pages web main` in das Repo `bzf-pruefung-web` geschoben;
siehe `store/pages/README.md` im App-Repo.)

Die Spiele und Masinop (noch ohne GitHub-Remote) kommen aus den lokalen Repos, jeweils aus
dem Zweig `pages`, den dort `git subtree split --prefix=store/pages -b pages` erzeugt:

    git subtree pull --prefix=probe    D:/PyDev/games/probe            pages --squash
    git subtree pull --prefix=asterism D:/PyDev/games/asterism         pages --squash
    git subtree pull --prefix=masinop  D:/PyDev/apps/ph-money-tracker pages --squash
    git subtree pull --prefix=ribband  D:/PyDev/ReadLater               pages --squash
    git subtree pull --prefix=klaverjas D:/PyDev/games/card-games      pages-klaverjas --squash

(Klaverjas: das Repo hält mehrere Spiele, darum `git subtree split --prefix=store/pages/klaverjas -b pages-klaverjas`. Seit 09.12.2026 nur die Datenschutzerklärung, englisch `privacy.html`, die Adresse für Google Play, und niederländisch `privacybeleid.html`. Noch nicht in der App-Liste, bis die App erscheint.)

Probe enthält nur die Datenschutzerklärung, englisch (`privacy.html`, die Adresse für Google Play)
und deutsch (`datenschutz.html`). Asterism dazu seit 04.11.2026 ein Pressekit (`press.html`, englisch,
immer dunkel, mit eigenem `style.css` und den Bildern in `press/`). Masinop hat nur `privacy.html`
(englisch mit tagalischer Kurzfassung). Ribband hat die Datenschutzerklärung englisch
(`privacy.html`, die Adresse für Google Play) und deutsch, Kauf und Erstattung,
Nutzungsbedingungen, je als Zwillinge. Probe ist pausiert (seit 29.09.2026): seine Seiten bleiben
online, stehen aber nicht mehr in der App-Liste von `datenschutz.html`. Sobald die Repos einen
Remote haben, die Quelle hier auf dessen URL umstellen.

`screentrackr/` ist die Ausnahme: kein Subtree, sondern **hier** gepflegt (seit 04.11.2026), weil das
App-Repo (`D:/PyDev/screentrackr`, die Web-App für overmind-studios.de) keinen Seiten-Ordner hat. Darin
nur die Nutzungsbedingungen für Googles Händlerangabe, englisch (`terms.html`, der Link für Google Play)
und deutsch (`nutzungsbedingungen.html`).

Hosting: GitHub Pages unter der Domain aus `CNAME`; DNS beim Registrar mit vier
A-Records auf GitHubs Pages-Adressen und einem CNAME für www. Kein Jekyll
(`.nojekyll`), kein JavaScript, nichts nachgeladen. Eine Ausnahme beim JavaScript: die
Seiten der BZF-Prüfung (Produktseite und die 28 Themenseiten) tragen ein kleines Skript, das eine
Frage beim Antippen aufdeckt, wie in der App; ohne Skript steht jede Antwort samt Erklärung offen
da, es fehlt also nichts und nichts ist falsch. Schriften liegen in `/fonts/` und in den
App-Ordnern (`asterism/fonts/`, `ribband/fonts/`), je mit ihrer Lizenz daneben; nichts kommt von
einem fremden Host.

## Die Gestalt des Schirms (seit 20.11.2026)

Die Startseite (seit 20.11.2026, Zweig `start-plain`) hat ein eigenes Stylesheet, `start.css`,
und lädt `/style.css` nicht; umgekehrt lädt keine andere Seite `start.css`. Ein heller Bogen, eine
Schrift (Source Serif 4, Adobe, SIL OFL 1.1, `fonts/SourceSerif4-OFL.txt`) in drei Grössen: Text,
Titel, Angaben. Keine Schreibmaschinenschrift, keine Linien, keine Tafeln. Farbe tragen nur die
Apps: je App ihr Symbol und ein ganzer, unbeschnittener Bildschirm (BZF-Prüfung im dunklen
Farbschema mit ihrem dunklen Bildschirm). Im dunklen Farbschema derselbe Bogen in warmem Dunkel.
Die Texte sind Sätze in der ersten Person, die sagen, was jede App ist; Fakten nur aus den
App-Seiten.

Impressum und Datenschutz behalten ihre Gestalt unter `<body class="schirmseite">` mit
`/style.css`: Source Serif, B612 Mono in der Randspalte, Rechtsseiten der Apps wie bisher.
Die Regeln für `.auftakt`, `.werk`, `.tafel` und `.ueber` in `/style.css` gehören zur früheren
Startseite und werden von keiner Seite mehr benutzt.

Wer die Klassen kennt: auf der Startseite `.bogen`, `.app`, `.symbol`, `.bild`, `.wege`, `.ueber`
(alle unter `body.start`). Ribbands Produktseite hängt an `.wrap` (64rem;
das Leseband rechnet mit der halben Breite), an `header.site`, `.marke`, `nav`, `.actions`,
`.play`, `.badge` und `footer.site`; die bleiben in Mass und Bau, wie sie sind.

## Vor jedem Push

    python bauen.py

schreibt `sitemap.xml` (alle Seiten ohne `noindex`, letztes Commit-Datum je Datei) und die
Stand-Zeile im Fuss der Startseite. `python bauen.py --check` sagt, ob beides aktuell ist, und
schlägt fehl, wenn eine Seite oder ein Stylesheet etwas von einem fremden Host lädt (Schrift,
Stylesheet, Skript, Bild; auch `@import`, `url(…)` und `preconnect`; Verweise wie canonical
sind erlaubt); das ist die einzige Wache dieses Repos. Nach einem Subtree-Pull also: `bauen.py`, dann
committen, dann pushen.

