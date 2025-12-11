# Validation individuelle

***

## Nom de l’étudiant
KAWALKOUSKY Anthony

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
Nous avons rédigé un cahier des charges chacun, afin de les comparer et de les mettre en commun. Ensuite, j'ai réécrit au propre les points 4 à 8 compris.
Voici mon cahier des charges : 

1.	Contexte et définition du problème

Les personnes ayant le besoin d’apprendre quoi que ce soit, ont besoin d’outils efficaces afin de pouvoir mémoriser facilement. Pour cela il existe déjà de nombreux moyens mais ceux-ci nécessitent soit un abonnement, une connexion internet et/ou sont peu personnalisables.

2.	Objectifs du projet

L’objectif de ce projet est donc de concevoir une application de révision hors ligne, locale, intuitive, et permettant à l’utilisateur de créer ses propres cartes mémoire et quiz. Cela afin de faciliter l’apprentissage et de le faire sous forme de jeu. Il sera également possible de suivre les statistiques de progression et de réussite.

3.	Périmètre et limites

Périmètre : 
	- Application en locale
	- Gestion et révision de cartes mémoires
	- Système de quizz interactif
	- Suivi des performances
	-GUI
Limites :
-Pas de synchro en ligne
-Un seul utilisateur par installation
-Faire le tout en python

4.	Fonctionnalités attendues

-	Gestion des cartes : Création, édition, suppression de cartes avec texte, image, son. Organisation par catégories ou thèmes.
-	Mode révision : Affichage des cartes en recto-verso, marquage “connue / à revoir”, répétition espacée possible.
-	Mode quiz : QCM, vrai/faux, ou saisie libre ; score et correction automatique.
-	Statistiques : Suivi du taux de réussite, progression par thème, nombre de cartes maîtrisées.
-	Interfaces utilisateur : Navigation intuitive, design épuré, mode clair/sombre, retour visuel et sonore facultatif.
-	Sauvegarde : Sauvegarde automatique locale et possibilité d’export/import des données.

5.	Contraintes techniques et autres

-	Type de contrainte : Description.
-	Technique : Application fonctionnant hors ligne, sans serveur externe.
-	Langage recommandé : Python (Tkinter ou PyQt) ou JavaScript (HTML/CSS/JS) pour une application locale.
-	Performance : Lancement rapide, faible consommation de ressources.
-	Sécurité : Données stockées uniquement en local.
-	Ergonomie / design : Interface simple, adaptée à un usage récurrent. Palette douce (bleu pastel, beige, vert tendre).
-	Accessibilité : Texte lisible, boutons clairs, navigation au clavier possible.

6.	Données, stockage et intégration

Stockage en interne dans un fichier JSON.

7.	Livrables et échéances

À rendre pour la séance 4.
Voir l’excel.

8.	Critères de validation / acceptation 

-L’application se lance et fonctionne sans connexion Internet.
-L’utilisateur peut créer, modifier et supprimer des cartes effectuer des révisions, réaliser des quiz avec score, consulter ses statistiques.
-Les données sont bien enregistrées et récupérées localement.
-L’interface est fluide, intuitive et respecte la charte graphique.
-Aucun bug bloquant n’est présent après les tests utilisateurs.

9.	Ressources et responsabilités 

10.	Annexes





***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML
Nous avons ici aussi, réalisé chacun un diagramme UML de notre côté et avons mis au commun par après afin d'avoir les idées de chacun.
Voici mon diagramme personnel:
<img width="639" height="350" alt="image" src="https://github.com/user-attachments/assets/d1a02d00-1a17-4e1c-a306-34b7d9142f30" />


## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO
_Principes orienté-objet : définir, instancier et utiliser._

[Lien vers mon MVP avec une class Carte](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/6075e8dd2dc083d2c91c4f460ebc390587882234)


### 4. Séance 2 — @property
_@property : utilisation des getters et setters._

_→ Ajouter le lien GitHub correspondant._


### 5. Séance 2 — Containers
_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._

_→ Ajouter le lien GitHub correspondant._


### 6. Séance 2 — Exception
_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

_→ Ajouter le lien GitHub correspondant._


### 7. Séance 2 — Avancé
_Utilisation d’au moins trois fonctionnalités parmi :_

* _expressions régulières_
* _filtres et maps_
* _fonctions lambda_
* _générateurs (hors property)_
* _décorateurs_

    _→ Ajouter trois liens GitHub correspondant._

***

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires
_Deux spécifications bien rédigées._
_Deux tests unitaires pertinents._

_→ Ajouter le lien GitHub correspondant._

***

## Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation
_Expliquer votre apport dans le projet :_

_* en pratique_
_* dans l’organisation_

J'ai créé les fonctions supprimer_carte et modifier_carte dans le fichier chapitre.py
[Voici le lien vers mon commit](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/8a2fd037a1a377049aa25b4537fab32b13d29c18)

### 10. Séance 3 — Git
_Expliquer votre usage de Git :_

* _format de noms de commits_
* _nombre de commits_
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