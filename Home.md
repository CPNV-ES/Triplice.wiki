# Bienvenue sur la page du projet **Looper**.

## Stratégie de travail
`30.08.2019`
### Méthode de livraison

L'équipe Triplice compte livrer le projet **Looper** et son _Wiki_ par le biais d'un lien GitHub.
Ce lien sera envoyé à l'adresse Email du client _Nicolas Glassey_.

### Gestion de l'équipe

Tout d'abord Damien réfléchira aux fonctionnalités du professeur sur le site.
Diogo quand à lui regardera aux fonctionnalités des élèves sur le site.

Ils mettront leur schémas en commun après 20 minutes.

Pour la création de l'UML, Damien s'occupera de la réalisation finale de celui-ci.

Diogo sera la personne en charge de mettre à jour le _Wiki_ dès que nécessaire.

Xavier Schwab aura la casquette du _Reviewer_, c'est à dire qu'il vérifiera souvent que nous suivions le bon chemin.

Quand celui-ci est absent, Diogo et Damien auront la casquette du Reviewer et vérifierons chacun le travail de l'autre afin d'éviter tout écart. 

### Délais de livraison

L'équipe doit fournir le wiki contenant _la stratégie de travail_ pour 14h le 30 août 2019.

L'équipe doit ensuite fournir une première version de l'UML à 15h le 30 août 2019.

## UML

Nous avons choisi de séparer le type d'utilisateur pour une question de lisibilité, mais toute personne peut avoir le rôle d'élève comme celui d'enseignant.

**L'élève**
* Peut choisir un exercice sur tous ceux disponibles
* Peut répondre aux questions 
* Peut rendre l'exercice
* Peut corriger un ancien exercice

**L'enseignant**
* Peut créer un exercice
* Peut modifier un exercice
* Peut effacer un exercice en cours de création
* Peut créer des questions sur son exercice
* Peut effacer ces questions
* Peut valider l'exercice
* Peut voir les réponses de l'exercice
* Peut clôturer l'exercice (plus personne ne pourra répondre aux questions)
* Peut effacer un exercice terminé

![UML](https://image.noelshack.com/fichiers/2019/35/5/1567168911-uml100.png)

## Stratégie de travail#2
`03.09.2019`

Damien créera un MCD de la base de données.
Puis Xavier fera tous les cas d'utilisation concernant l'élève,
Quand à Diogo, il créera tous les cas d'utilisations pour l'enseignant.

A 8h30, Xavier et Diogo vérifierons avec Damien le bon déroulement du MCD. Si celui-ci est validé par les 2 Damien fera un MLD.
Quand à Xavier et Diogo finirons les Uses Cases.
A 10h, Damien et Xavier regarderont ensemble les use cases et diogo mettra à jour le wiki afin d'ajouter le MCD et MLD.

A 10h15 nous nous retrouverons pour mettre corriger les éventuelles erreurs dans les cas d'utilisation.

## MCD

Pour créer notre MCD, nous nous sommes basé sur les informations suivantes:

* Un enseignant peut créer un exercice
* Un exercice peut contenir plusieurs questions
* Un exercice possède un status (exemple: création en cours, validé et clôturé)
* Chaque question possède un type de réponse attendue (par exemple: 1 ligne, plusieurs lignes, etc...)

* Un élève peut répondre à plusieurs questions
* Le nom de l'élève n'est pas demandé, nous n'enregistrons que la date et l'heure de la prise de l'exercice

![MCD](http://image.noelshack.com/fichiers/2019/36/2/1567498920-mld.png)


## MLD

Notre base de données contiendra les tables suivantes:

![MLD](http://image.noelshack.com/fichiers/2019/36/2/1567498857-mld.png)

### ExerciceStatus
**status** de type VARCHAR, permet de savoir à quelle étape est l'exercice

### Exercices
**name** de type VARCHAR, permet de donner un nom à l'exercice
**fkExerciseStatus** de type INT, permet de définir si l'état actuel de l'exercice (création en cours, validé et clôturé) 

### Questions
**label** de type VARCHAR, contient le texte de notre question
**fkExercise** de type INT, permet de lier la question à un exercice 
**fkQuestionType** de type INT, permet de connaître le type de réponse attendue 

### QuestionsTypes
**type** de type VARCHAR, permet de savoir le type de réponses attendues

### Answers
**content** de type TEXT, contient la réponse d'une question
**fkQuestion** de type INT, permet de savoir à quelle question nous répondons
**fkTake** de type INT, permet de savoir qui a répondu à la question

### Takes
**saveTime** de type DATETIME, permet de savoir quand et à quelle heure la question à été prise

si deux personnes prennent un exercice au même temps, cela créera 2 entrées, permettant de savoir qui à répondu quoi.

## Stratégie de travail#3
`03.09.2019`

Le 06.09.2019, nous mettrons en place nos critères d'acceptation avant de démarrer la stratégie 3.

Le 06.09.2019, l'équipe _Triplice_ se connectera sur le sous-domaine MyCPNV fourni par _Pascal Hurni_ afin de créer les identifiants pour les différents services dont nous aurons besoin.

Damien s'occupera de créer le script permettant de créer la base de données et les différentes tables.
Xavier s'occupera de créer la page d'accueil et take an exercice.
Diogo fera l'interface de la page manage an exercice.
Damien fera la page create an exercice.