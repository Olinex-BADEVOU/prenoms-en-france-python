\# 125 ans de prénoms en France : de plus en plus variés ?



Analyse en Python (pandas, matplotlib) du fichier des prénoms de l'Insee, naissances de 1900 à 2025.



!\[Part des naissances portant un prénom du top 10](figures/part\_top10.png)



\## Résultats principaux



\- \*\*Les prénoms sont nettement plus variés\*\* : la part des naissances portant l'un des 20 prénoms les plus donnés (10 par sexe) passe de 43,4 % en 1900 à 9,7 % en 2025, tandis que le nombre de prénoms différents donnés par an passe de 1 617 à 9 200 entre 1900 et 2000.

\- \*\*Esmée est le prénom qui a le plus progressé depuis 2015\*\* : de 45 à 1 530 naissances en 2025, soit 34 fois plus (parmi les prénoms donnés au moins 500 fois en 2025).

\- \*\*Les prénoms raccourcissent\*\* : la longueur moyenne passe de 7,11 lettres dans les années 1960 à 5,41 dans les années 2020, et les prénoms composés tombent de 9,2 % des naissances dans les années 1950 à 0,4 %.



\## Données



\- Source : Insee, Fichier des prénoms, édition juillet 2026 (https://www.insee.fr/fr/statistiques/8595130), Licence Ouverte v2.0.

\- Fichier national : 724 645 lignes (prénom, sexe, année, nombre de naissances). Non inclus dans ce dépôt.

\- Effectifs arrondis au multiple de 5 par l'Insee : les totaux sont approximatifs.



\## Méthode



\- Lecture avec `keep\_default\_na=False` : sans cette option, pandas transforme le prénom « NA » en valeur manquante.

\- Moyennes pondérées par le nombre de naissances.

\- Seuils choisis : au moins 500 naissances en 2025 pour comparer les progressions entre 2015 et 2025 (sinon, le classement serait rempli de prénoms passés de 5 à 30 naissances) ; au moins 200 naissances et entre 30 % et 70 % de filles pour définir un prénom mixte (en dessous, quelques naissances suffiraient à fausser la part).



\## Limites



\- Les variantes d'orthographe (LÉO et LEO) sont comptées comme des prénoms différents.

\- La décennie 2020 ne compte que 6 années.

\- Les multiplicateurs de progression partent parfois de petits effectifs, ce qui les gonfle fortement.



\## Reproduire l'analyse



1\. Installer les dépendances : `pip install pandas matplotlib jupyter`

2\. Télécharger le fichier national de l'Insee (lien ci-dessus) et placer `prenoms-2025-nat.csv` dans un dossier `donnees/` à la racine du projet.

3\. Exécuter `prenoms.ipynb`.



Auteur : Olinex BADEVOU, étudiant en première année de cycle ingénieur à l'ISEP, à la recherche d'une alternance en data.

