# Analyse

Analyse

Diagramme de contexte

Cas d’utilisation

Schéma de base de données

Plusieurs talents, des artistes et des techniciens (tables artists, types et artist_type) sont engagés (artist_type_show) en vue de la création d’un spectacle (shows) dans un lieu ou une salle de spectacle (locations).

Les spectacles (shows) donnent lieu à des représentations (representations) dans le même lieu de création ou dans d’autres salles de spectacles (locations) que les membres (users) peuvent réserver (reservations) en indiquant le nombre de places souhaitées (representation_reservation) et en sélectionnant le tarif adéquat (prices).

Les membres (users, user_role, roles) peuvent commenter (reviews) le spectacle (shows) auquel ils ont assisté. Tandis que les critiques de presse peuvent envoyer leurs articles critiques sous forme de texte ou de lien. Enfin, les producteurs pourront modérer les commentaires et publier les critiques de presse de ces spectacles.

Diagramme de classes participantes

TODO

Règles métier

Interopérabilité

Risques

Sécurité

Contraintes et règle métier

L’étudiant devra justifier à travers la rédaction d’un rapport écrit qu’il a réalisé le présent projet en veillant à respecter les contraintes suivantes :

utiliser la programmation orientée objet (langages Java, PHP ou Python),

exploiter un framework backend (Spring Boot, Symfony, Laravel, CakePHP, Django),

exploiter un framework ou une librairie frontend (React, Angular, VueJS ou jQuery),

intégrer des services internes et tiers (RESTful Web services),

gérer les erreurs de programmation au moyen d’outils ou de techniques de débogage et y apporter une solution pertinente,

utiliser à bon escient la documentation disponible,

optimiser le code, le cache et les échanges avec la base de données,

Veiller à la sécurité des données et du système en général.

Analyse

Diagramme de navigation

Les diagrammes de navigation, issus des use cases, nous permettent d’identifier les écrans (interfaces graphiques, pages web) dont l’application a besoin.

Navigation S’inscrire + Se connecter

Mais il faut également analyser les use cases en identifiant dans les scénarios les composants visuels (titres, texte et images dynamiques, formulaires) et interactifs (boutons, hyperliens) nécessaires.

Diagrammes de cas d’utilisation

Use case S’inscrire

Scénario nominal

Scénario alternatif

Il ressort du diagramme de navigation et de ce scénario le besoin de créer les deux templates et le fragment de page suivants : un formulaire d’inscription, un formulaire de connexion et un menu d’authentification.

Vous pouvez utiliser des outils de développement rapide d’application (RAD) tels que les nombreux framework HTML/CSS/JS (Bootstrap ou Foundation) disponibles sur le Web pour personnaliser des templates et y intégrer les composants graphiques nécessaires, ainsi que des librairies afin de faciliter la programmation front-end (jQuery).

(page snippets, forms ou builder)

Use case Consulter le catalogue paginé des spectacles

Scénario nominal

Il ressort de ce scénario le besoin de créer un template avec un tableau présentant la liste des spectacles.

Nous pouvons chercher ce composant graphique parmi les ceux de Bootstrap ou utiliser la librairie Datatables qui offre des fonctionnalités supplémentaires (tri, filtre, recherche et pagination) :

Écrans et navigation

Mockups

Trame de page principale

Formulaire d’inscription

Formulaire de connexion

Menu d’authentification

Ce menu sera intégré dans l’en-tête de la page d’accueil.

Catalogue des spectacles

Ce catalogue sera intégré dans la page d’accueil.

Menu de navigation

Ce menu sera intégré dans l’en-tête ou dans la sidebar de toutes les pages (sauf administration).

Itération 9 – Consommer une API RESTful

Un exemple d’application double (client + serveur) implémentant les principes d’une API Restful est disponible sur GitHub :

Veuillez utiliser une API publique du type OpenData. Généralement, il suffit de créer un compte pour avoir accès à l’API.

Exemples d’API :

London Theater :

Théâtre de la ville de Paris:

Théâtre contemporain :

Agenda.Brussels :