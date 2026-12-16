# Mathématiques en seconde, en jouant 🎓

Des cours interactifs pour explorer le **programme de mathématiques de seconde** en manipulant, en dessinant et en jouant : on bouge des curseurs, on attrape des points, on lance des milliers de dés et on programme une tortue.

Chaque cours est un notebook Jupyter qui s'exécute **entièrement dans le navigateur** grâce à [notebook.link](https://notebook.link) (JupyterLite + xeus-python) : rien à installer.

### 👉 [Ouvrir le sommaire des cours](https://notebook.link/github/martinRenou/math_class/specta/?path=index.ipynb)

> 💡 Au premier chargement, patientez quelques secondes que Python démarre dans le navigateur.

## Les cours

### 🔢 Nombres et calculs

| | Cours | Au programme |
|:---:|---|---|
| 🔢 | [**Les nombres**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_nombres.ipynb) | Ensembles ℕ, ℤ, 𝔻, ℚ, ℝ (jeu de rangement), intervalles, valeur absolue, crible d'Ératosthène, diviseurs en rectangles, puissances de dix |
| ⚖️ | [**Le calcul littéral**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_calcul.ipynb) | Double distributivité en aires, identités remarquables animées, balance des équations, inéquations, tableaux de signes |

### 🎛️ Fonctions

| | Cours | Au programme |
|:---:|---|---|
| 🎛️ | [**Les fonctions**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_fonctions.ipynb) | Image et antécédent, fonctions affines et du second degré, transformations de courbes, tangente et nombre dérivé, défi « retrouvez la parabole » |

### 🧭 Géométrie

| | Cours | Au programme |
|:---:|---|---|
| 🧭 | [**Les vecteurs**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_vecteurs.ipynb) | Translations, relation de Chasles, colinéarité et déterminant, milieu et distance, équations de droites, systèmes, chasse au trésor |

### 📊 Statistiques et probabilités

| | Cours | Au programme |
|:---:|---|---|
| 📊 | [**Les statistiques**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_statistiques.ipynb) | Moyenne comme point d'équilibre, médiane, quartiles et boîte à moustaches, écart-type, évolutions successives |
| 🎲 | [**Les probabilités**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_probabilites.ipynb) | Événements, loi des grands nombres, somme de deux dés, planche de Galton, échantillonnage |

### 🐢 Algorithmique et programmation

| | Cours | Au programme |
|:---:|---|---|
| 🐢 | [**La programmation**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_algorithmique.ipynb) | Une tortue pilotée en Python, boucles `for` et étoiles, conditions et dichotomie, boucle `while` et algorithmes de seuil |

### 🚀 Pour aller plus loin

| | Cours | Au programme |
|:---:|---|---|
| 🪜 | [**Les suites**](https://notebook.link/github/martinRenou/math_class/specta/?path=cours_suites.ipynb) | Suites arithmétiques et géométriques, balle qui rebondit, pliage jusqu'à la Lune, toile d'araignée, spirale de Fibonacci *(avant-goût de la première)* |

## Sous le capot

Les cours utilisent [ipywidgets](https://github.com/jupyter-widgets/ipywidgets) pour les curseurs et boutons, [bqplot](https://github.com/bqplot/bqplot) pour les graphiques et [ipycanvas](https://github.com/jupyter-widgets-contrib/ipycanvas) pour les dessins interactifs et les animations. L'environnement est décrit dans [`environment.yml`](environment.yml).

Pour les utiliser en local :

```bash
micromamba create -n math-class -c conda-forge python jupyterlab ipywidgets bqplot ipycanvas numpy
micromamba activate math-class
jupyter lab index.ipynb
```
