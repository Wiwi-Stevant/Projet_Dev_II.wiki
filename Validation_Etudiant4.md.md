# Validation individuelle

***

## Nom de l’étudiant
STEVANT William

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
Nous avons tous créé un cahier des charges différents pour ensuite mettre en commun en en créant un qui regroupe le meilleur de chacun.
**Voci mon cahier des charges original**
> # Cahier des charges
> ## Demande de Mr. Jean-Révise - 30 octobre 2025

> ### 1. Contexte et définition du problème
> Mr. Jean-Révise en a marre de se faire des petites fiches sur des feuilles de papier pour réviser. Il souhaiterait donc que nous lui faisons un programme qui lui permettrais de pouvoir faire ses petites fiches et de les réviser.
> ### 2. Objectifs du projet
> Notre projet est de créer une app permettant de faire nos propre flash card et y intégrer un système de test pour tester ses connaissances.
> ### 3. Périmètre et limites
> Faire le tout en python et y ajouter une interface graphique pour rendre le tout plus accessible.
> ### 4. Fonctionnalités attendues
> *	Création de flash card 
> *	Pouvoir révisé sur les cartes déjà existante 
> *	Faire un quizz qui utilise les flash card 
> *	Affichage du score
> *	Sauvegardé dans un fichier (pour le pas utiliser de DB et pouvoir rester sans connexion)
> *	Mise en place d’un mode sombre et un mode lumineux 
> ### 5. Contraintes techniques et autres
> En mode hors connexion
> ### 6. Données, stockage et intégration
> Nous n’utiliserons pas de DB donc nous allons stocker les données dans un fichier externe. Au démarrage du programme, il ira chercher les données dans se fichier puis et quand nous modifierons les données (ajout/ suppression/ modification) le programme s’occupera de faire les modifications dans le fichier aussi.
> Les informations seront stockées en JSON.
> ### 7. Livrables et échéances
> [Voir l’Excel](https://ephec.sharepoint.com/:x:/r/sites/Etudiants-DevII-Python-2025/_layouts/15/Doc.aspx?sourcedoc=%7B840DAEFC-8D69-4550-B5D7-740382DE6AFD%7D&file=Projet-Evaluation.xlsx&action=default&mobileredirect=true)

> ### 8. Critères de validation / acceptation
> * Possibilité de rajouter/ supprimer/ modifier les cartes
> * Utilisation de carte dans le quizz
> * Afficher ses points après un quizz
> * Sauvegarde des cartes en mode hors ligne
> * Affichage hors console (interface graphique (belle si possible))
> * Aucun bug
> ### 9. Ressources et responsabilités
> Gestion du GIT :
> Designe de l’app :
> Gestion de sauvegarde :
> Corp du code :
> Fonctionnalités supplémentaires :
> ### 10. Annexes


***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML  
Comme pour le cahier des charges nous en avons tousse créé un pour ensuite en créé un ensemble.
<img width="633" height="620" alt="Screenshot 2025-11-13 121748" src="https://github.com/user-attachments/assets/297b5afb-36fe-4245-8fac-6d54ff9d2de4" />

## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO
_Principes orienté-objet : définir, instancier et utiliser._  
J'ai sépare le fichier MVP en plusieurs modules (chaque classe a son propre fichier)

[Lien vers le commit](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/1c6fb6e40fc65a71b56320c995e02825a8e45200)


### 4. Séance 2 — @property
_@property : utilisation des getters et setters._  

[utilisation de setteur pour modifier le niveau de connaissance d'une carte](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/1a250baf32d1ca37d65b6fb50e23e1664066c9a2)

### 5. Séance 2 — Containers
_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._  
stoquage des données dans des JSON  
la fonction sauvegarder_cartes modifie ou créé un nouveau fichier pour stoquer toutes les carte du chapitre dans des fichier json 
```py
def charger_cartes(self):# On récupère les cartes depuis le json
    fichier_path = self._get_data_path() 
    if os.path.exists(fichier_path):
        with open(fichier_path, 'r', encoding='utf-8') as f:
            data = json.load(f)
            if isinstance(data, list):
                for carte_data in data:
                    carte = Cartes(
                        carte_data['id'],
                        carte_data['question'],
                        carte_data['reponse'],
                        carte_data.get('img', ""),
                        carte_data.get('niveau', 4)
                    )
                    self.cartes[carte.id] = carte
                    self.idCarte = max(self.idCarte, carte.id + 1)
    else:
        print("Le Chapitre n'existe pas encore.")
```

### 6. Séance 2 — Exception
_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

[lien vers le commit](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/a1de72defa15388836d329fe76ca0a5bd2ad5e82)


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

_* je me suis occupé du fichier main, de la class carte et une partie de la class chapitre. En m'occupent du main je me suis charger de géré une partie de la mise en commun des parties des autres membres du groupe.
_* Nous nous consertions emsembles pour les taches a effectuer. Mis a part cela je me suis occupé de créé le repository sur GitHub.

### 10. Séance 3 — Git
_Expliquer votre usage de Git :_

* _Avant le cours sur les commit je donnais des noms en expliquant vaguement ce que je faisais, et apres je me suis mis a fait des nom bref mais suffisamment précis tout en utilisant les bonnes pratiques_
* _nombre de commits_ : 52
* _utilisation de branches_ : non
* _autres éléments pertinents_ : 
  * création du repository, 
  * Utilisation de la partie projet du GitHub

***

## Bonus
_Lister et expliquer, avec liens github, les éléments valorisants, par exemple:_

* _Qualité du travail remarquable_
  * 52 commit, 
  * création de la class [Cartes](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/modules/carte.py)
  * création en grande partie de la class [Chapitres](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/modules/chapitre.py)
  * création nen grande partie du [main.py](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/main.py)

* _Concepts avancés bien utilisés_
  * séparation des differentes class en different fichier et utilisation d'import pour pouvoir utilisé ses class
  * séparation des class du MVP [voir le commit](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/1c6fb6e40fc65a71b56320c995e02825a8e45200)

* _Réalisation particulièrement intéressante → ajouter lien GitHub_
* _Explications claires et structurées_
* _Nous avons fait des user Story ensemble pour le cahiere des charges._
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

_Dernière mise à jour : [17/12/2025]_