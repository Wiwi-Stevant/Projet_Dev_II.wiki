# Cahier des charges – Projet Python

## 1. Contexte et définition du problème
M. Jean-Révise est un étudiant passionné d’histoire qui a du mal a s’organiser. Il cherche une méthode simple, agréable et hors ligne pour retenir ses cours et connaissances. 

## 2. Objectifs du projet
* Fournir une interface graphique intuitive pour réviser des fiches de manière interactive.
* Permettre l’ajout, la modification et la suppression de fiches de révision.
* Offrir une solution 100 % hors ligne, sans dépendance Internet.
* Suivre les progrès et afficher des statistiques simples (ex : nombre de fiches bien connues, fiches à revoir).

## 3. Périmètre et limites
**Périmètre :**
* Faire le tout en python
* Application en locale
* Gestion et révision de cartes mémoires
* Système de quizz interactif
* Suivi des performances
* GUI

**Limites :**
* Pas de version web ou mobile dans cette phase.
* Pas de connexion à des bases de données externes : stockage local uniquement.

## 4. Fonctionnalités attendues¨
* **Gestion de cartes:** Création, suppression de cartes avec le texte, image, son. Organisation par catégories.
* **Mode révision:** Affichage des cartes en recto-verso, marquage "connue / à revoir", répétition espacée possible.
* **Mode quiz:** QCM, vrai/faux, ou saisie libre; score et correction automatique.
* **Statistiques:** Suivi du taux de réussite, progression par thème, nombre de cartes maitrisées.
* **Interface utilisateur:** Navigation intuitive, design épuré, mode clair / sombre, retour visuel et sonore facultatif.
* **Sauvegarde:** Sauvegarde automatique locale et possibilité d'export / import des données.

## 5. Contraintes techniques et autres
* Nous devons utiliser python 3.x, et au niveau des outils imposés, nous devons nous servir de Github. Il faut également que l'application se lance rapidement et qu'elle ne consomme pas trop de ressources.

## 6. Données, stockage et intégration
* Les données seront stockées sous format JSON dans un fichier externe.

## 7. Livrables et échéances
* [_Voir l'excel_](https://ephec.sharepoint.com/:x:/r/sites/Etudiants-DevII-Python-2025/_layouts/15/Doc.aspx?sourcedoc=%7B840DAEFC-8D69-4550-B5D7-740382DE6AFD%7D&file=Projet-Evaluation.xlsx&action=default&mobileredirect=true)

## 8. Critères de validation / acceptation
* Possibilité de rajouter / supprimer / modifier les cartes
* Utilisation de carte dans le quizz
* Afficher ses points après un quizz
* Sauvegarde des cartes en mode hors ligne
* Affichage par interface graphique et utilisation en console
* Aucun bug
* Le système de progression fonctionne: les fiches marquées comme "non maîtrisées", reviennent plus souvent
* Statistiques de l'évolution du joueur

## 9. Ressources et responsabilités
* 

## 10. Annexes
* [Voir UML](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/2.1-Diagrammes-de-classes)