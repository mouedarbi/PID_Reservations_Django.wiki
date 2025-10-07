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
###  Routage des requêtes

| **Nom de la route** | **URL**               | **Méthode** | **Description** |
|----------------------|----------------------|--------------|-----------------|
| artist.index         | /artist/             | GET          | Affiche tous les artistes |
| artist.show          | /artist/{id}         | GET          | Affiche l’artiste dont l’id est fourni dans l’URL |
| artist.create        | /artist/create       | GET          | Affiche un formulaire vide |
| artist.store         | /artist/             | POST         | Persiste les données du formulaire dans la BD |
| artist.edit          | /artist/edit/{id}    | GET          | Affiche un formulaire rempli des données de l’artiste dont l’id est fourni dans l’URL |
| artist.update        | /artist/             | PUT          | Persiste les données du formulaire dans la BD |
| artist.delete        | /artist/{id}         | DELETE       | Supprime de la BD l’artiste dont l’id est fourni dans l’URL |



### Dictionnaire de données

artists
| **NOM**    | **TYPE (long)** | **DESCRIPTION**        | **CONTRAINTES / RÈGLE DE CALCUL** |
|-------------|-----------------|------------------------|-----------------------------------|
| id          | Entier long     | Id de l’artiste        | Clé primaire                     |
| firstname   | Texte (60)      | Prénom de l’artiste    |                                   |
| lastname    | Texte (60)      | Nom de l’artiste       |                                   |

types
| **NOM** | **TYPE (long)** | **DESCRIPTION**                     | **CONTRAINTES / RÈGLE DE CALCUL** |
|----------|-----------------|-------------------------------------|-----------------------------------|
| id       | Entier long     | Id du type                          | Clé primaire                     |
| type     | Texte (60)      | Fonction de l’artiste *(métier)*    |                                   |

artist_type

| **NOM**       | **TYPE (long)** | **DESCRIPTION**                         | **CONTRAINTES / RÈGLE DE CALCUL** |
|----------------|-----------------|-----------------------------------------|-----------------------------------|
| id             | Entier long     | Id de l’artiste                         | Clé primaire                     |
| artist_id      | Entier long     | Id de l’artiste                         | Clé étrangère                    |
| type_id        | Entier long     | Id du type d’artiste                    | Clé étrangère                    |

shows

| **NOM**        | **TYPE (long)** | **DESCRIPTION**                   | **CONTRAINTES / RÈGLE DE CALCUL** |
|----------------|-----------------|-----------------------------------|-----------------------------------|
| id             | Entier long     | Id de l’artiste                   | Clé primaire                     |
| location_id    | Entier long     | Id du lieu *(locations)*          | Clé étrangère, Null autorisé     |
| slug           | Texte (60)      | Label court d’identification      | Titre slugifié automatiquement, Unique |
| title          | Texte (255)     | Titre du spectacle                |                                   |
| poster_url     | Texte (255)     | URL de l’affiche                  | Null autorisé                    |
| bookable       | Boolean         | Réservable ou non                 |                                   |
| price          | Double          | Prix du spectacle                 |                                   |
| description    | Texte long      | Description du spectacle          |                                   |
| created_at     | DATE            | Date de création                  | Null autorisé                    |

localities

| **NOM**       | **TYPE (long)** | **DESCRIPTION**                       | **CONTRAINTES / RÈGLE DE CALCUL** |
|----------------|-----------------|---------------------------------------|-----------------------------------|
| id             | Entier long     | Id de l’artiste                       | Clé primaire                     |
| postal_code    | Texte (6)       | Code postal                           | Unique                           |
| locality       | Texte (60)      | Désignation officielle de la localité | Unique                           |

locations
| **NOM**        | **TYPE (long)** | **DESCRIPTION**                      | **CONTRAINTES / RÈGLE DE CALCUL** |
|----------------|-----------------|--------------------------------------|-----------------------------------|
| id             | Entier long     | Id de l’artiste                      | Clé primaire                     |
| locality_id    | Entier long     | Id de la localité *(localities)*     | Clé étrangère, Null autorisé     |
| slug           | Texte (60)      | Label court d’identification         | Titre slugifié automatiquement, Unique |
| designation    | Texte (60)      | Désignation officielle du lieu       |                                   |
| address        | Texte (255)     | Adresse du lieu                      | Null autorisé                    |
| website        | Texte (255)     | Site Web du lieu                     | Null autorisé                    |
| phone          | Texte (30)      | Numéro de téléphone du lieu          | Null autorisé                    |

collaborations (artist_type_show)

| **NOM**          | **TYPE (long)** | **DESCRIPTION**                                         | **CONTRAINTES / RÈGLE DE CALCUL** |
|-------------------|-----------------|---------------------------------------------------------|-----------------------------------|
| id                | Entier long     | Id de l’artiste                                         | Clé primaire                     |
| artist_type_id    | Entier long     | Id de l’artiste associé à un type *(fonction)*          | Clé étrangère                    |
| show_id           | Entier long     | Id du spectacle                                         | Clé étrangère                    |

TODO : Ajouter les autres dictionnaires de données
## Modalités


## Planning

L’itération 5 doit faire l’objet d’une remise sur le dépôt de versioning en ligne.
