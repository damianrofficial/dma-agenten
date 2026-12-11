# Deploy über GitHub Actions einrichten (Zweig web/2026-12-11-deploy-actions)

1. Eigenen Deploy-Schlüssel am Rechner anlegen, nicht deinen persönlichen nehmen: `ssh-keygen -t ed25519 -N "" -C github-dma-deploy -f ~/.ssh/dma_deploy`, dann auf den Server: `cat ~/.ssh/dma_deploy.pub | ssh dma 'cat >> ~/.ssh/authorized_keys'`. Ohne Passwort, weil GitHub nicht nachfragen kann. Zurückziehen: die Zeile "github-dma-deploy" in `~/.ssh/authorized_keys` auf dem Server löschen.
2. Host und Nutzer zeigt `ssh -G dma` (Zeilen "hostname" und "user"). Die Host-Schlüssel-Zeile zeigt `ssh-keygen -F "[HOSTNAME]:222"` (HOSTNAME ersetzen), du brauchst die Zeilen ohne "#" am Anfang.
3. GitHub, Repo dma-website: Settings, Environments, New environment, Name `production`. Dort "Required reviewers" anhaken und dich eintragen, bei "Deployment branches and tags" auf "Selected branches and tags" und `main` eintragen. Fehlt "Required reviewers", erlaubt der GitHub-Tarif es für private Repos nicht, dann gilt nur: Start von Hand, nur main, Probelauf vorbelegt.
4. Secrets anlegen, am besten in der Umgebung `production` (Environment secrets), sonst unter Settings, Secrets and variables, Actions, New repository secret. Namen genau so:
   - `DMA_SSH_HOST`: hostname aus Schritt 2
   - `DMA_SSH_USER`: user aus Schritt 2
   - `DMA_SSH_KEY`: ganzer Inhalt von `~/.ssh/dma_deploy` (privater Teil, mit BEGIN- und END-Zeile)
   - `DMA_SSH_KNOWN_HOSTS`: die Zeile(n) aus Schritt 2
   - `SB_PUBLIC_KEY`, `MAKE_WEBHOOK_URL`, `META_PIXEL_ID`: die Werte aus `dma-buchung/.env.local` an deinem Rechner, genau wie dort
5. Den Zweig in main übernehmen. Erst dann erscheint unter Actions, "Deploy" der Knopf "Run workflow".
6. Erster Lauf: Actions, Deploy, Run workflow, Branch `main`, Ziel `buchung`, Haken "Probelauf" bleibt an, Run. Wenn GitHub fragt: "Review deployments", freigeben. Log lesen: Zeilen mit `*deleting` wären danach auf dem Server weg. Dasselbe mit Ziel `theme` (Zeilen "weg"). Passt alles: noch einmal ohne Haken.
7. Am Rechner ändert sich nichts: `npm run deploy` und `bash scripts/deploy.sh` laufen wie bisher, mit `DRY_RUN=1` davor als Probelauf.
