# madridFlow.

Minimalistischer Madrid-Trip Planer (02.–05.01.2027 · Hotel Sardinero) als installierbare Progressive Web App (PWA) mit **Ende-zu-Ende-verschlüsseltem Live-Sync für zwei Handys**, Offline-Support, Live-Wetter (Open-Meteo), Suche, JSON-Backup und WhatsApp-Export.

## Echtzeit-Sync (z. B. mit Papa)

1. In der App oben auf **Live-Sync mit Papa einrichten** tippen → **Neuen Live-Sync starten**.
2. Auf **Einladungslink für Papa teilen** tippen und den Link (z. B. per WhatsApp) schicken – alternativ den kurzen Code (`MAD-XXXXX`) eintippen.
3. Beide Handys synchronisieren abgehakte Punkte, Änderungen, neue Listen und Verschiebungen sofort in Echtzeit und offline-sicher (Ende-zu-Ende verschlüsselt mit AES-256-GCM über WebSocket/MQTT).

## Live-App

https://coolygoondev.github.io/madridFlow/

## Im Samsung Browser als App installieren

1. Link oben im Samsung Browser öffnen.
2. Oben rechts in der Adressleiste auf das **Download-/Installieren-Symbol** tippen (alternativ Menü → *Seite hinzufügen zu* → *Startbildschirm*).
3. Fertig – **madridFlow.** startet im Vollbildmodus und funktioniert auch offline in der Metro.

## Enthaltene Dateien

- `index.html` – Komplette App (HTML, CSS & JS ohne Build-Step)
- `manifest.webmanifest` – PWA-Manifest inkl. Maskable Icons & App-Shortcuts
- `sw.js` – Service Worker für Offline-Caching & automatische Update-Erkennung
- `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon.svg`
- `.nojekyll` – Direkte Auslieferung über GitHub Pages
