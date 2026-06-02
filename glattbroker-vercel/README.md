# Glatt Broker – Website

Statische Multi-Page-Website (reines HTML/CSS/JS, kein Build-Schritt) – bereit für Vercel.

## Inhalt
- `index.html` – Startseite
- `steuern.html`, `vorsorge.html`, `krankenkasse.html`, `firmenkunden.html`, `firma-gruenden.html`, `finanzen.html`, `partner.html`, `team.html`, `kontakt.html`, `steueranmeldung.html`, `agb.html` – weitere Seiten
- `assets/` – Schriften, Logos, Team-Bilder und JS-Daten (`steuerdaten.js`, `bag-praemien.js`, `identity-sync.js`)
- `vercel.json` – Vercel-Konfiguration (Security-Header + Caching, URLs behalten `.html`)
- `.gitignore`

## Deployment auf Vercel

Reines statisches HTML – kein Build nötig.

### Variante A – via GitHub (empfohlen)
1. Auf https://github.com ein neues Repo erstellen (z. B. `glattbroker-site`).
2. Im leeren Repo auf **«uploading an existing file»** klicken.
3. Den **Inhalt** dieses Ordners hochladen (alle Dateien + den `assets`-Ordner) – wichtig: `index.html` muss direkt im Hauptverzeichnis liegen, nicht in einem Unterordner.
4. **Commit changes**.
5. Auf https://vercel.com → **Add New… → Project** → das Repo importieren.
6. Framework Preset **Other**, Build Command und Output Directory leer lassen → **Deploy**.

Jeder weitere Push löst automatisch ein neues Deployment aus.

### Variante B – Drag & Drop
Den entpackten Ordner direkt ins Vercel-Dashboard ziehen – das statische Projekt wird automatisch erkannt → **Deploy**.

### Variante C – Vercel CLI
```bash
npm i -g vercel
cd glattbroker-vercel
vercel          # Vorschau
vercel --prod   # Live
```

## Hinweise
- Alle internen Links nutzen `.html`-Endungen; `cleanUrls` ist daher bewusst deaktiviert.
- Assets werden relativ (`./assets/…`) geladen – die Ordnerstruktur muss erhalten bleiben.
