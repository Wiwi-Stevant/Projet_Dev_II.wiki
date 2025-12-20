# Validation individuelle

***

## Nom de l’étudiant
STEVANT William

***

## Rédiger un cahier des charges fonctionnel
### 1. Séance 1 — Cahier des charges
Nous avons chacun rédigé un cahier des charges différent, puis nous les avons mis en commun afin d’en créer un unique regroupant les meilleures idées de chacun.  
**Voici mon cahier des charges original :**

```md
# Cahier des charges
## Demande de Mr. Jean-Révise - 30 octobre 2025

### 1. Contexte et définition du problème
Mr. Jean-Révise en a marre de se faire des petites fiches sur des feuilles de papier pour réviser. Il souhaiterait donc que nous lui faisons un programme qui lui permettrais de pouvoir faire ses petites fiches et de les réviser.
### 2. Objectifs du projet
Notre projet est de créer une app permettant de faire nos propre flash card et y intégrer un système de test pour tester ses connaissances.
### 3. Périmètre et limites
Faire le tout en python et y ajouter une interface graphique pour rendre le tout plus accessible.
### 4. Fonctionnalités attendues
*	Création de flash card 
*	Pouvoir révisé sur les cartes déjà existante 
*	Faire un quizz qui utilise les flash card 
*	Affichage du score
*	Sauvegardé dans un fichier (pour le pas utiliser de DB et pouvoir rester sans connexion)
*	Mise en place d’un mode sombre et un mode lumineux 
### 5. Contraintes techniques et autres
En mode hors connexion
### 6. Données, stockage et intégration
Nous n’utiliserons pas de DB donc nous allons stocker les données dans un fichier externe. Au démarrage du programme, il ira chercher les données dans se fichier puis et quand nous modifierons les données (ajout/ suppression/ modification) le programme s’occupera de faire les modifications dans le fichier aussi.
Les informations seront stockées en JSON.
### 7. Livrables et échéances
[Voir l’Excel](https://ephec.sharepoint.com/:x:/r/sites/Etudiants-DevII-Python-2025/_layouts/15/Doc.aspx?sourcedoc=%7B840DAEFC-8D69-4550-B5D7-740382DE6AFD%7D&file=Projet-Evaluation.xlsx&action=default&mobileredirect=true)

### 8. Critères de validation / acceptation
* Possibilité de rajouter/ supprimer/ modifier les cartes
* Utilisation de carte dans le quizz
* Afficher ses points après un quizz
* Sauvegarde des cartes en mode hors ligne
* Affichage hors console (interface graphique (belle si possible))
* Aucun bug
### 9. Ressources et responsabilités
Gestion du GIT :
Designe de l’app :
Gestion de sauvegarde :
Corp du code :
Fonctionnalités supplémentaires :
### 10. Annexes
```

***

## Concevoir et modéliser une solution sur base d’un cahier des charges
### 2. Séance 1 — Diagramme UML  
Comme pour le cahier des charges, nous en avons chacun rédigé un afin de pouvoir ensuite en créer un version commune.
<img width="633" height="620" alt="Screenshot 2025-11-13 121748" src="https://github.com/user-attachments/assets/297b5afb-36fe-4245-8fac-6d54ff9d2de4" />

***

## Écrire une application Python, en suivant les bonnes pratiques de programmation
### 3. Séance 1 — Base OO
_Principes orienté-objet : définir, instancier et utiliser._  
J’ai séparé le fichier MVP en plusieurs modules, de manière à ce que chaque classe dispose de son propre fichier.

[Lien vers le commit](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/1c6fb6e40fc65a71b56320c995e02825a8e45200)

***

### 4. Séance 2 — @property
_@property : utilisation des getters et setters._  

À la ligne 9 du fichier `carte.py`, j’ai utilisé un [setteur](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/1a250baf32d1ca37d65b6fb50e23e1664066c9a2) afin de modifier le niveau de connaissance d’une carte.

```py
def set_niveau(self, niveau):
    self.niveau = niveau
```

***

### 5. Séance 2 — Containers
_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._    
La fonction `sauvegarder_cartes`, située dans la class `Chapitres`, modifie ou crée un fichier destiné à stocker toutes les cartes du chapitre au format JSON

