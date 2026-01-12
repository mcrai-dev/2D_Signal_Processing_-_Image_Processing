# TP : Traitement de Signal 2D - Traitement d'Image

## Description Complète du Devoir

---

## **Vue d'Ensemble**

Ce travail pratique (TP) applique les concepts fondamentaux du **traitement de signal** à l'analyse et au filtrage d'images numériques. L'objectif est de comprendre comment les techniques de traitement de signal 1D s'étendent au domaine 2D (images) et comment les filtres spectraux peuvent être utilisés pour extraire des informations spécifiques d'une image.

**Durée estimée** : 2-3 heures
**Niveau** : Licence 2 - Traitement de Signal
**Prérequis** : Concepts de base du traitement de signal, filtrage, analyse spectrale

---

## **Objectifs Pédagogiques**

À la fin de ce TP, l'étudiant sera capable de :

1. **Comprendre la réduction dimensionnalité** : Convertir une image RGB 3D en grayscale 1D
2. **Analyser les espaces couleur** : Comprendre les différences entre RGB et HSV
3. **Appliquer le filtrage spectral** : Utiliser des seuillages 3D pour extraire des couleurs
4. **Visualiser le traitement de signal** : Voir les courbes de réponse des filtres côte à côte avec les résultats
5. **Interpréter les histogrammes** : Analyser la distribution spectrale des pixels filtrés
6. **Combiner théorie et pratique** : Lier les concepts mathématiques aux résultats visuels

---

## **Concepts Théoriques Couverts**

### **1. Réduction Dimensionnalité (Étape 1)**

**Concept Signal** : Passage d'un signal multi-canal à un signal mono-canal

**Formule Mathématique** :

```
Gray(x,y) = 0.299·R(x,y) + 0.587·G(x,y) + 0.114·B(x,y)
```

**Interprétation** :

- Réduction de 3D (RGB) à 1D (Intensité)
- Compression de données : 3× moins de mémoire
- Poids différents : G > R > B (sensibilité oeil humain)
- Équivalent signal : Réduction bande passante

**Visualisation** :

- Canaux R, G, B séparés
- Histogrammes de chaque canal
- Résultat grayscale combiné

---

### **2. Analyse Spectrale en Espace HSV (Étape 2)**

**Concept Signal** : Séparation de la teinte, saturation et luminosité

**Espace HSV** :

- **H (Hue)** : 0-180 → Teinte (couleur pure)
- **S (Saturation)** : 0-255 → Pureté de la couleur
- **V (Value)** : 0-255 → Luminosité/Éclairage

**Avantages vs RGB** :

- Séparation couleur/luminosité
- Robuste aux variations d'éclairage
- Meilleur pour le filtrage couleur
- Équivalent signal : Décomposition fréquentielle

**Visualisation** :

- Canaux H, S, V séparés
- Histogrammes de distribution spectrale
- Identification des couleurs dominantes

---

### **3. Filtrage par Masque - Seuillage 3D (Étapes 3-6)**

**Concept Signal** : Filtre passe-bande multi-dimensionnel

**Opération Mathématique** :

```
Masque(x,y) = 1  si (H,S,V) ∈ [H_min, H_max] × [S_min, S_max] × [V_min, V_max]
Masque(x,y) = 0  sinon
```

**Interprétation Signal** :

- Seuillage 3D en espace HSV
- Équivalent : Filtre passe-bande fréquentiel
- Résultat : Masque binaire (0 ou 255)
- Application : Extraction pixels d'intérêt

**Courbes de Réponse du Filtre** :

- Filtre Hue : Fenêtre rectangulaire sur la teinte
- Filtre Saturation : Seuil bas (passe-haut)
- Filtre Value : Seuil bas (passe-haut)

---

### **4. Masquage Spatial (Opération Bitwise AND)**

**Concept Signal** : Fenêtrage spatial par multiplication

**Opération Mathématique** :

```
Image_Filtrée(x,y) = Image_Originale(x,y) × Masque(x,y)
```

**Interprétation Signal** :

- Multiplication temporelle (signal 1D) → Multiplication spatiale (image 2D)
- Fenêtrage : Isoler pixels d'intérêt
- Résultat : Image contenant uniquement la couleur cible

---

### **5. Fusion Couleur + Grayscale (Visualisation Améliorée)**

**Concept Signal** : Superposition de deux signaux

**Opération Mathématique** :

```
Résultat(x,y) = Couleur(x,y)  si Masque(x,y) = 1
Résultat(x,y) = Grayscale(x,y) si Masque(x,y) = 0
```

**Avantages** :

- Mise en évidence de la couleur cible
- Contexte grayscale pour orientation
- Meilleure compréhension visuelle du filtrage

---

## **Structure du Notebook**

### **Étape 1 : Conversion Grayscale**

- **Entrée** : Image RGB originale
- **Traitement** : Réduction dimensionnalité
- **Sortie** : Image grayscale
- **Visualisation** : Canaux RGB + Histogrammes

### **Étape 2 : Analyse Spectrale HSV**

- **Entrée** : Image RGB
- **Traitement** : Conversion RGB → HSV
- **Sortie** : Canaux H, S, V séparés
- **Visualisation** : Canaux HSV + Histogrammes spectraux

### **Étapes 3-6 : Filtrage Couleur (Jaune, Bleu, Vert, Rose)**

Pour chaque couleur, le notebook affiche :

**Ligne 1 - Courbes de Traitement de Signal** :

- Courbe Filtre Hue (avec plage min/max)
- Courbe Filtre Saturation (avec seuil)
- Courbe Filtre Value (avec seuil)
- Masque Binaire (résultat seuillage 3D)

