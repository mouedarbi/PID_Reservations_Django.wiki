Implémenter les maquettes HTML au moyen de templates et d’un framework HTML/CSS (Bootstrap, Foundation…).
## Analyse

### Diagramme de navigation

Les diagrammes de navigation, issus des use cases, nous permettent d’identifier les écrans (interfaces graphiques, pages web) dont l’application a besoin.
#### Navigation S’inscrire + Se connecter
<img width="760" height="461" alt="image" src="https://github.com/user-attachments/assets/27cf70ff-1b59-4e1b-aa9e-e5fde843392c" />


Mais il faut également analyser les use cases en identifiant dans les scénarios les composants visuels (titres, texte et images dynamiques, formulaires) et interactifs (boutons, hyperliens) nécessaires.
### Diagrammes de cas d’utilisation

#### Use case S’inscrire

##### Scénario nominal
| **#** | **Action / Description** |
|--------|---------------------------|
| 1 | Un internaute clique sur le lien/bouton **S’inscrire** présent dans l’en-tête de toutes les pages. |
| 2 | Le système affiche le formulaire d’inscription. |
| 3 | L’internaute encode :<br> a. un login,<br> b. un mot de passe *(min. 6 caractères, au moins une majuscule et un caractère spécial)*,<br> c. la confirmation du mot de passe,<br> d. son prénom,<br> e. son nom,<br> f. son email,<br> g. sa langue *(choix dans une liste)*. |
| 4 | De façon asynchrone, le système vérifie :<br> a. La disponibilité du login,<br> b. La validité du mot de passe,<br> c. La correspondance des mots de passe,<br> d. La disponibilité de l’email.<br><br>Un message de notification s’affiche pour chaque cas d’erreur et le bouton **S’inscrire** reste désactivé.<br>Lorsque tous les champs sont validés, le bouton **S’inscrire** est activé. |
| 5 | L’internaute clique sur le bouton **S’inscrire** après avoir rempli tous les champs de façon adéquate. |
| 6 | Le système valide les données reçues côté serveur. |
| 7 | Le système enregistre les données dans la base de données *(table `users`)* :<br> a. Le mot de passe est hashé,<br> b. Le rôle **member** est assigné par défaut. |
| 8 | Le système envoie un email de confirmation à l’internaute. |
| 9 | Le système redirige l’internaute vers la page de connexion *(login/mot de passe)* avec un message de confirmation l’invitant à se connecter. |

##### Scénario alternatif
| **#** | **Action / Description** |
|--------|---------------------------|
| 5 | L’internaute clique sur le bouton **S’inscrire** après avoir rempli tous les champs, mais les données n’ont pas pu être validées côté client ou ont été altérées entretemps *(piratage)*. |
| 6 | Le système invalide les données reçues côté serveur. |
| 7 | Le système redirige l’internaute vers le formulaire d’inscription avec un message d’erreur reprenant les validations qui ont échoué. |

Il ressort du diagramme de navigation et de ce scénario le besoin de créer les deux templates et le fragment de page suivants : un formulaire d’inscription, un formulaire de connexion et un menu d’authentification.
Vous pouvez utiliser des outils de développement rapide d’application (RAD) tels que les nombreux framework HTML/CSS/JS (Bootstrap ou Foundation) disponibles sur le Web pour personnaliser des templates et y intégrer les composants graphiques nécessaires, ainsi que des librairies afin de faciliter la programmation front-end (jQuery).
* [https://jquery.com/download/ ](https://jquery.com/download/ )
* [https://getbootstrap.com/docs/4.1/examples/ ](https://getbootstrap.com/docs/4.1/examples/ )
* [[text](https://bootsnipp.com/)](https://bootsnipp.com/) (page snippets, forms ou builder)
#### Use case Consulter le catalogue paginé des spectacles

##### Scénario nominal
| **#** | **Action / Description** |
|--------|---------------------------|
| 1 | Un internaute ou un membre clique sur le lien **Catalogue** présent dans le menu, dans l’en-tête de toutes les pages. |
| 2 | Le système affiche le catalogue présentant la liste des spectacles triés par **titre** et paginés par **10**. |
| 3 | L’internaute clique sur un des liens du menu de **pagination** pour changer de page. |
| 4 | Le système affiche les spectacles suivants correspondant à la page demandée. |
| 5 | L’internaute clique sur un des liens de **tri** *(titre, lieu, réservable, prix)*. |
| 6 | Le système affiche la première page des spectacles triés selon le critère demandé. |
| 7 | L’internaute sélectionne un critère parmi les listes déroulantes des formulaires de **filtre** *(lieu, réservable)*. |
| 8 | Le système affiche la première page des spectacles filtrés selon le critère demandé. |
| 9 | L’internaute entre un **mot-clé** dans le formulaire de recherche. |
| 10 | Le système affiche les spectacles correspondants au critère entré. |
| 11 | L’internaute clique sur un des liens du menu de **pagination** pour changer de page. |
| 12 | Le système affiche les spectacles suivants ou précédents correspondant à la page demandée, en **conservant les critères de tri, de filtre ou de recherche**. |

Il ressort de ce scénario le besoin de créer un template avec un tableau présentant la liste des spectacles.
Nous pouvons chercher ce composant graphique parmi les ceux de Bootstrap ou utiliser la librairie Datatables qui offre des fonctionnalités supplémentaires (tri, filtre, recherche et pagination) :
* [https://getbootstrap.com/docs/4.1/content/tables/](https://getbootstrap.com/docs/4.1/content/tables/)
<img width="950" height="431" alt="image" src="https://github.com/user-attachments/assets/b5bc7765-0059-4c82-bfea-2d35b9ff544c" />

* [https://datatables.net/  ](https://datatables.net/  )
<img width="1003" height="560" alt="image" src="https://github.com/user-attachments/assets/c4970c9a-f402-45dc-a7c9-68f81b426ebb" />

## Écrans et navigation

### Mockups

#### Trame de page principale
<img width="945" height="737" alt="image" src="https://github.com/user-attachments/assets/9984026a-7ef4-475d-b6b3-1b4180c24e6f" />

#### Formulaire d’inscription

<img width="974" height="547" alt="image" src="https://github.com/user-attachments/assets/90b25e48-a405-404e-9317-428795a1470e" />

#### Formulaire de connexion
<img width="571" height="457" alt="image" src="https://github.com/user-attachments/assets/8bb8033d-3be7-4db1-a045-836909a5b294" />


#### Menu d’authentification

Ce menu sera intégré dans l’en-tête de la page d’accueil.
<img width="962" height="91" alt="image" src="https://github.com/user-attachments/assets/9dbbd154-12c1-4ad3-b791-0725bbe51060" />

#### Catalogue des spectacles

Ce catalogue sera intégré dans la page d’accueil.
<img width="880" height="393" alt="image" src="https://github.com/user-attachments/assets/2782761e-b436-41ca-9743-5fa39043ef2c" />

#### Menu de navigation

Ce menu sera intégré dans l’en-tête ou dans la sidebar de toutes les pages (sauf administration).
<img width="941" height="374" alt="image" src="https://github.com/user-attachments/assets/51044e53-c181-44e3-8e85-ff99562b6b44" />
