# Projet
## Présentation
Pokémon est un jeu vidéo au tour par tour où deux joueurs se battent avec chacun leurs équipe de 6 Pokémon des créatures avec des pouvoirs.

Le jeu est devenue tellement populaire qu'il y a plusieurs tournois régionaux et internationaux qui sont organisés. 

En effet il se trouve que ce jeu est très complexe, avec:

chaque équipe contenant **6 Pokémons**:
- chaque Pokémons:
    - a jusqu'à **deux types**
    - des statistique unique à leur espèce
        - dont ils doivent choisir des **Individual values (IV)**
        - dont ils doivent aussi choisir des **Efforts Values (EV)**
        - dont ils doivent aussi choisir une nature qui change de **plus ou moins 10 %**
    - un **niveau** allant de **1 à 100**
    - un **set d'attaques** unique à leur espèce
        - dont ils doivent choisir **4 attaques**, avec chaque attaque ayant:
            - Sa propre **puissance** de dégâts
            - Sa propre **précision**
            - Son propre **effet secondaire** s'il y en a
    - Plusieurs **talents** dont ils doivent en choisir 1
    - **un objet** à leur donner
    - Potentiellement **une forme** aussi

Et tout ceci n'est qu'avant la partie, au début de la partie et pendant il faut aussi choisir **qui on envoie**, quelles **attaques utiliser** ou si il faut **changer de pokémon**, et quelles **cibles** choisir, sachant que le format des tournois est du **2 Pokémon contre 2 Pokémon**.

Pour s'entraîner la communauter à développer un site Internet permettant de jouer ensemble et de créer leur propre équipe: [Pokémon Showdown](https://play.pokemonshowdown.com).

---

## Objectif du projet
Prédire **à l’avance** qui va gagner un match Pokémon **uniquement à partir des compositions d’équipes** (et des informations disponibles avant le battle).

➡️ C’est un projet de **classification binaire** (win / loss).

---

## Sources de données
- **Pokémon Showdown replays** : récupération des replays partagés via requêtes.
- **PokéAPI** : récupération d’informations sur les Pokémon (types, stats de base, etc.).

---

## Structure du dépôt (fichiers importants)
- [`import_prepocessing.ipynb`](./import_prepocessing.ipynb)
  Téléchargement / parsing des replays + jointure avec les infos PokéAPI + création du dataset brut.

- [`processing_transformation.ipynb`](./processing_transformation.ipynb)  
  Feature engineering / transformation des données (one-hot, agrégations, STAB coverage, etc.) et préparation des features finales.

- [`Machine_learning_code.ipynb`](./Machine_learning_code.ipynb)  
  Entraînement et comparaison de plusieurs modèles (ML + DL) avec métriques (log loss, AUC, Brier, accuracy).


---

## Comment exécuter le projet
Vous pouvez directement regarder le fichier `Machine_learning_code.ipynb` car les données ont été préparé à l'avance, sinon, vous pouvez regardez les autre fichier, toute les étapes longues ont été mise en commentaire et remplacer par de la lecture de fichier avec le travail accompli. 

Mais sinon voici l'ordre:
1) Ouvrir et exécuter `import_prepocessing.ipynb`  
   Objectif : construire le dataset à partir des replays + infos PokéAPI.

2) Ouvrir et exécuter `processing_transformation.ipynb`  
   Objectif : transformer / enrichir les features et produire la version “ready for training”.

3) Ouvrir et exécuter `Machine_learning_code.ipynb`  
   Objectif : entraîner les modèles et comparer les performances.

---

## Feature engineering (résumé de ce qui est fait)
### 1) Encodages / agrégations “équipe”
Les features finales incluent notamment :
- encodage des **types** (one-hot)
- agrégations statistiques au niveau équipe (moyenne / min / max / écart-type) sur :
  - HP
  - Attack
  - Defense
  - Special Attack
  - Special Defense
  - Speed
- features de différence / comparaison entre équipes (ex : `difference_rating`, etc.)

### 2) Features “viabilité / potentiel”
Le preprocessing inclut aussi des indicateurs de potentiel (ex : synergies / mécaniques spécifiques), par exemple :
- indicateurs liés à des rôles/mécaniques (ex : Trick Room, Prankster, etc.)
- prise en compte de certains cas “spéciaux” (formes / particularités)

### 3) STAB coverage & matchups (processing_transformation.ipynb)
Ajout de features liées à la couverture STAB :
- présence d’un type offensif dans l’équipe
- couverture STAB contre les types adverses
- calcul vectorisé “team STAB vs opponent types”

### 4) Symétrie P1 / P2
Le notebook de processing inclut une fonction `invert_matchup` (inversion P1/P2) pour traiter le fait que “p1” et “p2” ne devraient pas influencer l’apprentissage en soi.

---

## Split train/val/test (point important)
Dans `Machine_learning_code.ipynb`, la séparation des données utilise un split groupé (`GroupShuffleSplit`) basé sur `log_id`.  
➡️ Objectif : éviter que des éléments trop proches d’un même replay se retrouvent en train et en test (risque de fuite).

---

