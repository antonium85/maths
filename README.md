# Maths : entraînements

Entraînements chronométrés de maths (Seconde, Première) et de NSI. Chaque entraînement est une page web statique : séries de questions générées au hasard, correction détaillée à chaque erreur, carnet d'erreurs et suivi de progression.

Ouvrir [`index.html`](index.html) : la page d'accueil permet de choisir un chapitre, un type d'exercice ou une série mixte, avec une recherche et un filtre par thème.

## Les entraînements

| Entraînement | Dossier | Thème | Types d'exercices |
|---|---|---|---|
| Second degré | [`second-degre`](second-degre/training/index.html) | Algèbre | 8 |
| Suites numériques | [`suites`](suites/training/index.html) | Analyse | 8 |
| Probabilités conditionnelles | [`probabilites-conditionnelles`](probabilites-conditionnelles/training/index.html) | Probabilités | 11 |
| Équation de droite | [`equation-droite`](equation-droite/training/index.html) | Géométrie | 11 |
| Équation de cercle | [`equation-cercle`](equation-cercle/training/index.html) | Géométrie | 10 |
| Représentation des données | [`nsi-representation-donnees`](nsi-representation-donnees/training/index.html) | NSI | 12 |

### Second degré
Discriminant · Nombre de solutions · Résoudre · Somme et produit · Racine évidente · Sommet et forme canonique · Signe et inéquations · Problème type bac

### Suites numériques
Calculer un terme · Suite arithmétique · Suite géométrique · Arithmétique ou géométrique ? · Sommes de termes · Sens de variation · Modéliser une situation · Problème type bac

### Probabilités conditionnelles
Tableau d'effectifs · Traduire et calculer · Arbre pondéré · Probabilités totales · Probabilité d'une cause · Indépendance : reconnaître · Indépendance : calculer · Deux épreuves successives · Épreuves de Bernoulli · Problème type bac · Questions de cours

### Équation de droite
Lire m et p · Point sur la droite · Coefficient directeur · Équation avec un point et m · Droite passant par deux points · Lecture graphique · Parallèles et perpendiculaires · Vecteurs et équation cartésienne · Construire une équation cartésienne · Intersection de deux droites · Problème type bac

### Équation de cercle
Lire centre et rayon · Écrire l'équation · Point sur le cercle · Lecture graphique · Forme développée · Reconnaître un cercle · Cercle de diamètre [AB] · Tangente en un point · Intersections · Problème type bac

### Représentation des données (NSI)
Binaire → décimal · Décimal → binaire · Hexadécimal · Capacité sur n bits · Addition en binaire · Entiers relatifs (complément à 2) · Nombres à virgule en binaire · Flottants (IEEE-754) · Caractères : ASCII et Unicode · Python : bin, hex, int, ord, chr · Problème type bac · Questions de cours

## Fonctionnement

- **Niveaux** : facile, moyen, difficile. Séries de 5, 10 ou 15 questions, avec ou sans chrono (objectif de temps par question).
- **Corrections** : à chaque erreur, la méthode est détaillée, souvent avec un schéma (arbre, tableau surligné, parabole, repère, bits…).
- **Problème type bac** : dans chaque entraînement, un énoncé concret avec plusieurs questions enchaînées. Réponses numériques à saisir (second degré, suites, probabilités) ou un QCM par partie (droite, cercle, NSI).
- **Carnet d'erreurs et progression** : enregistrés dans le navigateur (`localStorage`), séparément pour chaque entraînement. Aucune donnée n'est envoyée nulle part.
- **Navigation** : chaque page a un bouton « Accueil ». Un lien direct vers un exercice est possible avec `?mode=<clé>&level=<niveau>&n=<nombre>` (par exemple `suites/training/index.html?mode=bac&level=moyen&n=5`).

## Structure du dépôt

```
index.html                         page d'accueil (liste des entraînements, recherche, nouveautés)
<entraînement>/training/index.html page autonome : HTML, CSS et JavaScript dans un seul fichier
```

Pas de dépendance ni d'étape de build : les pages s'ouvrent directement dans un navigateur, ou via un serveur statique (`python3 -m http.server`).

## Ajouter un entraînement

1. Créer `<dossier>/training/index.html` en reprenant la structure d'une page existante (bloc `LOGIC` avec les modes d'exercices, puis l'interface).
2. Ajouter une entrée dans la constante `TRAININGS` de [`index.html`](index.html) : dossier, titre, thème, symbole, et la liste `[clé, libellé]` des types d'exercices (les clés sont celles de `MODES` dans la page).
3. Si le thème est nouveau, l'ajouter à `CAT_ORDER`, et changer `NEWS_ID` pour faire réapparaître l'encart « Nouveau » si besoin.
