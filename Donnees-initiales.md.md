# Données initiales

Données initiales

Suite à une précédente tentative d’informatisation inaboutie, la société de production dispose déjà de l’export des données de l’ancienne application sous forme de fichier au format XML. Partant de ce fichier, elle souhaite que vous conceviez une base de données relationnelle.

Extrait du fichier XML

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

Étude comparative

Une analyse de la concurrence ou une étude comparative des applications qui existent déjà sur le marché permet de comprendre comment ce genre d’application fonctionne. La nouvelle application pourra bénéficier de l’analyse de leurs avantages et inconvénients, et se positionner par rapport au marché, quitte à proposer des améliorations ou des innovations originales. Les critères d’analyse peuvent porter sur le processus de la fonctionnalité elle-même, mais aussi la navigation, la gestion des erreurs, l’accessibilité, l’ergonomie, les technologies utilisées, etc.