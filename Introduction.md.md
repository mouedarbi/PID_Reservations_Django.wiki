# Introduction

Introduction

Présentation du projet

Le projet consiste à informatiser la gestion des réservations de spectacles d’une société de production. Celle-ci gère un catalogue reprenant des spectacles, leurs auteurs et leurs metteurs en scènes, les comédiens, ainsi que les lieux et les dates de représentations.

L’internaute pourra consulter librement le catalogue des spectacles affichant le lieu et les prochaines dates de représentation. Il pourra effectuer des recherches, des tris et des filtres à travers les pages du catalogue.

Le membre pourra réserver des places pour une représentation d’un spectacle, consulter la liste de ses réservations, modifier ses données de profil et commenter les spectacles auxquels il a assisté.

L’administrateur pourra gérer son catalogue à travers un back-office sécurisé. Par exemple, il pourra ajouter, modifier et supprimer un spectacle manuellement, importer/exporter des données au format CSV, mais aussi mettre à jour la liste des spectacles grâce aux nouveautés publiées par un Web service tiers.

À son tour, l’application devra produire d’une part son propre Web service (une API authentifiée avec système d’affiliation), d’autre part un flux RSS (par exemple, la liste des prochaines représentations).

L’affilié est un membre qui pourra se connecter à l’API et consommer les données du catalogue selon son niveau de privilège (Free, Starter et Premium).

Le critique de presse est un membre qui pourra soumettre à publication un article critique à propos d’un spectacle.

Le producteur est un membre qui pourra consulter des statistiques de vente des spectacles qu’il produit. Il pourra aussi modérer les commentaires et critiques de presse de ces spectacles.

Introduction

L’objectif de cette première itération consiste à effectuer les tâches suivantes :

Installer et configurer les frameworks ;

Utiliser des gestionnaires de dépendances pour organiser les librairies et composantes ;

Utiliser et configurer un environnement de développement intégré ;

Utiliser un logiciel de gestion des versions et configurer une solution d’hébergement ;

Utiliser un logiciel de gestion de projet et définir l’organigramme des tâches.

Modalités

Vous devez implémenter l’application en utilisant au choix un des frameworks côté serveur basé sur le langage PHP, Java ou Python : Symfony, Laravel, CakePHP, Spring Boot ou Django. Côté client, la partie statique HTML/CSS sera facilitée par le framework Twitter Bootstrap ou TailwindCSS. Vous pouvez vous limiter à JavaScript avec ou sans la librairie jQuery. Toutefois, l’utilisation d’une librairie frontend telle que React.js, Angular ou Vue.js sera privilégiée. Notez qu’il existe aussi des solutions fullstack telles que Laravel/Livewire (PHP) ou Next.js (JavaScript).

Planning

L’itération 1 doit être effectuée en classe au terme de la leçon 1. Elle doit faire l’objet d’une remise sur le dépôt de versioning en ligne. Au cas où l’étudiant serait absent, l’itération 1 devra être effectuée à domicile en suivant les indications du tutoriel mentionné à l’itération 2.

Mode d’évaluation

L’étudiant a publié sur une plateforme d’hébergement l’ensemble des fichiers de son projet. Il a remis l’adresse de ce dépôt dans le travail adhoc sur la plateforme pédagogique.

Critères évalués

L’enseignant inspecte les fichiers du dépôt et constate qu’au moins le framework backend a été installé et configuré. Il note également la présence des fichiers de configuration des gestionnaires de dépendances (composer.json, package.json, pom.xml, requirements.txt…).

Enfin, il inspecte le tableau de bord de la gestion de projet et constate la présence d’un début d’organisation des tâches futures.

L’enseignant ne pourra pas évaluer l’utilisation d’un environnement de développement intégré. Ce critère sera validé lors des séances de cours en classe.

Pénalités

En cas de retard

L’étudiant dispose d’un mois à compter du lancement du projet pour réaliser cette itération. Dans le cas contraire, l’étudiant sera considéré en abandon et ne pourra pas présenter la défense orale du projet.

En cas de mauvaise qualité

Si la qualité du travail est jugée insuffisante ou que le travail remis ne correspond pas aux consignes, l’étudiant dispose d’une semaine pour soumettre une version corrigée de son travail. Dans le cas contraire, cette étape du travail sera marquée comme « insuffisante » et ne sera plus réévaluée avant la défense orale.

Introduction

L’objectif de cette deuxième itération consiste à suivre un tutoriel simple qui permet de découvrir le workflow d’un développement avec framework. Il s’agit d’une mini-phase de formation : savoir suivre des instructions.

Les tutoriels de cette itération sont nommés Starter Kit et sont disponibles sur la plateforme pédagogique dans un dossier distinct pour chaque framework.

Modalités

Vous devez suivre un tutoriel mettant en œuvre les activités suivantes :

Installation et configuration du framework,

Mapping relationnel simple d’une entité,

Implémentation de deux templates simples de type liste des données et fiche d’une donnée,

Implémentation du contrôleur correspond et des actions CRUD de base (index, show).

Références

