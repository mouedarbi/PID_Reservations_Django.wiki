## Introduction

L’objectif de cette quatrième itération consiste à ajouter les fonctionnalités suivantes :

5. Réaliser le mapping Objet-Relationnel d’une table avec clé étrangère en relation One-To-Many et Many-To-Many conformément au schéma de base de données et à la syntaxe de l’ORM proposé par le framework ;

    - Modifier une entité prédéfinie ;

    - Générer et personnaliser l’entité ;

    - Générer et personnaliser les jeux de données (fixtures/seeder).

6. Implémenter, en utilisant la syntaxe du moteur de template, un template de type

    - « fiche produit » (afficher en détail un produit avec tous les sous-éléments liés par la relation entre les entités),

    - « formulaire ajouter un sous-élément existant » (fragment de page),

    - « formulaire supprimer un sous-élément existant » (fragment de page),

    - « formulaire nouveau sous-élément »,

    - « formulaire supprimer un produit possédant des sous-éléments » (fragment de page) ;

7. Implémenter dans un contrôleur les méthodes chargées

    - d’extraire de la table un produit et ses sous-éléments liés et l’afficher dans le template de type fiche ;

    - de récupérer, valider les données de formulaire, ajouter un sous-élément existant et le mettre à jour dans la base de données,

    - de récupérer, valider les données de formulaire, créer un nouveau sous-élément lié et l’insérer dans la base de données,

    - de récupérer, valider les données de formulaire, ajouter un nouveau sous-élément et le mettre à jour dans la base de données,

    - de supprimer de la base de données un produit précis et gérer la suppression des données liées en cascade ;

8. Définir les routes permettant l’affichage de la page Web et la gestion des formulaires qui affiche la fiche ;

9. Terminer le mapping Objet-Relationnel de la base de données en terminant par les tables possédant des clés étrangères.

## Références

Le tutoriel à suivre et adapter est le roadmap intitulé Backend Kit (chapitres 5 et 6).
### Routage des requêtes


### Dictionnaire de données

artists

types

artist_type

shows

localities

locations

collaborations (artist_type_show)

TODO : Ajouter les autres dictionnaires de données
## Modalités


## Planning

L’itération 5 doit faire l’objet d’une remise sur le dépôt de versioning en ligne.
