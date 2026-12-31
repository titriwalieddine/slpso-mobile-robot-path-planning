# Rapport final — Planification de trajectoire d'un robot mobile par GA, PSO et SLPSO

**Auteur :** Wali Eddine TITRI  
**Formation :** M2 Industrie du Futur et Systèmes Intelligents  
**Parcours :** Commande des Systèmes Critiques (CSC)  
**Établissement :** ENS Paris-Saclay  
**Module :** Proof of Concept (PoC)  
**Année universitaire :** 2026–2027  

---

## 1. Introduction

La planification de trajectoire constitue un problème fondamental en robotique mobile. Elle consiste à déterminer un chemin permettant à un robot de rejoindre une destination en évitant les obstacles, tout en optimisant plusieurs critères de performance.

Ce projet s'appuie sur l'article scientifique de Li et Chou (2018), intitulé :

*Path planning for mobile robot using self-adaptive learning particle swarm optimization.*

L'article propose une méthode d'optimisation par essaim particulaire avec apprentissage auto-adaptatif (SLPSO) et compare ses performances avec celles de deux algorithmes classiques : GA et PSO.

Dans le cadre du module Proof of Concept, notre travail consiste à implémenter ces trois algorithmes en Python, à générer une base de données expérimentale et à étudier la reproductibilité des résultats de l'article.

## 2. Objectifs du projet

Les principaux objectifs sont :

- Comprendre la méthodologie proposée dans l'article.
- Modéliser un environnement bidimensionnel avec obstacles.
- Implémenter les algorithmes GA, PSO et SLPSO.
- Optimiser la longueur, le risque de collision et la régularité des trajectoires.
- Générer une base de données expérimentale.
- Reproduire les principales figures de comparaison de l'article.
- Appliquer la méthode de lissage Ferguson Splines.
- Analyser les écarts entre nos résultats et les résultats publiés.
- Assurer la reproductibilité et la traçabilité du projet avec Git et GitHub.

Le périmètre du projet concerne principalement la reproduction de la section 4.3 de l'article, consacrée aux expérimentations en simulation.

## 3. Modélisation du problème

### 3.1. Environnement

L'environnement de simulation est constitué d'un espace bidimensionnel comportant plusieurs obstacles.

| Paramètre | Valeur |
|---|---|
| Dimensions de l'environnement | 12 × 12 m |
| Position initiale | (1, 1) |
| Position finale | (11, 11) |
| Nombre de points intermédiaires D | 5, 10, 15, 20, 25, 30 |
| Rayon supposé du robot | 0,18 m |

La géométrie des obstacles a été reconstruite approximativement à partir des illustrations de l'article.

Chaque trajectoire est représentée par une succession de points :

$$P = [P_0,P_1,\ldots,P_D,P_{D+1}]$$

avec :

- $P_0$ : point de départ.
- $P_{D+1}$ : point d'arrivée.
- $D$ : nombre de points intermédiaires.

Dans un repère local orienté du départ vers la destination, les coordonnées longitudinales des points intermédiaires sont fixées, tandis que leurs coordonnées transversales sont optimisées.

### 3.2. Fonction objectif

Conformément à l'équation (7) de l'article, la fonction objectif combine trois critères :

$$J(P)=w_1L(P)+w_2R(P)+w_3S(P)$$

Les coefficients de pondération sont :

$$w_1=0.6,\qquad w_2=0.3,\qquad w_3=0.1$$

La fonction objectif devient donc :

$$J(P)=0.6L(P)+0.3R(P)+0.1S(P)$$

#### Longueur de la trajectoire

La longueur correspond à la somme des distances euclidiennes entre les points successifs :

$$L(P)=\sum_{i=0}^{D}\|P_{i+1}-P_i\|$$

#### Risque de collision

Le risque de collision évalue la proximité de la trajectoire avec les obstacles.

Une trajectoire proche des obstacles présente généralement un risque plus élevé qu'une trajectoire éloignée.

Dans V05, le risque est évalué le long des segments avec un pas de référence de 0,02 m. Ce choix constitue une hypothèse de transposition numérique de la méthodologie de l'article.

#### Régularité de la trajectoire

La régularité est évaluée à partir de la somme des angles de déviation entre les segments successifs :

$$S(P)=\sum_{i=1}^{D}|\theta_i|$$

Une valeur faible correspond à une trajectoire présentant moins de changements de direction.

