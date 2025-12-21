[text](url)[text](url)# Validation individuelle

***

## Nom de l’étudiant
FOFANA Oumou

***

## Rédiger un cahier des charges fonctionnel

[### 1. Séance 1 — Cahier des charges]
_ Chaque membre du groupe a fait un cahier de charge de son coté puis on a pris le meilleur de chacun pour en faire un plus complet.

[Cahier des charges – DEV II
1. Contexte et définition du problème
Jean a besoin d’un outil simple et ludique pour réviser ses connaissances. Actuellement, la révision se fait avec des fiches papier ou des fichiers dispersés sur l’ordinateur, ce qui entraîne des difficultés pour suivre sa progression et pour savoir quelles fiches revoir.
Le projet vise à créer une application Python qui centralise les fiches, guide la révision quotidienne et adapte la fréquence des révisions selon le niveau de maîtrise de Jean.
2. Objectifs du projet
Fournir une interface graphique intuitive pour réviser des fiches de manière interactive.
Permettre l’ajout, la modification et la suppression de fiches de révision (texte, images, sons).
Implémenter un système simple de répétition espacée, qui adapte la fréquence des révisions selon les performances de Jean.
Offrir une solution 100 % hors ligne, sans dépendance Internet.
Suivre les progrès et afficher des statistiques simples (ex : nombre de fiches bien connues, fiches à revoir).

3. Périmètre et limites
Périmètre :
Application Python desktop (Tkinter).
Gestion des fiches de révision texte, image et son.
Suivi de progression simple.
Limites :
Pas de version web ou mobile dans cette phase.
Pas de connexion à des bases de données externes : stockage local uniquement.
Pas d’intelligence artificielle complexe ; le système de répétition est basé sur des règles simples.
 
4. Fonctionnalités attendues
Gestion des fiches : création, modification, suppression.
Affichage interactif : une fiche à la fois avec texte, image et son (optionnel).
Boutons de progression : “Je connais”, “J’hésite”, “Je ne connais pas”.
Sélection intelligente : les fiches moins maîtrisées apparaissent plus souvent.
Suivi : statistiques simples de révision.
Interface claire et ludique (couleurs, polices lisibles).
Sauvegarde automatique des données locales (JSON ou CSV).





5. Contraintes techniques et autres
Langage : Python 3.x
Application 100 % hors ligne.
Interface simple, facile à utiliser pour Jean.



6. Données, stockage et intégration
Fiches stockées localement dans un fichier JSON (fiches.json).
Les images et sons stockés dans des dossiers séparés (images/, sons/).
Chaque fiche contient :
Question / texte
Réponse
Niveau de maîtrise
Chemin de l’image et du son (optionnel)



7. Livrables et échéances
Livrables :
Code source Python complet.
Fichiers JSON pour les fiches.


Dossier images/ et sons/ avec exemples.


Manuel d’utilisation simple (1-2 pages).
Échéances proposées :  (voir excel)
Semaine 1 :
Semaine 2 :
Semaine 3 :
Semaine 4 :



8. Critères de validation / acceptation
Jean peut créer, modifier et supprimer des fiches.
Une fiche apparaît à l’écran avec texte, image et son si disponibles.
Le système de progression fonctionne : les fiches “non maîtrisées” reviennent plus souvent.
Les données sont sauvegardées et peuvent être rechargées après fermeture.
L’interface est claire et utilisable par Jean.



9. Ressources et responsabilités
Ressources :
Environnement Python 3.x
Bibliothèques : Tkinter, Pillow, playsound
Dossiers de stockage locaux (images/, sons/)
Répartition des responsabilités : A faire
Chaque membre teste également les fonctionnalités des autres pour garantir le bon fonctionnement global.
10. Annexes ( A ajouter)
Exemple de structure de dossiers 
Diagrammes
]
***

## Concevoir et modéliser une solution sur base d’un cahier des charges
[### 2. Séance 1 — Diagramme UML] 

(<img width="1036" height="756" alt="Capture d&#39;écran 2025-11-13 123817" src="https://github.com/user-attachments/assets/4e20832f-a2ab-420b-8d86-814f96d8148e" />)
-Comme pour le cahier des charge on en travaillé chacun de son coté puis on a  fait un diagramme commun


## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO

[`Principes orienté-objet :`
](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/acc481f1774bdb37394b8b7b2d9e5b5ce8e1b0f4)

### 4. Séance 2 — @property
_@property : utilisation des getters et setters._

[utilisation des getters et setters](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/4572ff26808c5cb2a3c4f64005217ca896663766)


### 5. Séance 2 — Containers
_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._

[Utilisation des Containers: ligne 10, 15, 21](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/6f7f62a1c12834234f0696f79fcb1e6a86a984cf)

### 6. Séance 2 — Exception
_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

[utilisation des exceptions pour gérer les erreurs](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/cd20193d55f65e762c4dcab34f124bba6cf56a10)


### 7. Séance 2 — Avancé

* [filtres et lambda ligne 62 : permet de cibler facilement les cartes difficiles dont le niveau est inférieur ou égal au seuil donné, afin de les revoir plus souvent pour renforcer l’apprentissage.](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/7ea2c32d90aee130fd3071f349e960572f16abab)


* [maps et lambda ligne 56 : pour extraire les questions de chaque carte. Le résultat est converti en liste afin de faciliter son exploitation et pour l’affichage. ](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/ab2d2ac9d420fa12d67f6adfe5626808e26fc966)


* [_générateurs ligne 46 , 87 : permet d’itérer sur les cartes une à une, sans charger toutes les cartes d’un coup, et facilite le parcours séquentiel des cartes ](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/6dbe1e24bd212d4fb290f8e5c4e5c91f6cf5fc58)


***

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires

[ les PRE et POST : lignes 25 , 50](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/da672f2796bffe304038fb9fb467dac97a5001f6)

[ tests unitaires](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/a252b597373b87ccc12fc73a9635a1a586f31f02)

`1`
| Élément testé | Valeur d’entrée |
| ------------- | --------------- |
| id            | 1               |
| question      | "Q1"            |
| reponse       | "R1"            |
| img           | "img.png"       |
| niveau        | 4               |

| Résultat attendu | Description                                                    |
| ---------------- | -------------------------------------------------------------- |
| Dictionnaire     | Contient les clés "id", "question", "reponse", "img", "niveau" |
| Valeurs          | Les valeurs correspondent exactement aux attributs de la carte |

`2`
| Situation            | Entrées                             |
| -------------------- | ----------------------------------- |
| Création du chapitre | Nom : `"Test"`                      |
| Ajout carte 1        | Question : `"Q1"`, Réponse : `"R1"` |
| Ajout carte 2        | Question : `"Q2"`, Réponse : `"R2"` |

| Résultat attendu | Description                                        |
| ---------------- | -------------------------------------------------- |
| Nombre de cartes | Le chapitre contient exactement 2 cartes           |
| Accès FlashCards | Les cartes sont accessibles via l’objet FlashCards |


***

## Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation

`Mon apport dans le projet :`

J’ai initialement créé les premières classes du projet, qui ont ensuite été modifiées et améliorées en équipe. Par la suite, je me suis principalement occupé de la classe FlashCards, en assurant sa conception et son intégration. J’ai également pris en charge une partie du fichier main, en particulier la gestion du lancement du jeu de flashcards.Et j’ai aussi ajouté la fonctionnalité permettant d’associer une image à chaque carte, ce qui rend l’interface plus vivante et interactive. Nous nous sommes concertés pour répartir les tâches de manière efficace.
_
### 10. Séance 3 — Git

_Expliquer votre usage de Git :_

* `_format de noms de commits_ `: 

j'ai utilisé un format clair et cohérent pour les messages de commit afin de faciliter la lecture et la compréhension de des modifications. pour les commits je commence par un verbe  (exemple : Ajouter, Modifier, Corriger, Supprimer), suivi d’une courte description qui explique le changement apporté.

* `_nombre de commits_ `:  21

je ne faisais pas  des commits réguliers à chaque fois que je modifie une partie ,je faisais des gros commits après le bon fonctionnement en une fois la plus part .

* _utilisation de branches_
* _autres éléments pertinents_

***

## Bonus
_Lister et expliquer, avec liens github, les éléments valorisants, par exemple:_

* _Quantité de travail exceptionnelle_
* _Qualité du travail remarquable_
* _Concepts avancés bien utilisés_
* _Réalisation particulièrement intéressante → ajouter lien GitHub_
* _Explications claires et structurées_
* _Description sous forme de User Story_
_### Exemples supplémentaires possibles :_
* _Application communiquant via des sockets_
* _Application exploitant une base de données_
* _Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones_
* _Programmation concurrente_
* _Packaging complet d’une application (exécutable autonome)_
* _Mise en place d’un système de logs adéquat_
* _Workflow collaboratif Git (branches parallèles)_
* _Automatisation d’étapes DevOps (CI/CD)_
* _Pipeline avec GitHub Actions_
* _Script automatisant des tâches système_
* _..._

***

_Dernière mise à jour : [31/10/2025]_