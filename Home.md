# Page principale du projet

***

## Infos
### Membres du groupe
* Étudiant 1 — FOFANA Oumou
* Étudiant 2 — KAWALKOUSKY Anthony
* Étudiant 3 — LELIEVRE Léo
* Étudiant 4 — STEVANT William

### Sujet du groupe
Jean-Révise est un étudiant passionné d’histoire qui a du mal à s’organiser.  
Afin de l’aider, nous avons conçu une application simple, agréable et utilisable hors ligne, qui lui permet de créer ses propres flashcards. En complément, le programme propose des quiz interactifs pour s’entraîner et renforcer la mémorisation de ses cartes.

***
## Validations individuelles
* [Validation Étudiant 1 – FOFANA Oumou](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/Validation_Etudiant1.md)
* [Validation Étudiant 2 – KAWALKOUSKY Anthony](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/Validation_Etudiant2.md)
* [Validation Étudiant 3 – LELIEVRE Léo](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/Validation_LELIEVRE_Leo.md)
* [Validation Étudiant 4 – STEVANT William](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/Validation_Etudiant4.md)

***
## Projet
### 1. Rédiger un cahier des charges fonctionnel  
**1.1 Cahier des Charges**  
Pour élaborer le cahier des charges, chaque membre du groupe en a d’abord rédigé un individuellement. Nous avons ensuite combiné ces documents afin de créer une version commune regroupant les meilleures idées de chacun.   
Voici le cahier des charges final :  
[Lien vers le cahier des charges](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/Cahier_des_charges.md)

