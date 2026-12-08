# Algo – Exercices d'algorithmique en JavaScript

Petits exercices d'algorithmique en JavaScript, sous forme de simulations aléatoires dont le déroulement s'affiche dans la console du navigateur. Chaque dossier contient un exercice indépendant.

| Dossier | Ce que fait l'exercice |
|---|---|
| `Pokemon/` | Combat entre deux « Pokémon » (classe `Pokemon` avec attaque, défense, PV et chance). À chaque tour, la chance décide qui attaque, jusqu'à ce que l'un des deux tombe à 0 PV. |
| `Taxi/` | John traverse 30 feux rouges en taxi. À chaque feu, une musique est tirée au hasard ; s'il tombe sur la musique qu'il déteste, il perd de la santé et change de musique. On affiche s'il arrive à destination et combien de changements il a faits. |
| `Tueur/` | Un tueur (Jason) affronte 5 survivants générés avec des probabilités de mourir, d'esquiver ou d'infliger des dégâts. La simulation continue jusqu'à la mort du tueur ou de tous les survivants. |
| `Valorant/` | Simulation de manches entre attaquants et défenseurs inspirée de Valorant (duels aléatoires, joueurs éliminés, manches gagnées). Une vidéo d'explication est liée dans `Valorant/README.md`. |

## Technologies

- JavaScript (ES6, classes, boucles, `Math.random`)
- HTML (une page vide par exercice qui charge le script)

## Lancer un exercice

Aucune installation n'est nécessaire.

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/herm09/Algo.git
   cd Algo
   ```
2. Ouvrir le `index.html` du dossier voulu (par exemple `Pokemon/index.html`) dans un navigateur.
3. Ouvrir la console du navigateur (`F12` → onglet *Console*) pour suivre la simulation. Recharger la page relance une nouvelle partie.

On peut aussi lancer un script directement avec Node.js :

```bash
node Pokemon/pokemon.js
```
