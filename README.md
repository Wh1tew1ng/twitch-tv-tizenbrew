# twitch-tv-tizenbrew

TizenBrew-Modul fuer die Twitch-TV-Seite (samsung.tv.twitch.tv). In Werbepausen laeuft statt der Werbung die
laufende Aufzeichnung des Kanals weiter (ca. 10-30 s hinter live), danach geht es nahtlos live weiter.
Ohne abrufbare Aufzeichnung werden andere Player-Typen versucht und sonst die Werbesegmente entfernt.

Basiert auf fdjfnd222dd/twitch-tizenbrew (Commit edeb3df), Riscooo/twitch-sin-anuncios und TwitchAdSolutions (alle MIT).

Bauen: `npx esbuild src/main.js --bundle --format=iife --target=chrome69 --outfile=dist/userScript.js`
