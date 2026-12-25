# AeroSimOptimizer

Conçu et développé par **TGRD76** pour [AeroSimFrance](https://aerosimfrance.fr).

## ⬇️ Télécharger

👉 **[Télécharger la dernière version pour Windows](https://github.com/TGRD76/AeroSim-Optimizer/releases/latest)**
(fichier `AeroSimOptimizer-Setup-x.x.x.exe`, gratuit)

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur » : clique sur **Informations complémentaires** puis **Exécuter quand même**.
Le logiciel se met ensuite à jour tout seul.

Rejoins la communauté : **[discord.gg/aerosimfrance](https://discord.gg/aerosimfrance)**

Au lancement, on **choisit le jeu** à optimiser. Le logiciel analyse le PC (processeur, carte graphique, mémoire vidéo, mémoire vive, écran, disques, réglages Windows) et les réglages du jeu, puis propose les meilleurs paramètres et les applique en un clic.

| Catégorie | Jeux | Mode |
|---|---|---|
| Simulation de vol | MSFS 2024, MSFS 2020, X-Plane 12 | réglage automatique (+ analyse des addons) |
| Compétitif | Fortnite, Counter-Strike 2, Apex Legends, Rocket League | réglage automatique |
| Compétitif | Valorant | conseils à mettre dans le jeu (réglages gardés sur le compte Riot) |
| Monde ouvert | GTA V, Cyberpunk 2077, Hogwarts Legacy, Red Dead Redemption 2 | réglage automatique |
| Détente | Minecraft (Java), Roblox | réglage automatique |
| Détente | Forza Horizon 5 | conseils à mettre dans le jeu (format fermé) |
| Simulation | Euro Truck Simulator 2, American Truck Simulator, DCS World | réglage automatique |
| Tous les autres | « Autre jeu » | optimisation de Windows + réglages conseillés pour le PC |

## Lancer le logiciel

```
npm install
npm start
```

Créer l'installateur Windows : `npm run dist` (le fichier arrive dans `dist`).
Créer l'installateur et le publier directement sur GitHub : `npm run publish` (avec la variable `GH_TOKEN`).
Lancer les tests du moteur : `npm test`.

## Ce qui est modifié, et comment

- **MSFS 2020 / 2024** : le fichier `UserCfg.opt` (Steam ou Microsoft Store, trouvé automatiquement).
  Seules les valeurs déjà présentes sont changées : terrain et objets (TLOD / OLOD), textures, filtrage,
  ombres, nuages, arbres, bâtiments, herbe, eau, occlusion ambiante, réflexions, trafic… Le préréglage passe en « Custom ».
  La partie VR, l'affichage, l'anticrénelage et les goûts personnels (flou de mouvement, profondeur de champ) ne sont jamais touchés.
- **X-Plane 12** : `Output/preferences/X-Plane.prf`. Les réglages et leurs choix sont lus dans `Resources/settings.txt` (livré par Laminar).
- **Autres jeux** : leur fichier de réglages habituel (`GameUserSettings.ini`, `cs2_video.txt`, `videoconfig.txt`, `TASystemSettings.ini`,
  `settings.xml`, `UserSettings.json`, `system.xml`, `options.txt`, `GlobalBasicSettings_*.xml`, `config.cfg`, `options.lua`).
  Même règle : seules les valeurs déjà présentes sont changées, aucune ligne n'est ajoutée (`lib/formats.js`, règles dans `src/engine.js`).
- **Windows** (seulement si on clique sur « Corriger ») : mode Jeu, mode d'alimentation « Performances élevées ».

Avant chaque changement, une **sauvegarde** est faite dans `%APPDATA%\AeroSimOptimizer\sauvegardes`.
La toute première est gardée pour toujours (« Réglages d'origine »). Le bouton « Restaurer » remet n'importe quelle sauvegarde.

Le jeu doit être **fermé** pour appliquer : il réécrit ses réglages en quittant.

## Les fichiers

- `main.js`, `preload.js` : fenêtre et liaison avec Windows
- `lib/system.js` : analyse du PC (PowerShell, sans droits administrateur)
- `lib/sims.js` : détection des simulateurs, addons, sauvegardes
- `lib/usercfg.js`, `lib/xplane.js` : lecture / écriture des fichiers de réglages
- `src/engine.js` : le moteur de recommandations (puissance des cartes et processeurs, profils)
- `src/app.js`, `src/styles.css`, `src/index.html` : l'interface
- `src/demo.js` : données d'exemple quand on ouvre l'interface dans un navigateur
