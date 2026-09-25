Documentation des tests de catalogage des données de mobilité open data.

L'objectif est de créer des listes de données pour les principaux types de données utiles pour les études sur la mobilité (relatifs à des thématiques métier des transports et de la mobilité).
Les données en entrée sont :
- la liste des thèmes et sous-thèmes des données de mobilité
- le catalogue des jeux de données de data.gouv.fr

L'idée est de créer une chaine automatisée (workflow) interrogeant le catalogue data.gouv pour créer puis mettre à jour ces listes de datasets thématiques.
La 1ere étape est donc de créer une table comprenant les mots-clés pertinents pour chaque type de données (sous-thèmes).

La 2ème étape est de requêter le catalogue data.gouv.fr avec les mots-clés trouvés, pour un thème donné.
Une simple requête qui garderait les datasets contenant un des mots-clés parmi une liste n'est pas satisfaisant. Certains termes sont réellement discriminantes : si ils sont présents, on est sûr (ou presque) que le dataset porte sur la thématique cherchée. Certains termes ne sont pas discrimants : il faut qu'il soient associés à d'autres termes pour que le dataset (exemple : "ligne" peut concerner une ligne à la bus, une ligne de fabrication, ou la pêche à la ligne)

(une alternative de calculer un score de proximité sémantique avec modèle de langage, puis de garder les datasets avec le meilleur score ; nous avons testé cette approche mais elle semble impliquer plus de travail de vérification manuelle)

