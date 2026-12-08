# Simulation de la propagation d'un éclair

Simulation en Python de la propagation d'un éclair entre un nuage et le sol sur une grille 2D. À chaque étape, le potentiel électrique est recalculé autour du canal déjà formé, puis l'éclair avance vers un voisin choisi au hasard, avec une probabilité qui dépend du potentiel. Le résultat est affiché dans une animation Matplotlib.

## Modèle


https://github.com/user-attachments/assets/75336fbb-0e8a-4d81-ab7d-7bcc36cb7775



La grille $n \times n$ (par défaut $n = 100$) représente l'espace entre le nuage et le sol :

- **Nuage** (ligne du haut) : potentiel $\varphi = 0$
- **Sol** (ligne du bas) : potentiel $\varphi = 1$
- **Bords gauche et droit** : conditions de Neumann (pas de flux)
- **Canal de l'éclair** : potentiel $\varphi = 0$, comme le nuage

À chaque étape :

1. On résout l'équation de Laplace $\Delta \varphi = 0$ dans l'espace libre. Le laplacien discret est une matrice creuse (format CSR) et le système est résolu par **gradient conjugué**, avec le potentiel précédent comme point de départ.
2. Parmi les cases voisines du canal, on en choisit une avec la probabilité

$$p_k = \frac{\varphi_k^{\,\eta}}{\sum_j \varphi_j^{\,\eta}}$$

où $\eta$ est la variable `o` du code (1,5 par défaut).

3. La case choisie rejoint le canal et on recommence, jusqu'à toucher le sol ou être bloqué.

C'est une variante du modèle de claquage diélectrique de Niemeyer, Pietronero et Wiesmann (1984). Plus $\eta$ est grand, plus l'éclair est direct. Plus il est petit, plus il se ramifie de façon diffuse.

## Prérequis

- Python 3.8 ou plus récent
- **SciPy 1.12 ou plus récent** (le paramètre `rtol` de `cg` n'existe pas avant)

```bash
pip install numpy scipy matplotlib
```

## Utilisation

```bash
python nom_du_fichier.py
```

Le calcul de tout l'éclair est fait avant l'animation, donc la fenêtre s'ouvre après un temps d'attente. L'animation montre ensuite le potentiel et l'avancée de la pointe étape par étape.

## Paramètres modifiables

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `n` | Taille de la grille ($n \times n$) | `100` |
| `o` | Exposant $\eta$ de la probabilité de croissance | `1.5` |
| `Strike` | Point de départ de l'éclair | `[(0, n // 2)]` |
| `rtol`, `maxiter` | Précision et nombre maximal d'itérations du gradient conjugué | `1e-4`, `3000`


