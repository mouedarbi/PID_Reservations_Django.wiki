# Itération 8 – Prototypage

Implémenter les maquettes HTML au moyen de templates et d’un framework HTML/CSS (Bootstrap, Foundation…).
## Analyse

### Diagramme de navigation

Les diagrammes de navigation, issus des use cases, nous permettent d’identifier les écrans (interfaces graphiques, pages web) dont l’application a besoin.
#### Navigation S’inscrire + Se connecter


Mais il faut également analyser les use cases en identifiant dans les scénarios les composants visuels (titres, texte et images dynamiques, formulaires) et interactifs (boutons, hyperliens) nécessaires.
### Diagrammes de cas d’utilisation

#### Use case S’inscrire

##### Scénario nominal

##### Scénario alternatif


Il ressort du diagramme de navigation et de ce scénario le besoin de créer les deux templates et le fragment de page suivants : un formulaire d’inscription, un formulaire de connexion et un menu d’authentification.
Vous pouvez utiliser des outils de développement rapide d’application (RAD) tels que les nombreux framework HTML/CSS/JS (Bootstrap ou Foundation) disponibles sur le Web pour personnaliser des templates et y intégrer les composants graphiques nécessaires, ainsi que des librairies afin de faciliter la programmation front-end (jQuery).

- (page snippets, forms ou builder)
#### Use case Consulter le catalogue paginé des spectacles

##### Scénario nominal


Il ressort de ce scénario le besoin de créer un template avec un tableau présentant la liste des spectacles.
Nous pouvons chercher ce composant graphique parmi les ceux de Bootstrap ou utiliser la librairie Datatables qui offre des fonctionnalités supplémentaires (tri, filtre, recherche et pagination) :

## Écrans et navigation

### Mockups

#### Trame de page principale


#### Formulaire d’inscription


#### Formulaire de connexion


#### Menu d’authentification

Ce menu sera intégré dans l’en-tête de la page d’accueil.

#### Catalogue des spectacles

Ce catalogue sera intégré dans la page d’accueil.

#### Menu de navigation

Ce menu sera intégré dans l’en-tête ou dans la sidebar de toutes les pages (sauf administration).
