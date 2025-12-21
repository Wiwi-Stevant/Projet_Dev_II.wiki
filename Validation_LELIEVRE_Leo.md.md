# Validation individuelle

***

## Nom de l’étudiant
LELIEVRE Léo

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
Nous avons fais un cahier des charge chacun pour ensuite les mettre en commun et garder le meilleur de chaque.  
Voici ma partie : 
### 1.	Contexte et définition du problème
M. Jean-Révise est un étudiant passionné d’histoire qui a du mal a s’organiser. Il cherche une méthode simple, agréable et hors ligne pour retenir ses cours et connaissances. 
### 2.	Objectifs du projet
L’objectif et de créer une application, simple, efficace et hors connexion pour permettre à l’utilisateur de créer et centraliser des cartes mémoire et des quiz pour simplifier les révisions. Il faut pouvoir mesurer ses progrès via des quiz et des statistiques.
### 3.	Périmètre et limites
L’application doit être utilisable sur ordinateur avec comme fonctionnalités principales : la gestion de cartes mémoires, des quiz et des statistiques de suivi personnel. Dans la première version il ne faut pas de synchronisation en ligne, pas de support mobile, pas de fonctionnalités avancées comme le cloud ou l’audio.
### 4.	Fonctionnalités attendues
Il faut pouvoir ajouter, modifier et supprimer des cartes. Il faut un mode révision avec des cartes recto-verso (un coté avec la question l’autre avec la réponse). Dans ce mode révision il faut pouvoir marquer les cartes connues et à revoir. Il faut pouvoir générer des quiz avec des QCM, vrai/faux et saisie libre. Il faut avoir un affichage de statistiques (score, taux de réussite, progression par thème). Il faut un système de sauvegarde c’est-à-dire un stockage automatique en local des cartes, résultats et statistiques. Il faut un interface utilisateur clair et lisible avec un mode clair et sombre.
### 5.	Contraintes techniques et autres
L’application doit fonctionner hors ligne. L’application doit être faite en Python. L’application doit être compatible Windows, Linux et macOS. L’application doit être légère avec un démarrage rapide et une faible consommation de ressources.
### 6.	Données, stockage et intégration
Types de données : données utilisateur (cartes, thèmes, résultats), fichiers médias facultatifs (images, audio)
Format de stockage : JSON
Intégrations : pas de dépendance externe, import/export de cartes en option
### 7.	Livrables et échéances
_à déterminer_
### 8.	Critères de validation / acceptation
_..._
### 9.	Ressources et responsabilités
_a déterminer_
### 10.	Annexes
_..._

_Les avez-vous relues, complétées et corrigées ?_
_(Contenu et qualité suffisants.)_

***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML
Nous avons créé un diagramme chacun pour ensuite les mettre en commun et garder le meilleur de chaque.  
Voici mon diagramme :   
<img width="509" height="464" alt="UML_perso" src="https://github.com/user-attachments/assets/34363989-01b6-4a32-aa3a-4ac963f5fb01" />


## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO 
[Les bases en OO](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/8f2d88a49fb56e3e557c3a4ed28bafcc2bdbf94b)
 ```
Cette classe permet de tirer une carte aléatoire parmi un chapitre choisis, afficher la question et la réponse  
de la carte et de dire si on connait ou non la carte : ligne 98 à 125  
Instanciation de la classe : ligne 136  
Utilisation de la classe avec la méthode jouer : ligne 137  
```
  
_Principes orienté-objet : définir, instancier et utiliser._

_→ Ajouter le lien GitHub correspondant._


### 4. Séance 2 — @property
[utilisations de getter et de setter](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/45e0a144127a9358731135bd08113f58b83218f5)
```
le getter de la question d'une carte : ligne 14 à 16  
le setter de la question d'une carte : ligne 18 à 20  
```
_@property : utilisation des getters et setters._

_→ Ajouter le lien GitHub correspondant._


### 5. Séance 2 — Containers
[utilisations de listes](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/570783bcc9673795fc95e1772086bb25e1925caf)
```
Ici la liste poids permet de stocker le poids (l'importance) de chaque carte en fonction de son niveau
Ligne 73 à 76
```
_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._

_→ Ajouter le lien GitHub correspondant._


### 6. Séance 2 — Exception
[Exception](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/cf2f0eb8323658a6c8d371ef1d28f946bae67ecf)  
```
L'exception sert a prévenir l'utilisateur de manière clair qu'il a tenté de supprimer une carte avec un id  
inexistant création de l'exception : ligne 6,7
son utilisation se trouve : ligne 59 à 64
```
_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

_→ Ajouter le lien GitHub correspondant._


