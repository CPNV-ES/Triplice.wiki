# Bienvenue sur la page du projet **Looper**.

## Stratégie de travail 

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

# MCD

Pour créer notre MCD, nous nous sommes basé sur les informations suivantes:

* Un enseignant peut créer un exercice
* Un exercice peut contenir plusieurs questions
* Un exercice possède un status (exemple: création en cours, validé et clôturé)
* Chaque question possède un type de réponse attendue (par exemple: 1 ligne, plusieurs lignes, etc...)

* Un élève peut répondre à plusieurs questions
* Le nom de l'élève n'est pas demandé, nous n'enregistrons que la date et l'heure de la prise de l'exercice

# MLD

Notre base de données contiendra les tables suivantes:

### ExerciceStatus
**status** de type VARCHAR, permet de savoir à quelle étape est l'exercice

### Exercices
**name** de type VARCHAR, permet de donner un nom à l'exercice

### Questions
**label** de type VARCHAR, contient 