### 3.3. Contraintes de sécurité

Une trajectoire doit :

- Rester à l'intérieur de l'environnement.
- Éviter les obstacles.
- Prendre en compte les dimensions du robot.
- Relier le point initial au point final.

Une pénalité est appliquée aux solutions invalides pendant l'optimisation.

La validité des trajectoires finales est également vérifiée par des calculs géométriques.

## 4. Algorithmes d'optimisation

### 4.1. Genetic Algorithm (GA)

L'algorithme génétique est une méthode d'optimisation inspirée de l'évolution naturelle.

Les principales opérations sont :

1. Initialisation de la population.
2. Évaluation de la fonction objectif.
3. Sélection des individus.
4. Croisement.
5. Mutation.
6. Conservation des meilleures solutions.

| Paramètre | Valeur |
|---|---:|
| Population | 30 |
| Probabilité de croisement | 0,9 |
| Probabilité de mutation | 0,08 |
| Nombre maximal d'itérations | 150 |

La sélection par tournoi, le croisement arithmétique et la mutation gaussienne constituent des choix d'implémentation.

### 4.2. Particle Swarm Optimization (PSO)

PSO est une méthode d'optimisation basée sur le déplacement collectif de particules.

Chaque particule évolue en fonction de :

- Sa meilleure position individuelle (Pbest).
- La meilleure position globale (Gbest).
- Sa vitesse précédente.

Les équations de mise à jour sont :

$$v_i^{k+1}=\omega v_i^k+c_1r_1(pbest_i-x_i^k)+c_2r_2(gbest-x_i^k)$$

$$x_i^{k+1}=x_i^k+v_i^{k+1}$$

| Paramètre | Valeur |
|---|---:|
| Population | 30 |
| Coefficient cognitif | 2 |
| Coefficient social | 2 |
| Inertie maximale | 0,9 |
| Inertie minimale | 0,4 |
| Itérations maximales | 150 |

### 4.3. Self-adaptive Learning PSO (SLPSO)

SLPSO constitue l'algorithme principal étudié dans l'article.

Contrairement au PSO classique, SLPSO utilise quatre opérateurs d'apprentissage :

| Opérateur | Principe |
|---|---|
| A | Apprentissage à partir de la meilleure position individuelle |
| B | Apprentissage à partir du voisin le plus proche |
| C | Apprentissage à partir de la vitesse moyenne de l'essaim |
| D | Apprentissage à partir de la meilleure position globale |

Les probabilités de sélection sont initialisées à :

$$p_A=p_B=p_C=p_D=0.25$$

Elles sont ensuite adaptées en fonction du succès et du progrès des opérateurs, suivant le principe des équations (12) à (15) de l'article.

| Paramètre | Valeur |
|---|---:|
| Population | 30 |
| Inertie | 0,73 |
| Coefficient d'accélération | 1,496 |
| Fréquence d'adaptation Uf | 3 |
| Probabilité minimale | 0,01 |
| Itérations maximales | 150 |

Cette stratégie vise à améliorer l'équilibre entre exploration et exploitation de l'espace de recherche.

## 5. Démarche de réalisation et évolution des versions

Le développement du projet a été réalisé progressivement à travers cinq versions.

| Version | Travail réalisé | Limites et améliorations |
|---|---|---|
| V01 | Modélisation de l'environnement et fonctions d'évaluation | Validation préliminaire |
| V02 | Implémentation des trois algorithmes et première reproduction | Écarts importants avec l'article |
| V03 | Amélioration de l'initialisation, validation des trajectoires et Ferguson Splines | Notebook relativement volumineux |
| V04 | Simplification et réorganisation du code | Résultats encore éloignés de l'article |
| V05 | Amélioration du modèle de risque, du codage des trajectoires et des mécanismes d'optimisation | Version finale, reproduction numérique partielle |

La progression entre les versions ne concerne donc pas uniquement la réduction du nombre de lignes de code, mais également l'amélioration de la méthodologie scientifique.

V05 est retenue comme version finale.

## 6. Base de données expérimentale

### 6.1. Génération des données

L'article ne fournit pas, dans les documents disponibles, une base de données brute complète permettant de reproduire directement les résultats.

Une nouvelle base de données expérimentale a donc été générée à partir de notre implémentation Python.

### 6.2. Configuration expérimentale

