Ce logiciel a été développé pour le ministère de de l’éducation de la République du Sealand (SRYEM), afin d’améliorer l’enseignement 
secondaire à l’école en créant un outil d’évaluation des élèves à fournir aux enseignements pour faciliter la gestion et la préparation de tests et examens en ligne.

## Grâce à ce logiciel, il est possible de : 
* créer un fichier Vcard contenant les coordonnées de contact d'un professeur \n
  -> commande : create_Vcard, il faut ensuite rentrer les informations de contact du professeur

* définir un ensemble de questions et de les exporter
  -> commande : create_exam <nom de l'examen>
 
* choisir des questions parmi une large sélection dans la banque de questions
  -> commande : selectQuestion <id de la question>

* rechercher, d’afficher et de sélectionner des questions
  -> commande : search_question <id de la question>

* faire des examens simulés, avec des rapports d’examen à la fin
  ->commande : simulate <nom de l'examen>

* vérifier la qualité des données pour l’examen
  ->commande : submit <nom de l'examen>

* comparer différents profils d’examens avec un ou plusieurs fichiers différents de la banque de questions
  ->commande : compare <nom de l'examen 1> <nom de l'examen 2>
    Il est possible de mettre autant d'examens que nécessaire.

Note : les arguments des commandes sont écris entre <>.