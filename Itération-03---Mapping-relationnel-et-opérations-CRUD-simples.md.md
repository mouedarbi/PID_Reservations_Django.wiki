## Introduction

L’objectif de cette troisième itération consiste à vous inspirer du tutoriel précédent et suivre en parallèle un autre support tel que la documentation officielle du framework afin d’approfondir les notions. Il s’agit d’une mini-phase de travail sur l’autonomie : savoir transposer et adapter les instructions à un nouveau cas.
Les notions abordées seront :

- Le mapping relationnel simple d’une entité sans faire de relation avec d’autres ;

- L’implémentation des opérations CRUD de base ;

- La gestion des formulaires et la validation des données ;

- La sécurité des applications Web.
Dans une application Web les formulaires permettent d’ajouter et de modifier des données. Cependant, il faut veiller à la validité des nouvelles données fournies par l’utilisateur pour des raisons à la fois de sécurité mais aussi d’intégrité et de cohérence des données stockées.
## Modalités

Veuillez mettre en œuvre les fonctionnalités suivantes :

1. Réaliser le mapping Objet-Relationnel d’une table **sans clé étrangère** de la base de données conformément au schéma de base de données et à la syntaxe de l’ORM proposé par le framework :
   - a. Générer et personnaliser l’entité ou modèle ;
   - b. Générer et personnaliser les jeux de données *(fixtures / seeder)*.

2. Implémenter, en utilisant la syntaxe du moteur de template, les templates de type :
   - a. « liste de produits » *(afficher tous les produits)* ;
   - b. « fiche produit » *(afficher un seul produit avec tous les détails)* ;
   - c. « formulaire nouveau produit »
   - d. « formulaire modifier un produit »,

   - e.« formulaire supprimer un produit » (fragment dans la page fiche produit) ;

3. Implémenter dans un contrôleur les méthodes chargées

   - a. d’extraire les produits de la table et les afficher dans le template de type liste ;

   - b. d’extraire un produit précis de la table et l’afficher dans le template de type fiche ;

   - c. de récupérer, valider les données de formulaire, créer un nouveau produit et l’insérer dans la base de données,

   - d. de récupérer, valider les données de formulaire, modifier un produit précis et le mettre à jour dans la base de données,

   - e. de supprimer un produit précis dans la base de données ;

4. Définir les routes permettant d’exécuter les opérations CRUD de base (index, show, save, delete, update).
## Références

Le tutoriel à suivre et adapter est le roadmap intitulé Starter Kit (chapitre 2), ainsi que le roadmap intitulé Backend Kit (chapitre 4).
### Routage des requêtes


### Dictionnaire de données

artists

types
## Planning

L’itération 3 doit faire l’objet d’une remise sur le dépôt de versioning en ligne. Elle peut entièrement être réalisée à domicile.