| Paramètre | Valeur |
|---|---|
| Algorithmes | GA, PSO, SLPSO |
| Dimensions D | 5, 10, 15, 20, 25, 30 |
| Nombre de répétitions par configuration | 50 |
| Taille de population | 30 |
| Graines aléatoires | 42 à 91 |
| Itérations maximales | 150 |
| Seuil d'amélioration | 1 % sur 10 itérations |

Le nombre total d'expériences indépendantes est :

$$N=3\times6\times50=900$$

La politique ArticleStop est utilisée pour l'analyse principale, conformément au critère d'arrêt présenté dans l'article.

Un second résultat à 150 itérations est conservé dans la base à titre complémentaire. Les 1800 enregistrements correspondent donc à 900 optimisations indépendantes.

### 6.3. Structure de la base de données

| Variable | Description |
|---|---|
| Algorithm | Algorithme utilisé |
| Dimension | Nombre de points intermédiaires |
| Seed | Graine aléatoire |
| Fitness | Coût global |
| Length | Longueur de la trajectoire |
| Risk | Risque de collision |
| Smoothness | Somme des angles de déviation |
| Valid | Validité de la trajectoire |
| Iterations | Nombre d'itérations |
| Time | Temps de calcul |
| Trajectory | Coordonnées de la trajectoire |
| Convergence | Historique de convergence |
| Mode | Politique d'arrêt |

Les données sont enregistrées au format CSV afin de faciliter leur exploitation, leur partage et leur reproductibilité.

[Consulter la base de données finale](../results/V05/05_reproduction_dataset.csv)

## 7. Résultats de l'article

Dans les expérimentations de la section 4.3, Li et Chou montrent que SLPSO obtient le meilleur coût global pour toutes les dimensions étudiées.

Les trois algorithmes atteignent leur meilleur coût vers D = 20.

### Résultats de référence pour D = 20

| Critère | GA | PSO | SLPSO |
|---|---:|---:|---:|
| Longueur (m) | 15,7 | 15,7 | **15,5** |
| Risque de collision | 8,7 | 6,7 | **4,7** |
| Régularité (rad) | 3,8 | 4,9 | **3,0** |
| Coût global | 11,7 | 11,0 | **9,9** |

Ces valeurs sont approximativement relevées sur la figure 4 de l'article. Elles ne constituent pas les données expérimentales brutes des auteurs.

## 8. Résultats expérimentaux de notre projet

### 8.1. Résultats de V04

Les valeurs suivantes correspondent aux moyennes sur les six dimensions étudiées.

| Critère | GA | PSO | SLPSO |
|---|---:|---:|---:|
| Longueur (m) | 17,386 | 23,745 | 21,307 |
| Risque de collision | 0,020 | 0,026 | 0,032 |
| Régularité (rad) | 5,335 | 16,917 | 14,041 |
| Coût global | **10,971** | 15,946 | 14,198 |

Les trois algorithmes obtiennent leur meilleur coût pour D = 5.

GA présente les meilleures performances globales dans cette version.

L'échelle du risque de collision reste cependant très différente de celle de l'article.

### 8.2. Résultats de V05

La campagne expérimentale comprend 900 trajectoires correspondant à la politique ArticleStop.

| Critère | GA | PSO | SLPSO |
|---|---:|---:|---:|
| Longueur moyenne (m) | **17,768** | 19,250 | 18,512 |
| Risque moyen | **0,245** | 6,558 | 1,045 |
| Régularité moyenne (rad) | **4,922** | 9,157 | 8,751 |
| Coût global moyen | **11,227** | 14,433 | 12,296 |
| Itérations moyennes | 34,92 | 30,52 | 29,29 |
| Trajectoires valides | 300/300 | 300/300 | 300/300 |

Le taux de validité selon le modèle géométrique est :

$$T_v=\frac{900}{900}\times100=100\%$$

GA obtient le meilleur coût global moyen, suivi de SLPSO puis de PSO.

### 8.3. Influence de la dimension D

| Dimension | GA | PSO | SLPSO |
|---:|---:|---:|---:|
| 5 | 11,678 | 12,061 | **11,380** |
| 10 | **11,135** | 11,491 | 11,559 |
| 15 | **10,957** | 11,992 | 11,950 |
| 20 | **10,987** | 14,321 | 12,229 |
| 25 | **11,243** | 16,425 | 12,820 |
| 30 | **11,361** | 20,308 | 13,836 |