**Fournir le texte de la conversation réalisée avec le chatbot !**
→ [Échange avec le bot](https://chatgpt.com/share/69220946-afd8-8008-b0e6-3715a93fa7e8)

***
### 2. Concevoir et modéliser une solution sur base d’un cahier des charges
**2.1 Diagrammes de classes**
Nous avons chacun réalisé un UML distinct, puis nous avons fusionné nos travaux afin d’obtenir un diagramme final intégrant les caractéristiques de chacun.  
Voici le résultat UML de notre groupe :  
* [Voir UML](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/2.1-Diagrammes-de-classes)
> (++) Les diagrammes UML sont corrects et répondent au besoin.

**2.2 EPIC / User stories**  
Pour mieux cerner les besoins de notre projet, nous avons élaboré des EPIC stories en complément du cahier des charges.
* [Voir les Epic / User stories](https://github.com/Wiwi-Stevant/Projet_Dev_II/wiki/2.2-EPIC---User-stories)
> (+) L’application est découpée en EPIC et User Stories.

**2.3 Application obtenue**  
Nous avons réalisé deux fichiers distincts pour lancer le projet :
* [Main.py](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/main.py) : permet d’exécuter le programme en version console.
* [MainGUI.py](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/mainGUI.py) : permet d’exécuter le programme avec une interface graphique utilisateur.
> (+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli).

***
### 3. Écrire une application Python en suivant les bonnes pratiques de programmation
**3.1 Bonnes pratiques**  
Pour ce projet, nous avons veillé à respecter un maximum de bonnes pratiques :
* Nous avons utilisé des noms de variables explicites, permettant de comprendre immédiatement leur utilité.
* Nous avons respecté les conventions du style PEP8 :
  * L’indentation utilisée est de 4 espaces.
  * Une ligne vide est laissée entre chaque fonction.
* Chaque classe est définie dans un fichier dédié.
* L’organisation de nos fichiers est claire et structurée
> (+) Respect des bonnes pratiques : choix des variables, style PEP8, structures de contrôle claires, mise en page…

**3.2 IDE et Linter**  
Nous avons utilisé `Pylint` dans `Visual Studio Code` afin d’améliorer la qualité et la conformité de notre code au style PEP8.
Les seuls éléments qui ne respectent pas entièrement la convention sont certaines lignes dépassant les 72 caractères. Nous avons toutefois fait de notre mieux pour réduire ces dépassements et suivre cette norme autant que possible. 
> (+) Utilisation d’un IDE avec un linter adéquatement configuré.

**3.3 MVP**
Pour le **MVP**, nous avons opté pour une solution simple : des questions codées en dur et un affichage basique dans la console. Les questions s’affichent, puis la réponse apparaît lorsque l’utilisateur appuie sur une touche.  
Nous avons néanmoins respecté les principes de la programmation orientée objet en structurant notre code autour de classes.
-> [Lien vers le fichier du MVP](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/MVP/mvpLeo.py)
> (+) Un MVP a été réalisé.

**3.4 Interface console**  
Au lancement du [main.py](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/main.py), une fonction est exécutée afin d’afficher le menu présenté ci‑dessous. Lorsque l’utilisateur sélectionne une option, la fonction correspondant à ce choix est alors appelée.  
```
 ===== Menu Principal =====
Bonjour, quelle option souhaitez-vous exécuter ?
    => 1. Lancer le quiz
    => 2. Lancer les flashcards
    => 3. Gérer les chapitres
    => 4. Quitter

Veuillez entrer le numéro de l'option : 1


 ===== Quiz =====
Quel chapitre voulez-vous utiliser pour le quiz ?
 => chapitre vide
 => exempleQuestions
 => git
 => pays
 => projet dev 2
 => test 2
 => test
 => toto

Veuillez entrer le nom du chapitre : git

 [===== git =====]
Tapez 'q' pour quitter à tout moment.


Question : quel commande permet de récuperer les modification de tout les autres utilisateur qui ont push leur code au préalable ?
Entrez votre réponse : git clone 

    => Mauvaise réponse !
La bonne réponse était git pull
...
```
Nous avons fait de notre mieux pour rendre l’affichage graphique agréable à utiliser, en alignant le texte de la manière la plus cohérente possible.  
> (+++) Programme Python interactif avec interface en ligne de commande claire et documentée.

**3.5 Cohérence**
> (+) Le code correspond aux diagrammes de classes.

**3.6 Interface GUI**  
[Lien vers le fichier mainGUI.py](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/mainGUI.py)  
> (+++) Programme Python interactif avec interface graphique claire et ergonomique.

**3.7 Fichiers**  
Nous avons séparé le projet en plusieur fichier.  
Voici l'architecture des dossiers du projet.
```py
|- data
   |- fichier de sauvgarde des chapitre 
|- images
   |- fichier de stockage des images des cartes 
|- img
   |- fichier de stockage des images pour le GUI
|- modules
   |- carte.py
   |- chapitre.py
   |- flashcard.py
   |- interface.py
   |- quiz.py
|- MVP
   |- mvpLeo.py (main)
   |- mvpCarte.py
   |- mvpChapitre.py
   |- mvpFlashcard.py
   |- mvpQuiz.py
|- test
   |- utilitaire.py
main.py
mainGUI.py
README.md
```
De plus, quand un utilisateur veux ajouté un nouveau chapitre, un JSON est créé. Et lorsque nous voulons récupérer les carte, on vas les cherché directement dans un JSON.  
> (++) Manipulation de fichiers.

**3.8 Qualité**
> (+++) Application de qualité : technique, stable, sans bug.

***
### 4. Valider le code produit
**4.1 Testing**  
[Tests](https://github.com/Wiwi-Stevant/Projet_Dev_II/blob/main/test/test_utilitaires.py)  
Les tests unitaires du projet ont été réalisés a l'aide de unittest. Ils permettent de valider le bon fonctionnement des éléments importants de certaines classes
Les tests sont dédiés aux classes Cartes, FlashCards et Quiz.  
On peut tester : 
* la jsonification des cartes
* la génération des cartes au lancement du mode FlashCards
* l'initialisation du quiz
* le choix d'une carte valide pour une question
* la gestion d'une réponse d'une question ouverte  

Chaque test est fait de manière isolée pour qu'aucun autre élément du jeu n'influence le test.
Les tests couvrent les éléments les plus importants dans la gestion des cartes et d'un quiz
> (++) Tests réalisés, politique de tests et code coverage.
***
### 5. Comprendre et participer à l’organisation d’un projet informatique
**5.1 Projet**
> (++) Lister ce que vous avez réalisé ou non pour chacune des étapes d’un projet informatique :

1. Analyse
* Nous avons parlé avec le client pour mieux comprendre ses attente par rapport au projet. 
* Nous avons aussi longuement parlé entre nous pour savoir de quel maniere allons nous procéder 
2. Planning
3. Design
4. Développement
5. Testing
6. Déploiement
7. Maintenance
8. Évaluation

***
_Dernière mise à jour : [02/01/2026]_