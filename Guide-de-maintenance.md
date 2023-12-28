Dans ce projet lié à la réalisation d'un logiciel informatique pour la gestion et préparation de tests et examens en ligne pour le ministère de l'éducation (SRYEM) pour but d'améliorer l'enseignement secondaire à l'école en mettant en place un outil d'évaluation des élèves à fournir aux enseignements pour faciliter l'apprentissage. 

## Organisation du programme : 
Lors de la phase de l'évolution et de maintenance de ce projet, nous avons reçu le code du logiciel de gestion et de préparation d'examens, il y avait énormément d'éléments qui manquaient au vue d'un problème du groupe précédent ainsi on a identifié les éléments qui fonctionnaient, on a aussi crée des issues des éléments à corriger que nous avons implémenté et enfin il reste d'autres éléments qui devront être corriger dans un futur pour un déploiement du logiciel afin qu'il soit fonctionnel.

## Les éléments fonctionnels : 

Parmi les choses qui ont fonctionnées dés le début on trouve : 

### Les parsers : 

* Le fichier **giftParser.js** contient 15 fonctions toutes ces fonctions sont bien structurées et ont l'air de bien fonctionner.

* Le fichier **vCardParser.js** comme le fichier précédent qui réalise le parse il est constitué de 15 fonctions qui fonctionne correctement.

### Les services :

* Le fichier examService.js permet d'appeler des commandes pour réaliser des fonctionnalités liées aux examens comme la recherche des questions, l'affichage de toutes les questions, l'ajout d'une question etc..
* Il contient 13 fonction chaque fonction permet d'effectuer une fonctionnalité.
* Le fichier questionService.js appelle des commandes pour réaliser des fonctionnalités liées aux questions comme l'affichage de l'énonce et  des choix possible, l'affichage des réponses etc..
* Il contient 8 fonctions.

## Les éléments non fonctionnels  : 

Parmi les choses qui ne fonctionnent pas dans la version fournie on trouve les commandes sont  les fonctions qui permettent de réaliser l'ensemble des fonctionnalités nécessaires pour le bon fonctionnement du logiciel pami ces commandes on trouve: addQuestion.js, checkExamQality.js, compareExams.js, createExam.js,createVCard.js,deleteQuestion.js,listeQuestion.js,selectQuestion.js,simulateExam.js, viewExamProfile.js ainsi que le caporalCli.js qui est considéré comme le moteur du logiciel

## Issues corrigées : 

On a corrigé les issues suivantes : 

* **searchAndModifyQuestions.js** : ne contient pas de code permettant de rechercher une question de la base de donnée. Il faut donc l'ajouter.

* **DeleteQuestion.js:** Le fichier DeleteQuestion déjà existant ne fonctionne pas, elle ne supprime pas les questions. Il faut rédiger une nouvelle question DeleteQuestion. Il faut permettre à l’utilisateur de supprimer des questions d’un formulaire en sélectionnant le formulaire, en choisissant les numéros de questions a supprimer, enfin il faut mettre a jour le fichier du formulaire avec les questions restantes. 

* **compareExam.js** : Il faut modifier le fichier compareExam.js qui sert à comparer des examens. Le fichier actuel ne fonctionne pas donc il faut le modifier.

* **createVcard.js** : Le fichier createVcard.js ne permet pas de sauvegarder de fichier Vcard.Il faut donc ajouter cette fonctionnalité.

* **AddQuestion.js** : Le fichier AddQuestion déjà existante ne fonctionne pas, elle ne sert pas à ajouter des questions. Il faut rédiger une nouvelle question AddNewQuestion qui sera composée d’une classe question où il y a de nombreuses informations sur la question et il faut aussi intégrer deux fonctions choose et createQuestion, sans oublier une fonction de lecture pour pouvoir afficher le contenu des questions.

* **CaporalCLi.js** : Modification de la totalité du fichier CaporalCLI qui sert à appeler les commandes créés. Le fichier actuel ne contient que des commentaires et pas de codes.

* **checkExamQuality** : **Modification du fichier "checkExamQuality" qui doit vérifier la qualité des données d'un examen. Le module "checkExamQuality" actuel ne fonctionne pas. Il faut le revoir dans son entièreté.

* **modifyQuestion** : Il faut créer un module "modifyQuestion" qui permet de modifier une question existante. Il s'agit d'un besoin qui était mentionné dans le cahier des charges.

## Préparation et cahier de recettes : 
Voici le lien pour accéder au cahier de recettes contenant le plan de test et les résultats : https://docs.google.com/document/d/14qygMBm12jnXd4MmvWEoVGvAxbEOQ-4tee3C1R0G1qg/edit