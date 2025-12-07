[text](url)# Validation individuelle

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
`Principes orienté-objet :`

class Carte:

    def _init_(self, id: int, question: str, reponse: str, niveau: int = 1, image=None):

        self.id = id

        self.question = question

        self.repnse = reponse

        self.niveau = niveau

        self.image = image

    def changer_niveau(self, id: int):

        """Change le niveau en fonction d'un id reçu (ex: résultat du quiz)."""

        self.niveau = id
        return self.niveau




class Chapitre:

    def _init_(self, nom: str):

        self.nom = nom

        self.cartes = {}   # dict des cartes : {id: Carte}

    def cree_cartes(self, id: int, question: str, reponse: str):

        """Crée une nouvelle carte et l'ajoute au dictionnaire."""

        self.cartes[id] = Carte(id, question, reponse)


    def cree_titre(self, titre: str):

        """Change le nom du chapitre."""

        self.nom = titre

    def supprimer_carte(self, id: int):

        """Supprime une carte via son id"""
        if id in self.cartes:
            del self.cartes[id]

    def modifier_carte(self, id: int, q: str, r: str, n: int):
        """Modifie question, réponse et niveau d'une carte."""
        if id in self.cartes:
            self.cartes[id].question = q
            self.cartes[id].reponse = r
            self.cartes[id].niveau = n



class FlashCards:

    def _init_(self, chapitre):

        # On garde le chapitre et la liste des IDs des cartes

        self.chapitre = chapitre

        self.ids = list(chapitre.cartes.keys())

        self.index = 0

    def retourner(self):
        """Retourne la réponse de la carte actuelle"""
        id_carte = self.ids[self.index]
        carte = self.chapitre.cartes[id_carte]
        return carte.reponse

    def carte_suivante(self):
        """Passe à la carte suivante et retourne la question."""
        self.index = (self.index + 1) % len(self.ids)
        id_carte = self.ids[self.index]
        carte = self.chapitre.cartes[id_carte]
        return carte.question

    def demarrer(self):
        """Revient au début de la liste des cartes."""
        self.index = 0


### 4. Séance 2 — @property
_@property : utilisation des getters et setters._

[utilisation des getters et setters](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/4572ff26808c5cb2a3c4f64005217ca896663766)


### 5. Séance 2 — Containers
_Structures de données en Python (listes, dictionnaires, ensembles, tuples…)._

[Utilisation des Containers](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/6f7f62a1c12834234f0696f79fcb1e6a86a984cf)

### 6. Séance 2 — Exception
_Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper._

[utilisation des exceptions pour gérer les erreurs](https://github.com/Wiwi-Stevant/Projet_Dev_II/commit/cd20193d55f65e762c4dcab34f124bba6cf56a10)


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