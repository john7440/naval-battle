# Bataille navale

Jeu de bataille navale en console, en Python. Le but est de couler les cinq bateaux d’une flotte cachée sur une grille de 10 × 10.

## Installation

Python 3 et pandas sont nécessaires. Depuis la racine du dépôt, dans un environnement virtuel activé :

```bash
python -m pip install pandas
python main.py
```

## Comment jouer

- Saisissez une coordonnée, par exemple `B2` ou `J10`. Les colonnes vont de `A` à `J` et les lignes de `1` à `10`.
- Les tirs déjà joués sont refusés. Après chaque nouveau tir, la grille et le nombre de bateaux restants sont affichés.
- Saisissez `quit` pour quitter. Ne validez pas une saisie vide : la version actuelle ne la gère pas.

| Symbole | Signification |
| --- | --- |
| `~` | Case non jouée |
| `X` | Bateau touché |
| `O` | Tir manqué |
| `█` | Bateau coulé |

## Structure

- [`main.py`](main.py) démarre la partie.
- [`game.py`](game.py) gère les tirs, la victoire et le placement fixe des bateaux.
- [`grid.py`](grid.py) représente la grille avec un `DataFrame` pandas.
- [`boats.py`](boats.py) suit les touches reçues par chaque bateau.
