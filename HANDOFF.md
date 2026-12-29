# VWILE TCG — fichier de passation

## Liens

- Dépôt GitHub : https://github.com/beaulieutom/vwile
- Site en ligne : https://tcg.lustre-auto.fr/
- Publication Sites privée : https://vwile-club-tcg.clearsugar3.chatgpt.site/

## Projet

VWILE est un TCG privé entre amis, en français, avec une direction artistique sombre et moderne. Les cartes sont en Full Art, avec type et rareté visibles dans l’en-tête. Le catalogue contient uniquement les cartes personnelles demandées : ZG, ZG Exilé, Yanis vs ZG, Yanis soldat, Abdé et Yanis, Tom U7, Tom U6, Le Maire, Emilien et Ayman.

Fonctionnalités principales :

- collection personnelle, boosters de cinq cartes, tirages sans cartes d’exemple et crédits fictifs illimités ;
- booster sans spoil : paquet fermé, glissement pour déchirer, haut qui se sépare avec craquelures, lueur selon la meilleure rareté, puis révélation carte par carte ;
- roue des types dans la collection : Feu, Nature, Sol, Foudre, Eau, Ombre, Temps et Lumière, avec avantages/faiblesses cycliques ;
- deck de six cartes : trois cartes au combat et trois en réserve ;
- arène contre IA en vertical : adversaires en haut, équipe du joueur en bas, 2 capacités par carte, PV individuels, K.O. remplacés par la réserve ;
- capacités de soutien : soins d’alliés et boucliers ciblés, sans soin des réserves ni résurrection ;
- animations d’entrée, d’attaque et d’impact colorées par type ; bruitages procéduraux avec bouton Son ;
- enchères locales, profil, passifs propres à chaque personnage et sauvegarde locale.

## Fichiers importants

- `dist/index.html` : point d’entrée et ordre de chargement des scripts.
- `dist/app.js` : catalogue, navigation, collection, profil, sauvegarde et rendu général.
- `dist/game-features.js` : boosters, ouverture, deck et collection.
- `dist/formation.js` : moteur et interface du combat vertical 6 cartes / 3 au front.
- `dist/duel.js` : registre des deux capacités de chaque carte et prédictions de dégâts.
- `dist/passives.js` : passifs, défense, boucliers et soins.
- `dist/combat-animation.js` : intro, impacts, transitions de K.O. et verrouillage des actions.
- `dist/sound.js` : bruitages Web Audio pour attaques, impacts, soutien et boosters.
- `dist/style.css` : design des cartes, plateau, animations et responsive.
- `check.mjs` : tests automatisés du catalogue, des boosters, du deck, du combat, des animations et du son.
- `README.md` : documentation détaillée des règles et du catalogue.

## Démarrage local

Depuis `C:\VWILE TCG\vwile` :

```powershell
node server.mjs
```

Puis ouvrir `http://127.0.0.1:4173/`. Vérification :

```powershell
node check.mjs
```

## État de passation

Mis à jour le 29 décembre 2026. Le commit `80cc797` a publié l’ouverture de booster en 2,7 s et corrections d’affichage (cartes visibles jusqu’à la révélation, faisceau adouci, logo du paquet, badges des cartes, récapitulatif mobile).

Le commit suivant publie les corrections mobiles situées à la fin de `dist/style.css` : hauteur de la bannière d’accueil et capacités des petites cartes. `git status` et `git log origin/main..` montrent les éventuels changements non publiés.

## Publication

- Tout push sur `main` publie automatiquement : GitHub Actions lance `node check.mjs`, puis envoie `dist/` sur https://tcg.lustre-auto.fr/.
- `npm run ship -- "message"` commite tous les fichiers du dossier, puis pousse, donc publie.
- La publication Sites privée est séparée et n’est pas mise à jour par GitHub. Ne pas supprimer `.openai/hosting.json` : il contient l’identifiant Sites nécessaire à ces publications.
- `npm run check` ne vérifie que la syntaxe de `dist/app.js` ; les tests complets se lancent avec `node check.mjs`.
