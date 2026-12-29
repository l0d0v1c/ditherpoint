# Image en points

Convertit une image en texte fait de points de tailles différentes (`.` `·` `•` `●`), de braille ou de tes propres caractères.

**[Essayer la démo en ligne](https://l0d0v1c.github.io/ditherpoint/)**

![Exemple en mode Points](docs/points.png)

Tout se passe dans le navigateur : aucune image n'est envoyée, il n'y a ni installation ni compilation.

## Utilisation

Ouvre `index.html` dans un navigateur, puis ouvre, dépose ou colle une image. Le résultat se copie en texte ou se télécharge en `.txt` ou `.png`.

Le texte garde ses proportions dans une police à chasse fixe, avec l'interligne affiché sous l'image. Pour un terminal ou un bloc de code, règle l'interligne vers 1,2 avant de copier.

## Mettre en ligne avec GitHub Pages

Dans le dépôt : **Settings → Pages → Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`.

## Principe

1. L'image est réduite à une grille, une case par caractère, et ses niveaux sont étalés.
2. Chaque caractère est dessiné puis mesuré : part de la case couverte (son encre) et répartition dans 2 × 3 sous-zones.
3. Pour chaque case, le caractère retenu est le plus proche en ton et, selon le réglage « Suivi des contours », en forme.
4. L'erreur restante est répartie sur les cases voisines (Floyd-Steinberg ou Atkinson). Le mode Bayer utilise plutôt un seuil ordonné.

Le tramage est nécessaire car Unicode offre peu de tailles de points. Encre mesurée dans DejaVu Sans Mono, pour une case de hauteur normale :

| Caractère | Encre |
|---|---|
| `.` `·` | 3 % |
| `•` | 11 % |
| `○` | 17 % |
| `●` | 47 % |

En braille, chaque caractère porte 2 × 4 points allumés ou éteints, ce qui donne le rendu le plus fin.

![Exemple en braille](docs/braille.png)

## Ajouter un jeu de caractères

Dans `index.html`, ajoute une entrée à `SETS` et une `<option>` de même valeur au menu `#set`. L'ordre des caractères n'a pas d'importance, l'encre est mesurée.

## Crédits

- Police [DejaVu Sans Mono](https://dejavu-fonts.github.io/), incluse dans `fonts/` avec sa licence.
- Police d'interface Familjen Grotesk, chargée depuis Google Fonts (une police système la remplace hors ligne).
- Inspiré par [Dithertron](https://8bitworkshop.com/dithertron/).