**Ligne 2 - Images Filtrées** :

- Image Originale
- Image Filtrée (Fond Noir)
- Image Filtrée (Fond Grayscale)

**Ligne 3 - Histogrammes des Pixels Détectés** :

- Histogramme Hue (distribution teinte)
- Histogramme Saturation (distribution pureté)
- Histogramme Value (distribution luminosité)

---

## **Plages de Filtrage Optimisées**

| Couleur         | Hue     | Saturation | Value  | Justification                            |
| --------------- | ------- | ---------- | ------ | ---------------------------------------- |
| **Jaune** | 10-40   | 30-255     | 50-255 | Capture jaune clair, doré, pâle        |
| **Bleu**  | 90-140  | 20-255     | 50-255 | Capture bleu ciel, cyan, pâle et foncé |
| **Vert**  | 35-85   | 20-255     | 30-255 | Capture vert clair, lime, très foncé   |
| **Rose**  | 120-180 | 20-255     | 50-255 | Capture rose, magenta, rouge-rose, pâle |

**Stratégie d'Amélioration** :

1. Élargir plage Hue : Capturer plus de nuances
2. Réduire Saturation min : Inclure couleurs pâles/désaturées
3. Réduire Value min : Inclure couleurs très foncées

---

## **Correspondance Signal 1D ↔ Image 2D**

| Signal 1D           | Image 2D (Signal 2D) |
| ------------------- | -------------------- |
| Amplitude           | Intensité pixel     |
| Fréquence          | Teinte (Hue)         |
| Filtre passe-bande  | Seuillage HSV        |
| Fenêtrage temporel | Masquage spatial     |
| Histogramme fréq.  | Histogramme Hue      |
| Convolution 1D      | Convolution 2D       |
| FFT 1D              | FFT 2D               |

---

## **Questions de Réflexion**

1. **Pourquoi les poids RGB sont-ils différents (0.299, 0.587, 0.114) ?**

   - Réponse : Sensibilité différente de l'oeil humain aux couleurs
2. **Pourquoi utiliser HSV au lieu de RGB pour le filtrage couleur ?**

   - Réponse : Séparation couleur/luminosité, robustesse à l'éclairage
3. **Quel est l'équivalent signal d'un masque binaire ?**

   - Réponse : Fenêtrage (multiplication par une fenêtre rectangulaire)
4. **Comment interpréter un histogramme Hue concentré ?**

   - Réponse : Couleurs homogènes dans l'image
5. **Pourquoi afficher le fond grayscale au lieu du noir ?**

   - Réponse : Meilleure mise en évidence et contexte spatial

---

## **Résultats Attendus**

### **Statistiques de Détection**

Pour l'image fournie, les résultats typiques sont :

| Couleur | Pixels Détectés | Pourcentage |
| ------- | ----------------- | ----------- |
| Jaune   | ~50,000-100,000   | 2-5%        |
| Bleu    | ~30,000-60,000    | 1-3%        |
| Vert    | ~200,000-400,000  | 10-20%      |
| Rose    | ~20,000-50,000    | 1-3%        |

**Note** : Les pourcentages varient selon l'image et les plages de filtrage

---

## **Guide d'Utilisation**

### **Installation**

1. Créer un environnement virtuel :

```bash
python3 -m venv tp_traitement_image_env
source tp_traitement_image_env/bin/activate
```

2. Installer les dépendances :

```bash
pip install -r requirements.txt
```

3. Lancer Jupyter :

```bash
jupyter notebook TP_Signal_2D_Final.ipynb
```

### **Exécution**

- Exécuter les cellules dans l'ordre
- Observer les courbes, images et histogrammes
- Modifier les plages de filtrage pour explorer

### **Modifications Possibles**

- Ajuster les plages Hue, Saturation, Value
- Tester sur d'autres images
- Ajouter de nouvelles couleurs
- Combiner plusieurs filtres

---

## **Ressources et Références**

### **Concepts Mathématiques**

- Traitement de signal 1D : Filtrage, fenêtrage, FFT
- Traitement d'image 2D : Convolution, filtrage spatial
- Espaces couleur : RGB, HSV, LAB

### **Bibliothèques Python**

- **OpenCV (cv2)** : Traitement d'image
- **NumPy** : Opérations matricielles
- **Matplotlib** : Visualisation

### **Lectures Recommandées**

- Digital Image Processing (Gonzalez & Woods)
- Signal Processing Fundamentals
- OpenCV Documentation

---

## **Critères d'Évaluation**

| Critère                                                  | Points |
| --------------------------------------------------------- | ------ |
| Compréhension concepts traitement signal                 | 30%    |
| Qualité visualisations (courbes + images + histogrammes) | 25%    |
| Précision filtrage couleur                               | 20%    |
| Analyse et interprétation résultats                     | 15%    |
| Clarté et documentation                                  | 10%    |

---

## **Compétences Acquises**

À la fin de ce TP, vous aurez acquis :

✓ Compréhension du traitement de signal appliqué aux images
✓ Maîtrise des espaces couleur (RGB, HSV)
✓ Capacité à concevoir et appliquer des filtres spectraux
✓ Compétences en visualisation de données scientifiques
✓ Analyse critique des résultats de traitement
✓ Programmation Python pour le traitement d'image

Pour  clarification :

- Consulter la documentation du notebook
- Vérifier les commentaires dans le code
- Tester avec différentes plages de filtrage
- Analyser les histogrammes pour comprendre les résultats
