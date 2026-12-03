# FIFA Player Cards

Une collection responsive de cartes de joueurs, construite avec React, Vite et Bootstrap.

## Lancer le projet

```sh
npm install
npm run dev
```

## Structure

- `src/players.js` contient les données et les chemins des images locales.
- `src/Player.jsx` affiche une carte et définit une valeur par défaut pour chaque prop.
- `src/PlayersList.jsx` parcourt la liste et transmet les données à chaque carte.
- `src/App.jsx` affiche la page de collection.

Les images des cartes sont stockées dans `public/images`. Un reflet animé et une
élévation au survol mettent les portraits en valeur.