### 7. Séance 2 — Avancé
* [expression régulière](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/702178493caf095bb10f0011be55bbfcd9fe635a)  
* [fonction lambda](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/48c633d49b64d76025fc19ed0724e55e80ac5df7)  
* [décorateur](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/011ae24982997a7c71814f9c6d157f3b859597d6)  
```
* Ici pour l'expression régulière j'ai utilisé du regex qui permet de limiter les caractères  
  utilisables par l'utilisateur aux lettres minuscules, majuscules, accentuées , chiffres et espaces.
  Création de l'expression regex : ligne 26  
  utilisation pour limiter l'input de l'utilisateur : ligne 33 à 36

* La fonction lambda permet de limiter le niveau d'une carte entre 0 et 10
  création de la fonction : ligne 2
  utilisation de la fonction lambda : ligne 14

* Le décorateur que j'ai utilisé est @staticmethod car ma méthode ne dépend pas de la classe 
```
_Utilisation d’au moins trois fonctionnalités parmi :_

*  _expressions régulières_
* _filtres et maps_
*  _fonctions lambda_
* _générateurs (hors property)_
* _décorateurs_

    _→ Ajouter trois liens GitHub correspondant._

***

## Valider le code produit
### 8. Séance 3 — Spécifications et tests unitaires
[tests unitaires](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/285e6d06e7fd4cb2980bd471a01ff5c5196abfae)  
```
Ici le premier test unitaire sert à voir si a la création d'un quiz le score est bien de 0 et que le chapitre  
du quiz correspond bien au chapitre créé : ligne 53 à 55
PRE :  
- chapitre doit exister ou etre accepté par Chapitre() càd etre une chaine de caractères
POST :  
- les cartes du chapitres sont chargées
- le score vaut 0
```
| état initial | valeur de chapitre | valeur de retour | effet de la méthode |
| --- | --- | --- | --- |
| - | nom de chapitre existant | rien | le score = 0 |
| - | nom de chapitre inexistant mais valide | rien | le score = 0, création d'une instance de chapitre, charger les cartes de chapitre|
| - | nom de chapitre non valide | exception TypeError | PRE violée |
```
Le 2eme test unitaire sert a vérifier si la bonne réponse au quiz est bien traitée dans la méthode jouer() : ligne 61 à 66
PRE :  
- self.chapitre doit être une instance fonctionnelle de Chapitre()
- le chapitre doit contenir au moins une carte
- les différentes méthodes de la classe Carte doivent être fonctionnelles
- la méthode tirer_cartes() doit être fonctionnelle
POST :  
- le quiz s'arrête lorsque l'utilisateur entre q comme réponse
- le score doit etre >= 0
- le score correspond au nombre de bonnes réponses données
- le niveau de la carte est modifié en fonction de la réponse de l'utilisateur
```
| état initial | action utilisateur | valeur de retour | effet de la méthode |
| --- | --- | --- | --- |
| au moins 1 carte, score = 0 | utilisateur répond bien puis q | rien | carte connue → niveau+1, score+1 |
| au moins 1 carte, score = 0 | utilisateur répond pas bien puis q | rien | carte pas connue → niveau-1, score=0 |
| au moins 1 carte, score = 0 | utilisateur répond q | rien | score=0 |
| au moins 1 carte, score = n | plusieurs réponses vrai et fausses | rien | score = nombre de bonnes réponses sur le nombre total de questions |
| chapitre sans cartes | aucune | exception | PRE violée |

_Deux spécifications bien rédigées._
_Deux tests unitaires pertinents._

_→ Ajouter le lien GitHub correspondant._

***

## Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation
_Expliquer votre apport dans le projet :_  
Je me suis occupé principalement de la classe Quiz, de toutes ses méthodes et de ses tests unitaires. J'ai fait la majeure partie des classe du MVP. J'ai aidé dans la conception de l'interface graphique pour régler des problèmes. Nous nous concertions pour répartir les tâches.

_* en pratique_
_* dans l’organisation_

### 10. Séance 3 — Git
_Expliquer votre usage de Git :_

* _format de noms de commits_  
J'utilise d'abord un mot clé pour dire dans quel fichier j'ai travaillé(Quiz, testUnit, GUI/IG, ...). Ensuite je met une description brève de ce qui a été fait
* _nombre de commits_ : 20  
au début je ne faisais que des gros commit quand j'avais fini d'implémenter ce que je voulais pendant ma session de travail, ensuite j'ai commencé a faire des plus petits commits pour pouvoir voir l'avancée de manière plus précise.
* _utilisation de branches_  
Nous avons préféré rester dans la branche main pour ne pas rencontrer de problèmes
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

_Dernière mise à jour : [21/12/2025]_