# TP Traitement de Signal 2D - Traitement d'Image

## Description

Ce TP couvre les concepts fondamentaux du **traitement de signal appliqués aux images** (signaux 2D) :

- **Étape 1** : Conversion en grayscale (niveaux de gris)
- **Étape 2** : Filtrage couleur JAUNE
- **Étape 3** : Filtrage couleur BLEU
- **Étape 4** : Filtrage couleur VERT
- **Étape 5** : Filtrage couleur ROSE/MAGENTA

## Installation

### Prérequis

- Python 3.8+
- pip

### Étape 1 : Créer l'environnement virtuel

L'environnement virtuel a déjà été créé :

```bash
tp_traitement_image_env/
```

### Étape 2 : Activer l'environnement

**Sur Linux/macOS** :

```bash
source activate_env.sh
```

**Ou manuellement** :

```bash
source tp_traitement_image_env/bin/activate
```

**Sur Windows** :

```bash
tp_traitement_image_env\Scripts\activate
```

### Étape 3 : Vérifier l'installation

```bash
python -c "import cv2, numpy, matplotlib; print('✓ Toutes les dépendances sont installées')"
```

## Dépendances Installées

| Package                 | Version | Utilité                  |
| ----------------------- | ------- | ------------------------- |
| **opencv-python** | 4.12.0  | Traitement d'image        |
| **numpy**         | 2.2.6   | Calculs numériques       |
| **matplotlib**    | 3.10.8  | Visualisation             |
| **scipy**         | 1.17.0  | Traitement signal avancé |
| **scikit-image**  | 0.26.0  | Traitement image avancé  |
| **jupyter**       | 1.1.1   | Notebooks interactifs     |
| **jupyterlab**    | 4.5.1   | Interface JupyterLab      |

## Lancer le TP

### Option 1 : Jupyter Notebook (Recommandé)

```bash
# Activer l'environnement
source activate_env.sh

# Lancer Jupyter Notebook
jupyter notebook TP_Traitement_Image.ipynb
```

### Option 2 : JupyterLab

```bash
# Activer l'environnement
source activate_env.sh

# Lancer JupyterLab
jupyter lab
```

### Option 3 : IPython interactif

```bash
# Activer l'environnement
source activate_env.sh

# Lancer IPython
ipython
```

## Structure des Fichiers

```
devoir/
├── TP_Traitement_Image.ipynb          # Notebook principal (à exécuter)
├── oscar-de-la-lanza-CBh805joElc-unsplash.jpg  # Image source
├── tp_traitement_image_env/           # Environnement virtuel
├── requirements.txt                   # Dépendances
├── activate_env.sh                    # Script d'activation
└── README.md                          # Ce fichier
```

## Contenu du TP

### Étape 1 : Conversion Grayscale

- Conversion RGB → Niveaux de gris
- Formule : Gray = 0.299*R + 0.587*G + 0.114*B
- Affichage comparatif + histogramme

### Étape 2 : Filtrage Couleur JAUNE

- Espace HSV (Hue 15-35)
- Création masque binaire
- Images filtrées (couleur + grayscale)

### Étape 3 : Filtrage Couleur BLEU

- Espace HSV (Hue 100-130)
- Détection pixels bleus
- Visualisation résultats

### Étape 4 : Filtrage Couleur VERT

- Espace HSV (Hue 40-80)
- Extraction feuillage
- Analyse statistique

### Étape 5 : Filtrage Couleur ROSE/MAGENTA

- Espace HSV (Hue 130-170)
- Détection fleurs roses
- Comparaison tous les filtres

### Sections Supplémentaires

- **Résumé Comparatif** : Tableau 3×5 (originale + 4 filtres)
- **Concepts Théoriques** : Lien traitement signal ↔ traitement image
- **Exercices** : Filtres personnalisés, combinaison filtres, histogrammes HSV
- **Conclusion** : Applications pratiques

## Concepts Clés

### Traitement de Signal 2D

- **Réduction de dimensionnalité** : RGB (3D) → Grayscale (1D)
- **Filtrage spatial** : Seuillage en 3D (HSV)
- **Masquage** : Extraction pixels d'intérêt
- **Analyse statistique** : Histogrammes, moyenne, variance

### Espace HSV vs RGB

- **HSV** : Meilleur pour filtrage couleur (séparation teinte/saturation/luminosité)
- **RGB** : Meilleur pour affichage
- **Transformation** : Linéaire entre espaces

### Applications Pratiques

- Détection d'objets par couleur
- Segmentation d'image
- Reconnaissance de motifs
- Contrôle qualité industriel

## Conseils d'Utilisation

1. **Exécuter cellule par cellule** : Permet de voir les résultats progressivement
2. **Modifier les plages HSV** : Expérimenter avec différentes couleurs
3. **Combiner les filtres** : Utiliser OR/AND pour combiner masques
4. **Analyser les histogrammes** : Comprendre la distribution des couleurs

## Dépannage

### Erreur : "Module not found"

```bash
# Vérifier que l'environnement est activé
which python  # Doit montrer le chemin du venv

# Réinstaller les dépendances
pip install -r requirements.txt
```

### Erreur : "Image not found"

```bash
# Vérifier que l'image est dans le même répertoire
ls oscar-de-la-lanza-CBh805joElc-unsplash.jpg
```

### Jupyter ne démarre pas

```bash
# Vérifier le port (par défaut 8888)
jupyter notebook --port 8889
```

## Ressources Supplémentaires

- **OpenCV Documentation** : https://docs.opencv.org/
- **NumPy Guide** : https://numpy.org/doc/
- **Matplotlib Tutorials** : https://matplotlib.org/stable/tutorials/
- **SciPy Signal Processing** : https://docs.scipy.org/doc/scipy/reference/signal.html

## Exercices Proposés

1. **Créer un filtre personnalisé** : Extraire une couleur spécifique (ex: orange)
2. **Combiner plusieurs filtres** : Utiliser OR/AND pour combiner masques
3. **Analyse d'histogramme** : Identifier les couleurs dominantes
4. **Morphologie** : Appliquer dilatation/érosion sur masques
5. **Détection de contours** : Utiliser Canny edge detection

## Objectifs d'Apprentissage

À la fin de ce TP, vous devez comprendre :

- ✓ Conversion entre espaces couleur (RGB, HSV, Grayscale)
- ✓ Filtrage spatial et seuillage
- ✓ Masquage et opérations booléennes
- ✓ Analyse statistique d'images
- ✓ Lien entre traitement signal 1D et 2D
# 2D_Signal_Processing_-_Image_Processing
