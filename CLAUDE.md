# Heizkosten Bellwald – Arbeitsregeln für Claude

- **Commit und Push:** Nach jeder abgeschlossenen Änderung immer committen und auf `main` pushen (`git -c push.negotiate=true push origin main`), ohne vorher nachzufragen.
- **Commit-Nachricht** endet mit den Zeilen:
  - `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`
  - `Claude-Session: https://claude.ai/code/session_016rtXmxSq38nQrAUKneALEx`
- **Versionierung:** Neue Funktion = Versionsnummer erhöhen (Minor/Patch/Major wie genannt), dazu `VERSION` in `index.html` und `sw.js`, Eintrag im `CHANGELOG`-Array in `index.html` und in `CHANGELOG.md`. Steht am Ende einer Anfrage «V-», bleibt die Versionsnummer unverändert.
- **Aufbau:** Eine Datei `index.html` (Vanilla JS, PWA), `sw.js` (Service Worker), `daten.json` (Sync-Datei der App, enthält Tage, Quartale und Zählerdaten).
- **Sync:** `daten.json` wird von der App über die GitHub-Contents-API abgeglichen (Commits «App: Daten abgeglichen»). Vor einem Push `git pull --rebase` ausführen, falls die App zwischenzeitlich geschrieben hat.
