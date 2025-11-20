# Bedrijvenlijst (PWA) - klaar voor GitHub Pages

Dit is een kant-en-klaar pakket om je Bedrijvenlijst als PWA te hosten via **GitHub Pages**.

## Inhoud
- `index.html` - je app (PWA-ready)
- `manifest.json`
- `service-worker.js`
- `icon-192.png`, `icon-512.png`
- `README.md` (dit bestand)

## Installatie op GitHub Pages
1. Maak een repo op GitHub (public).
2. Upload alle bestanden in deze map naar de root van de repo.
3. Ga naar **Settings -> Pages** en kies branch `main` (root).
4. Je site is binnen ~1 minuut beschikbaar: `https://<gebruikersnaam>.github.io/<repo>/`

## App installeren
- Android / Chrome: open de site -> menu → *Add to Home screen*
- iPhone / Safari: open de site -> deel-icoon → *Add to Home Screen*

## Offline
De service worker cachet de shell en de iconen. Als je extra assets wilt cachen (bijv. externe CSS, fonts) pas `service-worker.js` aan.

