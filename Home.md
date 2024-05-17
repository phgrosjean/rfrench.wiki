Welcome to the rfrench wiki!

# Mettre à jour les fichiers .po
Le travail se fait actuellement dans Git:
* ouvrir un compte
* demander à Philippe Grosjean de faire partie de ses collaborateurs

## Travailler sur la branche main
Bien si on est mono utilisateur (une personne/un fichier). Pas de garantie contre les écrasements en cas multi-utilisateur.
### Par téléchargement
* se positionner sur le fichier
* faire un download en local sur son Pc
* mettre à jour le fichier manuellement ou par Poedit
* sauvegarder
* réimporter dans le répertoire par un upload file
* mettre à jour le commentaire d'import
* le main contient vos modifications et a avancé d'un commit
### Sur l'interface web
* se positionner sur le fichier
* cliquer sur l'icone du crayon pour ouvrir l'éditeur online
* mettre à jour à main levée (pas de Poedit ici)
* il faut connaître la syntaxe des fichiers .po; les messages en fin de fichiers commençant par un hash # ne sont pas à traduire
* sauvegarder à l'aide du commit (bouton vert) + commentaire de mise à jour.
* le main contient vos modifications et a avancé d'un commit 

## Branche personnelle
Ce procédé est plus laborieux et plusieurs utilisateurs peuvent refaire les mêmes traductions (...)
* créer une branche dans git à partir du Main
* travailler sur cette branche personnelle comme décrit ci dessus (en local ou on website)
* sauvegarder
* resynchroniser avec le main pour être à niveau
* faire une demande de pull request à Philippe qui sommera la traduction dans la branche Main

# Poedit
## Téléchargement
Téléchargez à partir du site propriétaire -> [https://poedit.net/download](https://poedit.net/download)
## Utilisation
### Configurer
* traducteur + mail : mettez a jour votre nom et votre adresse mail. Il seront insérés dans les métadonnées du fichier lors de sa sauvegarde
* version du fichier .po : recuperez dans le fichier .pot  la version pour laquelle vous proposez la traduction
### Traduire
* afficher dans le menu la barre d'état; elle indique la progression du travail et combien il reste de messages à corriger.
   * à 100 % tout est traduit, le fichier est éventuellement en relecture
* utiliser les ordres de tri du menu pour identifier ce qu'il y a à faire:
   * les fuzzy sont ceux sur lesquels on attire l'attention: problème de compréhension, de forme....; vous générez un fuzzy en cliquant sur le switch de revision
   * les triangles signalent des erreurs
   * le reste est composé de messages déjà traduits (volet supérieur gauche et droit)
   * et de messages à traduire (volet supérieur gauche seul, le droit est vide); c'est ce qui nous intéresse
* n'hésitez pas à utiliser les suggestions de traduction (ouvrir le volet latéral du menu). Elles sont très fidèles. Choisir de préférence les messages longs du fichier .po qui offrent plus d'intétêt, et cliquer dessus pour faire apparaître la suggestion dans le volet.
* utiliser les tabs pour les formes plurielles; très pratique.
### Relire
* passez en revue chaque message et corrigez s'il y a lieu
* eenlever la bascule piur révision pour supprimer le fuzzy 


## Version gratuite / payante
* La version gratuite est suffisante pour le travail de traduction.
* La version payante (48 euros/an en 2024) débloque les limitations de la version gratuite et augmente les possibilités.

# Syntaxe Markdown
## Caractéristiques
 - Très proche de la prise de note, intuitif. 
 - Comporte les éléments les plus souvent utilisés: niveaux de paragraphes, listes, 
 - imbrications
 - liens
 - tableaux...

## Mémento
Vous pouvez utiliser ce lien -> [https://fcoulombeau.github.io/markdown/](https://fcoulombeau.github.io/markdown/)
# Deepl
Outil de traduction: en cours étude (Ph Grosjean)
# Weblate
Portage futur des fichiers Git: en cours étude (Ph Grosjean)