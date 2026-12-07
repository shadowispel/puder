# PUDER – freeski

Öppna `index.html` (eller `PUDER.html`) i webbläsaren för att spela.

## Lägga upp på GitHub Pages
1. Skapa ett nytt **public** repo på github.com (t.ex. `puder`).
2. Klicka **Add file → Upload files** och ladda upp `index.html`.
3. Gå till **Settings → Pages**, välj **Deploy from a branch**, branch `main`, mapp `/ (root)`, spara.
4. Efter någon minut ligger spelet på `https://DITTNAMN.github.io/puder/`.

Online-topplista: se `LEADERBOARD.md`.

## Bygga om efter ändringar
`python3 build.py` – skriver `PUDER.html` och `index.html` från `src/`, `template.html` och `vendor/three.module.min.js`.
