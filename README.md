# dadsappli

Page d'accueil des applications publiées sur [dads-outils.github.io](https://dads-outils.github.io/).

GitHub sert ce dépôt à la racine du domaine parce qu'il porte le nom `<compte>.github.io`. Chaque application reste dans son propre dépôt et s'ajoute au chemin correspondant.

## Applications

Le dossier `carnet/` contient le Carnet de santé menuiserie, outil professionnel en cours de déplacement vers un espace distinct. Il n'est plus listé dans le menu, mais reste servi à son adresse le temps de la migration.

| Application | Adresse |
|---|---|
| Le Bièromètre | [/bierometre/](https://dads-outils.github.io/bierometre/) |
| Le Verromètre | [/verrometre/](https://dads-outils.github.io/verrometre/) |
| Questionnaire 2027 | [/Questionnaire-2027/](https://dads-outils.github.io/Questionnaire-2027/) |

© 2026 dadsappli — tous droits réservés.

## Ajouter une application

Dupliquez un bloc `<article class="app">` dans `index.html`, puis changez l'émoji, le titre, la description et les deux liens. Le chemin d'ouverture est `./<nom-du-dépôt>/`, en respectant les majuscules du nom.

Le fichier vide `.nojekyll` désactive le traitement Jekyll : la page est servie telle quelle.
