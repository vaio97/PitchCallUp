# Football Match Call-Ups

A simple and intuitive web app for managing football teams and creating personalized match call-ups that can be shared as images.

## Features

- Manage your squad: add, edit, and remove players, organized by position.
- Prepare match call-ups with opponent, date, meeting time, kick-off time, home/away status, and optional pitch address.
- Select called-up players and generate a branded **1080 × 1350 PNG** image to download and share.
- Customize your team's name, colors, and crest.
- Save your squad and current call-up locally in your browser.
- Import/export the squad as JSON, or load the published `roster.json`.
- Install as a Progressive Web App (PWA) with cached resources for offline use after the initial load.

## Getting started

This is a static HTML/CSS/JavaScript project. No build step or package installation is required.

1. Clone or download the repository.
2. Serve the project directory with a local web server, for example:
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.
4. Add players under **Rosa**, or use **Impostazioni** to load `roster.json`.
5. Fill in the match details, select players, and click **Crea immagine** to download the call-up graphic.

> Use `localhost` or HTTPS rather than opening `index.html` directly with `file://`. Service workers require a secure context, and fetching the roster file may not work from `file://`.

## Customization

Edit `config.js` to set your team's name, primary and secondary colors (six-digit hex), and crest image path:

```js
window.TEAM_CONFIG = {
  nome: 'My Football Club',
  colorePrimario: '#042c94',
  coloreSecondario: '#ecd414',
  stemma: 'icons/crest.png'
};
```

Replace the images in `icons/` with your team's assets. Update `manifest.json` to customize the installable app's name and colors.

`roster.json` uses this format:

```json
{
  "giocatori": [
    { "nome": "Alex", "cognome": "Smith", "ruolo": "Portiere" }
  ]
}
```

Supported positions: `Portiere`, `Difensore`, `Centrocampista`, `Attaccante`.

## Project structure

```text
index.html       Main interface, application logic, and image generation
config.js        Team branding configuration
roster.json      Published squad data
manifest.json    PWA metadata
sw.js            Service worker and offline caching
icons/           Team crest and app icons (required)
```

## Notes

- The interface is currently in Italian.
- Data saved in the app is stored in the current browser's `localStorage`; it is not synchronized between devices. Export a roster backup before clearing browser data.
- Loading the published roster requires a network connection; importing a local JSON backup does not.
- The app generates a downloadable image. Sharing it through a messaging app is done separately by the user.
- Ensure all icon files referenced by `manifest.json`, `config.js`, and `sw.js` exist before deploying. When changing cached assets, update the cache version in `sw.js` if needed.

## License

MIT. See [LICENSE](LICENSE).
