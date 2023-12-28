# Dans ce projet lié à la réalisation d'un logiciel informatique pour la gestion et préparation de tests et examens en ligne pour le ministère de l'éducation (SRYEM) pour but d'améliorer l'enseignement secondaire à l'école en mettant en place un outil d'évaluation des élèves à fournir aux enseignements pour faciliter l'apprentissage. 

## Organisation du programme : 
## Lors de la phase de l'évolution et de maitenance de ce projet, nous avons reçu le code du logiciel de gestion et de préparation d'examens, il y avait énormément d'éléments qui manquaient au vue d'un problème du groupe précédent ainsi on a identifié les éléments qui fonctionnaient, on a aussi crée des issues des éléments à corriger que nous avons implémenté et enfin il reste d'autres éléments qui devront être corriger dans un futur pour un déploiement du logiciel afin qu'il soit fonctionnel.

**Les éléments fonctionnels : **

Parmi les choses qui ont fonctionnées dés le début on trouve : 

-Les parsers : 

1- le fichier **giftParser.js** contient 15 fonctions toutes ces fonctions sont bien structurées et ont l'air de bien fonctionner.

2- le fichier **vCardParser.js** comme le fichier précédent qui réalise le parse il est constitué de 15 fonctions qui fonctionne correctement.

-Les services :

1- le fichier examService.js permet d'appeler des commandes pour réaliser des fonctionnalités liées aux examens comme la recherche des questions, l'affichage de toutes les questions, l'ajout d'une question etc..
il contient 13 fonction chaque fonction permet d'ffectuer une fonctionnalité.

2- le fichier questionService.jsd'appeler des commandes pour réaliser des fonctionnalités liées aux questions comme l'affichage de l'énonce et  des choix possible, l'affichage des réponses etc..
il contient 8 fonctions.

**Les éléments non fonctionnels  : **

Parmi les choses qui ne fonctionnent pas dans la version fournie on trouve les commandes sont  les fonctions qui permettent de réaliser l'ensemble des fonctionnalités nécessaires pour le bon focntionnement du logiciel pami ces commandes on touve: addQuestion.js, checkExamQality.js, compareExams.js, createExam.js,createVCard.js,deleteQuestion.js,listeQuestion.js,selectQuestion.js,simulateExam.js, viewExamProfile.js ainsi que le caporalCli.js qui est considéré comme le moteur du logiciel