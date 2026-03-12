Projet : Étude de l'influence des facteurs biologiques sur la population de prédateurs et de proies

# Inspiration et contexte

Lors de ma Licence, dans le cadre de l'UE **Atelier de Recherche Encadrée (ARE)**, j'ai réalisé un projet basé sur l'utilisation de la **modélisation dynamique** pour étudier l'influence des facteurs biologiques sur la population de prédateurs et de proies.  
<br/>Cette idée s'inspire des **équations de Lotka-Volterra**, un système d'équations différentielles en fonction du temps, proposé indépendamment par **Alfred James Lotka (1880-1949)** en 1925 et **Vito Volterra (1860-1940)** en 1926 pour décrire la dynamique des systèmes biologiques où prédateurs et proies interagissent.


Théoriquement, selon ces équations différentielles, **la croissance du nombre de proies** permet aux prédateurs d'avoir plus de nourriture et de se reproduire davantage, ce qui entraîne une diminution du nombre de proies (consommées par les prédateurs). Lorsque la population de proies diminue, la nourriture disponible pour les prédateurs diminue également, entraînant une baisse du nombre de prédateurs. Ce phénomène crée ainsi **une boucle dynamique entre les populations de proies et de prédateurs**.


# Objectif du projet

Ce projet avait pour objectif de **vérifier la validité théorique des équations de Lotka-Volterra**, tout en ajoutant des **paramètres biologiques et environnementaux** afin d'observer comment ceux-ci influencent la variation des populations de prédateurs et de proies.

# Méthodologie

#### Outils

Pour ce projet, j'ai utilisé **Python** avec les bibliothèques suivantes: **NumPy** pour les calculs numériques **Matplotlib** pour la visualisation des graphiques, **Pygame** pour la visualisation dynamique des déplacements et interactions des individus dans le modèle.


#### Modelisation

Pour simuler l'interaction entre prédateurs et proies, j'ai utilisé un **automate cellulaire**. L'environnement est représenté par une **grille** de dimensions quelconque, chaque cellule possédant un **état initial prédéfini** (proie, prédateur, obstacle ou vide). À chaque tour, les proies et prédateurs effectuent des actions basées sur leur position: **déplacement, prédation, reproduction ou mort de faim**. Le modèle peut tourner automatiquement pendant un temps défini, ou jusqu'à ce qu'on décide de l'arrêter. Le programme produit ensuite un **graphique montrant l'évolution des populations de proies et de prédateurs** au cours de la simulation.

#### Paramètre

Les paramètres suivants peuvent être modifiés pour observer leur impact sur les populations::

- Nombre initial de proies et de prédateurs
- Temps de reproduction des Proies/Prédateurs
- Limite de faim des prédateurs
- Nombre d'obstacles dans l'environnement

#### Hypothèse

Pour simplifier la modélisation, j'ai posé les hypothèses suivantes:

- L'espace est limitée dans une grille
- Il n'y a que 2 espèces: Proies et Prédateurs
- Les Proies ont une source de nourriture illimité
- Les Prédateurs ne mange que les Proies
- Les événements naturels (catastrophes, saisons) sont ignorés

#

# Résultats

En variant les paramètres et en observant les graphiques générés, les conclusions suivantes ont été tirées:

- Le **nombre d'individus d'une espèce** affecte celui de l'autre
- Les **facteurs environnementaux** (la présence des obstacles) affectent l'évolution des espèces
- Les **facteurs biologiques** (temp de reproduction, la limite de famine) affectent la variation des espèces

Par la suite, j'ai décidé de chercher à déterminer le moment où le nombre d'individus de proies et de prédateurs devient stable.

Au début, **les populations de prédateurs et de proies présentent de fortes fluctuations**, atteignant des valeurs extrêmes très éloignées les unes des autres. Cependant, après un certain temps, **l'amplitude des variations diminue progressivement**, et la courbe adopte une forme plus régulière et stable. J'appelle cet état la **stabilité du modèle**.

Après des simulations, j'ai constaté que les facteurs biologiques et environnementaux influencent également le **temps nécessaire pour que le modèle atteigne la stabilité**.

# Conclusion

• Les **facteurs biologiques et environnementaux** ont un impact sur la variation des populations de prédateurs et de proies.

• À partir des théories documentés (Les équations de Lotka-Volterra), on a programmé un modèle qui vérifie les propriétés théoriques

Limites de ce modèle:

\- Seules deux espèces sont considérées

\- L'espace recherché est limitée

\- Les proies disposent d'une source de nourriture illimitée (irréaliste)

\- Les événements naturels (catastrophes, saisons) sont ignorés

#

# Références

• \[1\] Anisiu, M.C. "DIDACTICA MATHEMATICA". ResearchGate, Janvier 2014, vol. 32, p.9 <https://www.researchgate.net/publication/303683438_Lotka_Volterra_and_their_model>

• \[2\] Kumar, R. et al. "Cellular Automata and Its Applicatioins". International Conference on Automatic Control and Intelligent Systems(I2CACIS 2018), Octobre 2018, p.52-53. DOI: <https://doi.org/10.1109/i2cacis.2018.8603689> <https://www.researchgate.net/publication/330254585_Cellular_Automata_and_Its_Applications>

• \[3\] Das, D. "A Survey on Cellular Automata and Its Applicatioins". 4th International Conference, Decembre 2011, p.753-754. DOI: <https://doi.org/10.1007/978-3-642-29219-4_84> <https://www.researchgate.net/publication/270451971_A_Survey_on_Cellular_Automata_and_Its_Applications>

• \[4\] Jafelice, R. "Studies on Population Dynamics Using Cellular Automata". Avril 2011, p.108-109. DOI: <https://doi.org/10.5772/15939> <https://www.researchgate.net/publication/221911917_Studies_on_Population_Dynamics_Using_Cellular> \_Automata
