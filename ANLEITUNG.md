# Appwerft Nord – Webseite online bringen

## 2. Auf GitHub hochladen
1. Auf github.com ein Konto anlegen bzw. anmelden.
2. Neues Repository anlegen, z. B. `appwerft-nord-website`, Sichtbarkeit **Public**.
3. „uploading an existing file“ wählen und **den Inhalt dieses Ordners** hochladen (index.html, impressum.html, datenschutz.html, CNAME, Ordner assets).
4. Im Repository: **Settings → Pages** → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
5. Unter „Custom domain“ `appwerft-nord.de` eintragen (steht schon in der Datei CNAME).

## 3. Domain bei Strato verbinden
Im Strato-Login unter **Domains → appwerft-nord.de → DNS-Einstellungen**:

- **A-Records** für `appwerft-nord.de` (alle vier eintragen):
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- **CNAME** für `www` → `DEIN-GITHUB-NAME.github.io`
- Die **MX-Einträge** (E-Mail) **nicht** ändern.

Nach einigen Minuten bis Stunden ist die Seite unter https://appwerft-nord.de erreichbar.
Danach in GitHub unter Settings → Pages **„Enforce HTTPS“** anhaken.

## 4. In App Store Connect eintragen
- Datenschutz-URL: `https://appwerft-nord.de/datenschutz.html`
- Support-URL: `https://appwerft-nord.de/#kontakt`
