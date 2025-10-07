## Introduction

### Présentation du projet

Le projet consiste à informatiser la gestion des réservations de spectacles d’une société de production. Celle-ci gère un catalogue reprenant des spectacles, leurs auteurs et leurs metteurs en scènes, les comédiens, ainsi que les lieux et les dates de représentations.

**L’internaute** pourra consulter librement le catalogue des spectacles affichant le lieu et les prochaines dates de représentation. Il pourra effectuer des recherches, des tris et des filtres à travers les pages du catalogue.

**Le membre** pourra réserver des places pour une représentation d’un spectacle, consulter la liste de ses réservations, modifier ses données de profil et commenter les spectacles auxquels il a assisté.

**L’administrateur** pourra gérer son catalogue à travers un back-office sécurisé. Par exemple, il pourra ajouter, modifier et supprimer un spectacle manuellement, importer/exporter des données au format CSV, mais aussi mettre à jour la liste des spectacles grâce aux nouveautés publiées par un **Web service tiers**.

À son tour, l’**application** devra produire d’une part son propre Web service (une API authentifiée avec système d’affiliation), d’autre part un flux RSS (par exemple, la liste des prochaines représentations).

L’**affilié** est un membre qui pourra se connecter à l’API et consommer les données du catalogue selon son niveau de privilège (Free, Starter et Premium).

Le **critique de presse** est un membre qui pourra soumettre à publication un article critique à propos d’un spectacle.

Le **producteur** est un membre qui pourra consulter des statistiques de vente des spectacles qu’il produit. Il pourra aussi modérer les commentaires et critiques de presse de ces spectacles.

### Cahier de charges techniques


- Développer une application Web en respectant les contraintes suivantes

- utiliser **la programmation orientée objet** (langages Java, PHP ou Python),

- exploiter un **framework** (Spring Boot, Symfony, Laravel, CakePHP, Django),

- gérer les erreurs de programmation au moyen d’outils ou de** techniques de débogage** et y apporter une solution pertinente,

- utiliser à bon escient la **documentation** disponible,

- **optimisation** du code, du cache et des échanges avec la base de données,

- gérer un **catalogue d’éléments** (produits, membres ou services) :

> - effectuer des recherches dans le catalogue,

> - paginer, trier et filtrer les résultats de la requête,

> - sélectionner des éléments du catalogue et effectuer des actions groupées,

> - sélectionner un élément du catalogue et en afficher le détail,

> - gérer la sécurisation et les droits d’accès aux contenus (droits d’accès par rôle administrateur, utilisateur public, utilisateur enregistré, gestionnaire, etc.),

> - afficher des contenus de manière différenciée (accessibilité, langue, sécurité, fonctionnalités, disponibilité de l’information, etc.), en fonction des profils utilisateurs,

> - optimisé par **programmation asynchrone** (AJAX, JSON, XML,…),

> - exploiter des fichiers de données structurées (XML, CSV, texte,..) en lecture/écriture (importer/exporter le catalogue),

> - intégrer des **services internes et tiers** (RESTful Web services),

- déployer un **back-office d’administration** (interface administrateur sécurisé) :

> - gérer les contenus dynamiques,

> - modifier ses données de profil,

> - configurer une interface utilisateur (couleur, affichage,…),

> - interagir avec un système de gestion de bases de données (récupérer, ajouter, modifier, supprimer des enregistrements, etc.) ;

- Veiller à la sécurité

- utiliser des outils spécifiques de protection et d’identification,

- protéger l’application contre les injections SQL, attaques XSS, vols de session,  détournement de cookies, etc.,

- définir la réécriture d’url,

- configurer des paramétrages et restrictions d’accès au serveur.

### Données initiales

Suite à une précédente tentative d’informatisation inaboutie, la société de production dispose déjà de l’export des données de l’ancienne application sous forme de fichier au format XML. Partant de ce fichier, elle souhaite que vous conceviez une base de données relationnelle.
#### Extrait du fichier XML


```xml
<?xml version="1.0" encoding="utf-8"?>
<reservations>
<lieu id="delvaux">
<designation>Espace Delvaux / La Vénerie</designation>
<adresse>
<rue>3 rue Gratès</rue>
<localite>1170 Watermael-Boitsfort</localite>
</adresse>
<website></website>
<tel></tel>
</lieu>
…
<spectacle id="ayiti" reservable="1">
<title>Ayiti</title>
<img src="/wrapped/imgs/ayiti.jpg" />
<auteur>Daniel Marcelin et Philippe Laurent</auteur>
<scenographie>Daniel Marcelin et Philippe Laurent</scenographie>
<distribution>Daniel Marcelin</distribution>
<lieu ref="delvaux" />
<representations>
<representation complet="1">
<date>12/10/2012</date>
<heure>13:30</heure>
<lieu ref="delvaux" />
</representation>
<representation>
<date>12/10/2012</date>
<heure>20:30</heure>
<lieu ref="dexia" />
</representation>
</representations>
</spectacle>
…
</reservations>
```