Les observations principales sont :

- SLPSO obtient le meilleur coût pour D = 5.
- GA obtient le meilleur coût pour les cinq autres dimensions.
- PSO présente une dégradation importante lorsque D augmente.
- SLPSO obtient globalement de meilleurs résultats que PSO.
- La dimension optimale dépend de l'algorithme considéré.

## 9. Visualisation des résultats

### 9.1. Reproduction de la figure 4

La figure suivante présente les moyennes et les écarts-types des quatre critères d'optimisation en fonction de la dimension.

![Comparaison des performances](../results/V05/figure4_ArticleStop.png)

L'axe du risque de collision est limité visuellement à l'intervalle [0, 24] pour faciliter la comparaison avec l'article.

Certaines barres d'erreur dépassent cependant cette limite et sont tronquées à l'affichage. Les valeurs complètes restent disponibles dans les données expérimentales.

### 9.2. Reproduction de la figure 5

Cette figure présente les meilleures trajectoires générées par GA, PSO et SLPSO pour les différentes dimensions étudiées.

![Comparaison des trajectoires](../results/V05/figure5_ArticleStop.png)

### 9.3. Reproduction de la figure 6

Les courbes de convergence présentent l'évolution de la moyenne du meilleur coût obtenu au cours des itérations.

![Courbes de convergence](../results/V05/figure6_ArticleStop.png)

Après un arrêt anticipé, la dernière valeur est prolongée graphiquement pour faciliter la comparaison des courbes.

## 10. Comparaison entre V04, V05 et l'article

### 10.1. Comparaison du coût global pour D = 20

| Algorithme | Article | V04 | V05 |
|---|---:|---:|---:|
| GA | 11,70 | 11,461 | 10,987 |
| PSO | 11,00 | 16,674 | 14,321 |
| SLPSO | 9,90 | 15,158 | 12,229 |

V05 réduit notamment les écarts de coût de PSO et SLPSO par rapport à V04.

Cependant, elle ne retrouve pas la supériorité générale de SLPSO observée dans l'article.

### 10.2. Évaluation des améliorations

Une comparaison des moyennes des 18 configurations permet de calculer l'erreur absolue moyenne par rapport aux valeurs approximatives de la figure 4 de l'article.

| Critère | Erreur V04 | Erreur V05 | Réduction |
|---|---:|---:|---:|
| Longueur | 5,208 | 2,582 | 50,4 % |
| Risque | 10,980 | 9,709 | 11,6 % |
| Régularité | 8,120 | 3,914 | 51,8 % |
| Coût global | 4,092 | 2,497 | 39,0 % |

Ces résultats montrent une amélioration générale de V05 par rapport à V04.

La comparaison du risque et du coût reste indicative, car la méthode d'agrégation du risque a été modifiée entre les deux versions.

## 11. Lissage des trajectoires par Ferguson Splines

Les trajectoires obtenues après optimisation peuvent présenter des changements brusques de direction.

La méthode Ferguson Splines permet de construire une interpolation cubique à partir des points et de leurs tangentes.

Le lissage est ajusté progressivement afin d'éviter l'introduction de nouvelles collisions.

Si aucun lissage admissible n'est trouvé, la trajectoire initiale est conservée.

### Résultats de V05

| Indicateur | Valeur |
|---|---:|
| Nombre total de trajectoires | 900 |
| Trajectoires lissées | 895 |
| Trajectoires initiales conservées | 5 |
| Trajectoires valides après traitement | 900 |

### Comparaison des pics moyens de courbure

| Algorithme | Avant lissage (m⁻¹) | Après lissage (m⁻¹) |
|---|---:|---:|
| GA | 24,587 | 2,777 |
| PSO | 54,780 | 9,271 |
| SLPSO | 46,587 | 6,057 |

![Lissage Ferguson Splines](../results/V05/ferguson_ArticleStop.png)

Les résultats montrent une diminution importante des pics de courbure, accompagnée d'une légère augmentation de la longueur des trajectoires.

Le lissage améliore ainsi la continuité géométrique des chemins, sans démontrer à lui seul leur faisabilité dynamique sur un robot réel.

## 12. Limites du projet

Malgré les améliorations apportées, plusieurs facteurs expliquent les différences avec les résultats de l'article :