Le tutoriel à suivre est un roadmap intitulé Starter Kit (chapitres 1 à 2).

Si vous désirez suivre une autre approche, voici une liste non exhaustive de tutoriels classés par langage :

PHP

Symfony

(Demo Application)

Laravel

(Laracasts « Laravel from scratch »)

Spark

CakePhp

(CMS)

Java

SpringBoot

Python

Django

(prise en main)

(tutoriel complet)

Planning

L’itération 2 doit être effectuée de préférence en classe lors de la leçon 2, sinon à domicile. Elle doit faire l’objet d’une remise sur le dépôt de versioning en ligne.

Introduction

L’objectif de cette troisième itération consiste à vous inspirer du tutoriel précédent et suivre en parallèle un autre support tel que la documentation officielle du framework afin d’approfondir les notions. Il s’agit d’une mini-phase de travail sur l’autonomie : savoir transposer et adapter les instructions à un nouveau cas.

Les notions abordées seront :

Le mapping relationnel simple d’une entité sans faire de relation avec d’autres ;

L’implémentation des opérations CRUD de base ;

La gestion des formulaires et la validation des données ;

La sécurité des applications Web.

Dans une application Web les formulaires permettent d’ajouter et de modifier des données. Cependant, il faut veiller à la validité des nouvelles données fournies par l’utilisateur pour des raisons à la fois de sécurité mais aussi d’intégrité et de cohérence des données stockées.

Modalités

Veuillez mettre en œuvre les fonctionnalités suivantes :

Réaliser le mapping Objet-Relationnel d’une table sans clé étrangère de la base de données conformément au schéma de base de données et à la syntaxe de l’ORM proposé par le framework ;

Générer et personnaliser l’entité ou modèle ;

Générer et personnaliser les jeux de données (fixtures/seeder).

Implémenter, en utilisant la syntaxe du moteur de template, les templates de type

« liste de produits » (afficher tous les produits),

« fiche produit » (afficher un seul produit avec tous les détails),

« formulaire nouveau produit »,

« formulaire modifier un produit »,

« formulaire supprimer un produit » (fragment dans la page fiche produit) ;

Implémenter dans un contrôleur les méthodes chargées

d’extraire les produits de la table et les afficher dans le template de type liste ;

d’extraire un produit précis de la table et l’afficher dans le template de type fiche ;

de récupérer, valider les données de formulaire, créer un nouveau produit et l’insérer dans la base de données,

de récupérer, valider les données de formulaire, modifier un produit précis et le mettre à jour dans la base de données,

de supprimer un produit précis dans la base de données ;

Définir les routes permettant d’exécuter les opérations CRUD de base (index, show, save, delete, update).

Références

Le tutoriel à suivre et adapter est le roadmap intitulé Starter Kit (chapitre 2), ainsi que le roadmap intitulé Backend Kit (chapitre 4).

Routage des requêtes

Dictionnaire de données

artists

types

Planning

L’itération 3 doit faire l’objet d’une remise sur le dépôt de versioning en ligne. Elle peut entièrement être réalisée à domicile.

Introduction

L’objectif de cette quatrième itération consiste à ajouter les fonctionnalités suivantes :

Réaliser le mapping Objet-Relationnel d’une table avec clé étrangère en relation One-To-Many et Many-To-Many conformément au schéma de base de données et à la syntaxe de l’ORM proposé par le framework ;

Modifier une entité prédéfinie ;

Générer et personnaliser l’entité ;

Générer et personnaliser les jeux de données (fixtures/seeder).

Implémenter, en utilisant la syntaxe du moteur de template, un template de type

« fiche produit » (afficher en détail un produit avec tous les sous-éléments liés par la relation entre les entités),

« formulaire ajouter un sous-élément existant » (fragment de page),

« formulaire supprimer un sous-élément existant » (fragment de page),

« formulaire nouveau sous-élément »,

« formulaire supprimer un produit possédant des sous-éléments » (fragment de page) ;

Implémenter dans un contrôleur les méthodes chargées

d’extraire de la table un produit et ses sous-éléments liés et l’afficher dans le template de type fiche ;

de récupérer, valider les données de formulaire, ajouter un sous-élément existant et le mettre à jour dans la base de données,

de récupérer, valider les données de formulaire, créer un nouveau sous-élément lié et l’insérer dans la base de données,

de récupérer, valider les données de formulaire, ajouter un nouveau sous-élément et le mettre à jour dans la base de données,

de supprimer de la base de données un produit précis et gérer la suppression des données liées en cascade ;

Définir les routes permettant l’affichage de la page Web et la gestion des formulaires qui affiche la fiche ;

Terminer le mapping Objet-Relationnel de la base de données en terminant par les tables possédant des clés étrangères.

Références

Le tutoriel à suivre et adapter est le roadmap intitulé Backend Kit (chapitres 5 et 6).

Routage des requêtes

Dictionnaire de données

artists

types

artist_type

shows

localities

locations

collaborations (artist_type_show)

TODO : Ajouter les autres dictionnaires de données

Modalités

Planning

L’itération 5 doit faire l’objet d’une remise sur le dépôt de versioning en ligne.