```py
# ----------- dans la class Chapitres -------------

def sauvegarder_cartes(self):  # On sauvegarde les cartes dans le json
    data_cartes = [carte.jsonification() for carte in self.cartes.values()]
    fichier_path = self._get_data_path()
    with open(fichier_path, 'w', encoding='utf-8') as f:
        json.dump(data_cartes, f, ensure_ascii=False, indent=4)
    print(f"chapitre {self.nom} sauvgardé dans {fichier_path}.")

# ------------dans la class Cartes ------------------

def jsonification(self): # on met la carte en json pour la sauvgarde
    return {
        "id": self.id,
        "reponse": self.reponse,
        "question": self.question,
        "img": self.img,
        "niveau": self.niveau
    }
```

***

### 6. Séance 2 — Exception
_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._  
Je n’ai pas créé d’exception personnalisée, **mais** j’ai tout de même géré une erreur lorsque le fichier JSON n’est pas trouvé.

```py
def charger_cartes(self):# On récupère les cartes depuis le json
    fichier_path = self._get_data_path() 
    try :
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
    except FileNotFoundError:
        print("Le Chapitre n'existe pas encore.")
```

***

### 7. Séance 2 — Avancé
_Utilisation d’au moins trois fonctionnalités parmi :_  
Aucun

***

## Valider le code produit  
### 8. Séance 3 — Spécifications et tests unitaires  
Aucun

***

## Comprendre et participer à l’organisation d’un projet informatique
### 9. Séance 3 — Participation
_Expliquer votre apport dans le projet :_
* Je me suis occupé en grande partie du fichier `main.py`, de la class `Carte` ainsi que d’une partie de la class `Chapitre`. En travaillant sur le main, j’ai également pris en charge une partie de l’intégration du travail des autres membres du groupe grâce aux imports.
* J’ai créé le repository GitHub du projet ainsi que l’architecture du projet.

***

### 10. Séance 3 — Git
_Expliquer votre usage de Git :_  
* Avant le cours sur les commits, je donnais des noms assez vagues décrivant grossièrement ce que je faisais. Après ce cours, j’ai commencé à utiliser des noms plus courts mais suffisamment précis, tout en respectant les bonnes pratiques.
* **Nombre de commits :** 53
* **Utilisation de branches :** non
* **Autres éléments pertinents :**
  * Création du repository GitHub,
  * Utilisation de la section Projects pour organiser le travail.

***

## Bonus
_Lister et expliquer, avec liens github, les éléments valorisants, par exemple:_  
* **Qualité du travail remarquable**
  * 53 commits, 
  * création de la class [Cartes](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/modules/carte.py)
  * création en grande partie de la class [Chapitres](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/modules/chapitre.py)
  * Réalisation en grande partie du fichier [main.py](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/main.py)

* _Concepts avancés bien utilisés_
  * séparation des différentes classes dans des fichiers distincts et utilisation d’imports pour pouvoir les exploiter correctement,
  * restructuration des classes du MVP - [voir le commit](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/1c6fb6e40fc65a71b56320c995e02825a8e45200)

* _Réalisation particulièrement intéressante → ajouter lien GitHub_
  * création de la fonction [sauvegarder_cartes](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/12f27d93805a7569f663e7c02ad0f3b2f9594b28) permettant de générer ou mettre à jour des fichiers JSON contenant les cartes d’un chapitre.
* _Explications claires et structurées_
  * - Nous avons rédigé les *user stories* ensemble afin d’élaborer le cahier des charges.

### _Exemples supplémentaires possibles :_
* _Application exploitant une base de données_
  * Notre client souhaitait une application fonctionnant hors ligne. J’ai donc créé la fonction [sauvegarder_cartes](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/12f27d93805a7569f663e7c02ad0f3b2f9594b28) afin d’enregistrer localement les données saisies par les utilisateurs au format JSON.
* _Packaging complet d’une application (exécutable autonome)_
  * Nous avons conçu deux fichiers principaux pour lancer le projet :
  * `main.py` pour l’affichage en console,
  * `mainGUI.py` pour lancer l’interface graphique.

***

_Dernière mise à jour : [20/12/2025]_