- Absence d'une base de données expérimentale brute fournie par les auteurs.
- Indisponibilité du code source original dans les documents étudiés.
- Reconstruction approximative de la géométrie des obstacles.
- Hypothèses concernant les dimensions du robot.
- Différences dans la discrétisation et le calcul du risque de collision.
- Choix d'implémentation des opérateurs génétiques et stochastiques.
- Sensibilité des algorithmes aux conditions initiales.
- Différences entre notre environnement Python et l'environnement C++/ROS utilisé par les auteurs.

De plus, les expérimentations physiques sur TurtleBot2 et les benchmarks CEC-2013 présentés dans l'article ne font pas partie du périmètre de notre reproduction.

La validation obtenue concerne donc le modèle numérique implémenté et ne constitue pas une garantie de sécurité sur un robot réel.

## 13. Justification du choix de V05

V05 est considérée comme la version finale pour les raisons suivantes :

- Implémentation des trois algorithmes étudiés.
- Intégration des quatre opérateurs adaptatifs de SLPSO.
- Amélioration du modèle de risque de collision.
- Respect des principales conditions expérimentales de l'article.
- Disponibilité d'une base de 900 expériences indépendantes.
- Validation géométrique des trajectoires.
- Intégration de Ferguson Splines.
- Reproduction des principaux types de graphiques de l'article.
- Réduction des écarts numériques par rapport à V04.
- Organisation plus claire du code et des résultats.

Le choix de V05 ne repose pas sur une reproduction exacte des résultats, mais sur sa meilleure fidélité méthodologique et sa reproductibilité.

## 14. Reproductibilité et gestion du projet

Le projet a été réalisé avec Python et Google Colab sous forme de notebooks Jupyter.

Git et GitHub permettent de :

- Conserver l'historique des modifications.
- Organiser les cinq versions du projet.
- Partager les notebooks et les résultats.
- Documenter les différentes étapes de réalisation.
- Faciliter la reproductibilité des expériences.

L'utilisateur peut exploiter directement la base de données existante pour reproduire les graphiques et les analyses sans relancer les 900 optimisations.

Il peut également régénérer les données en activant le paramètre `RUN_EXPERIMENTS` dans le notebook final.

[Consulter le notebook final](../notebooks/05_simplified_article_reproduction.ipynb)

## 15. Utilisation de l'intelligence artificielle

L'intelligence artificielle a été utilisée comme assistant pour :

- Comprendre les concepts et les équations de l'article.
- Développer et corriger le code Python.
- Identifier les erreurs d'implémentation.
- Améliorer les méthodes de calcul.
- Analyser les résultats expérimentaux.
- Structurer les notebooks et la documentation.

Les résultats expérimentaux proviennent de l'exécution des algorithmes et non d'une modification artificielle des données pour reproduire les conclusions de l'article.

## 16. Conclusion générale

Ce projet a permis de développer une preuve de concept fonctionnelle de planification de trajectoire d'un robot mobile utilisant GA, PSO et SLPSO.

Les principales étapes de la méthodologie de Li et Chou ont été implémentées, notamment la fonction objectif, les mécanismes d'optimisation, la campagne expérimentale et le lissage par Ferguson Splines.

La version finale V05 présente une amélioration notable par rapport aux versions précédentes et garantit la validité géométrique des 900 trajectoires obtenues selon le modèle retenu.

Toutefois, la reproduction numérique de l'article reste partielle. En particulier, la supériorité générale de SLPSO n'a pas été retrouvée dans notre environnement expérimental.

L'objectif de preuve de concept est donc atteint sur le plan de l'implémentation, de l'expérimentation et de la reproductibilité interne, tandis que la reproduction exacte des performances publiées reste un objectif d'amélioration.

## 17. Perspectives

Les améliorations futures pourraient concerner :

- L'utilisation de la carte originale de simulation.
- L'identification précise des paramètres de calcul du risque.
- L'intégration du modèle dans ROS et Gazebo.
- La prise en compte des contraintes cinématiques et dynamiques.
- La validation expérimentale sur un robot mobile réel.

## Références

[1] Li, G. S., & Chou, W. S. (2018).
*Path planning for mobile robot using self-adaptive learning particle swarm optimization.*
Science China Information Sciences, 61, 052204.

https://doi.org/10.1007/s11432-016-9115-2

[2] ENS Paris-Saclay.
*Proof of Concept*
Support pédagogique, année universitaire 2026–2027.