## Modèles entraînés + résultats (issus du notebook ML)
Les métriques reportées sont : **log loss**, **ROC AUC**, **Brier score**, **accuracy**.

|                     |   Accuracy |   Precision |   Recall |       F1 |   ROC-AUC |   Log loss |
|:--------------------|-----------:|------------:|---------:|---------:|----------:|-----------:|
| Logistic Regression |   0.561247 |    0.561247 | 0.561247 | 0.561247 |  0.585117 |   0.681083 |
| Random Forest       |   0.56353  |    0.564008 | 0.5598   | 0.561896 |  0.58775  |   0.68293  |
| LightGBM            |   0.564365 |    0.564279 | 0.565033 | 0.564656 |  0.590966 |   0.679431 |
| Neural Network      |   0.566314 |    0.565562 | 0.572049 | 0.568787 |  0.592272 |   0.679246 |

Notes (observations déjà présentes dans le notebook) :
- Les performances restent modestes (AUC ≈ 0.60), cohérent avec une **limitation d’information** : on ne modélise pas les movesets, items, EV/IV, lead choices, etc.

---

## Conclusion finale

Ce projet a montré qu’il est possible d’extraire des prédictions pertinentes à partir d’informations strictement pré-battle dans un environnement compétitif complexe comme Pokémon Showdown, mais également que ces signaux restent intrinsèquement limités.

Les modèles basés sur des arbres (Random Forest et LightGBM) se sont révélés les plus adaptés à ce cadre. L’analyse SHAP a confirmé que les prédictions reposent principalement sur des facteurs relatifs — en particulier la différence de rating entre les joueurs et les statistiques offensives agrégées des équipes (vitesse, attaque spéciale et attaque).

À l’inverse, le réseau de neurones dense a montré des performances similaires mais une explicabilité nettement plus faible. Les valeurs SHAP associées à l’ANN sont peu stables et fortement dispersées, ce qui indique que le modèle peine à exploiter efficacement des features tabulaires agrégées et peu informatives. (Bien) Ce constat illustre une limite bien connue des réseaux de neurones sur ce type de données et renforce l’intérêt des modèles à base d’arbres dans ce contexte.

### Limites
La principale limite du projet ne réside donc pas dans les algorithmes utilisés, mais dans la nature des données disponibles. De nombreux déterminants clés des matchs Pokémon — tels que les objets, talents, EV/IV, movesets complets, choix de lead et décisions en cours de partie — ne sont pas accessibles ou exploitables ici. Ces absences imposent un plafond naturel aux performances atteignables.


## Conformité au cahier des charges (Projet_final.pdf)
Le cahier des charges demande explicitement (entre autres) :
- pipeline ML clair + preprocessing cohérent
- plusieurs modèles ML obligatoires (régression/logistique, KNN, Decision Tree, Random Forest, SVM)
- tuning hyperparamètres (GridSearch/RandomSearch) avec comparaison avant/après
- explicabilité (SHAP summary + local)
- un modèle Deep Learning simple + analyse des courbes de loss (overfitting)

---

## Limites principales (dans l’état actuel)
- Les features sont majoritairement **agrégées** (stats, types, ratings) : beaucoup d’informations déterminantes restent absentes :
  - EV/IV, natures
  - items / abilities exacts
  - movesets
  - leads, décisions, matchups dynamiques
- Cela limite mécaniquement le plafond de performance.

---

## Annexe — Description des features utilisées (résumé)

Les features finales sont organisées par grandes familles logiques.
Le détail exhaustif des colonnes est disponible dans le notebook
`processing_transformation.ipynb`.

### 1) Features de rating
- `rating_p1`, `rating_p2` : rating des joueurs
- `difference_rating` : différence de rating entre les deux joueurs

### 2) Statistiques d’équipe (agrégées)
Pour chaque statistique de base (HP, Attack, Defense, Special Attack, Special Defense, Speed) :
- moyenne (`_mean`)
- maximum (`_max`)
- minimum (`_min`)
- écart-type (`_std`)
calculées séparément pour `team_p1` et `team_p2`.

### 3) Features de différence inter-équipes
- `difference_*` : différence entre les agrégats de team_p1 et team_p2
(ex : `difference_special-attack_mean`, `difference_speed_max`, etc.)

### 4) Couverture de types (STAB)
- indicateurs binaires de présence de types offensifs
- indicateurs de couverture STAB contre les types adverses

### 5) Indicateurs spécifiques / mécaniques
- indicateurs liés à certaines mécaniques (ex : Trick Room, rôles particuliers)
- gestion de formes spéciales lorsque pertinentes

---


## TODO (prochaines étapes prioritaires)
1) Ajouter les modèles obligatoires : KNN, Decision Tree, Random Forest, SVM  
2) Ajouter un tuning (GridSearchCV ou RandomizedSearchCV) sur au moins 1 modèle et comparer avant/après  
3) Ajouter SHAP (summary + local) sur un modèle compatible (ex : LightGBM)  
4) Ajouter la partie “DL analysis” : courbes loss/val_loss + discussion sur overfitting et régularisation  
5) (Optionnel) Ajouter une analyse d’erreurs (threshold, calibration, confusion matrix)

---