## Étude comparative

Une analyse de la concurrence ou une étude comparative des applications qui existent déjà sur le marché permet de comprendre comment ce genre d’application fonctionne. La nouvelle application pourra bénéficier de l’analyse de leurs avantages et inconvénients, et se positionner par rapport au marché, quitte à proposer des améliorations ou des innovations originales. Les critères d’analyse peuvent porter sur le processus de la fonctionnalité elle-même, mais aussi la navigation, la gestion des erreurs, l’accessibilité, l’ergonomie, les technologies utilisées, etc.
<img width="437" height="510" alt="image" src="https://github.com/user-attachments/assets/623c98b2-102d-4cae-a077-287d7e2addbe" />
<img width="461" height="509" alt="image" src="https://github.com/user-attachments/assets/ad61510b-ce38-40e4-a5ad-81c825f75a80" />
<img width="508" height="560" alt="image" src="https://github.com/user-attachments/assets/cfdfd6aa-f4c2-4941-b089-cad327454b56" />
<img width="532" height="444" alt="image" src="https://github.com/user-attachments/assets/de0de3d7-5255-44c4-aec9-3936051d064c" />



## Analyse

### Diagramme de contexte
<img width="949" height="510" alt="image" src="https://github.com/user-attachments/assets/51b5f468-61f8-4330-b208-6ab33f74bd31" />


### Cas d’utilisation
<img width="983" height="930" alt="image" src="https://github.com/user-attachments/assets/ff2e5c43-b9fa-468a-aa95-6f7b838f0c9f" />


### Schéma de base de données

Plusieurs talents, des artistes et des techniciens (tables artists, types et artist_type) sont engagés (artist_type_show) en vue de la création d’un spectacle (shows) dans un lieu ou une salle de spectacle (locations).
Les spectacles (shows) donnent lieu à des représentations (representations) dans le même lieu de création ou dans d’autres salles de spectacles (locations) que les membres (users) peuvent réserver (reservations) en indiquant le nombre de places souhaitées (representation_reservation) et en sélectionnant le tarif adéquat (prices).
Les membres (users, user_role, roles) peuvent commenter (reviews) le spectacle (shows) auquel ils ont assisté. Tandis que les critiques de presse peuvent envoyer leurs articles critiques sous forme de texte ou de lien. Enfin, les producteurs pourront modérer les commentaires et publier les critiques de presse de ces spectacles.
<img width="949" height="903" alt="image" src="https://github.com/user-attachments/assets/a74b3d67-52a1-4c4c-aa53-a6bef2118325" />

### Diagramme de classes participantes

TODO
### Règles métier


- Interopérabilité

- Risques

- Sécurité
## Contraintes et règle métier

L’étudiant devra justifier à travers la rédaction d’un rapport écrit qu’il a réalisé le présent projet en veillant à respecter les contraintes suivantes :

- utiliser la programmation orientée objet (langages Java, PHP ou Python),

- exploiter un framework backend (Spring Boot, Symfony, Laravel, CakePHP, Django),

- exploiter un framework ou une librairie frontend (React, Angular, VueJS ou jQuery),

- intégrer des services internes et tiers (RESTful Web services),

- gérer les erreurs de programmation au moyen d’outils ou de techniques de débogage et y apporter une solution pertinente,

- utiliser à bon escient la documentation disponible,

- optimiser le code, le cache et les échanges avec la base de données,

- Veiller à la sécurité des données et du système en général.
## Business model

TODO
Gains

- Vente de billets en ligne pour les membres

- Vente d’abonnements à notre API pour les affiliés

- Ventes de produits dérivés pour les membres (affiches, t-shirts, catalogue, livres, goodies…)
Coûts

- Souscription au service de paiement

- Abonnement au webservice Spectacles Provider

- Maintenance
## Modalités

L’objectif de cette itération doit permettre les éléments suivants :

- appréhender les étapes d’un projet informatique complexe,

- comprendre les enjeux de la phase d’analyse,

- donner lieu à la réflexion,

- assurer la compréhension du contexte et des objectifs poursuivis,

- offrir un espace de négociation du périmètre du projet,

- intégrer les enjeux du business model.
## Planning

L’itération 0 doit être effectuée en classe lors de la leçon 1. Elle ne fait pas l’objet d’une remise.
