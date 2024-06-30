Welcome to the rfrench wiki!

# Mettre à jour les fichiers .po
Le travail se fait actuellement dans Github:
* ouvrir un compte
* demander à Philippe Grosjean de faire partie de ses collaborateurs

Les fichiers .po doivent tous être en UTF-8.

## Travailler sur la branche main
Bien si on est mono utilisateur (une personne/un fichier). Pas de garantie contre les écrasements en cas multi-utilisateur.
### Par téléchargement
* se positionner sur le fichier
* faire un download du fichier .po en local sur son ordinateur
* mettre à jour ce fichier manuellement ou par Poedit
* sauvegarder
* réimporter dans le répertoire par un upload file
* mettre à jour le commentaire d'import
* le main contient vos modifications et a avancé d'un commit
### Dans l'interface web
* se positionner sur le fichier
* cliquer sur l'icone du crayon pour ouvrir l'éditeur online
* mettre à jour à main levée (pas de Poedit ici)
* très rapide pour traduire les messages composés d'une seule ligne 
* il faut connaître la syntaxe des fichiers .po; les messages en fin de fichiers commençant par un hash # ne sont pas à traduire
* sauvegarder à l'aide du commit (bouton vert) + commentaire de mise à jour.
* la branche principale (main) contient vos modifications et a avancé d'un commit 

## Branche personnelle
Ce procédé est plus laborieux et plusieurs utilisateurs peuvent refaire les mêmes traductions (...)
* créer une branche dans git à partir du Main
* travailler sur cette branche personnelle comme décrit ci dessus (en local ou on website)
* sauvegarder
* resynchroniser avec le main pour être à niveau
* faire une demande de pull request à Philippe qui sommera la traduction dans la branche Main
## Utilisateurs avancés : client git
Il est possible de cloner le dépôt Git en local sur votre ordinateur. Le client Git donne la possibilité à l'utilisateur de contrôler manuellement et de manière plus affinée, les opérations sur le dépôt Git (création de branche, gestion du stash, commit, merge...). C'est aussi valable si vous travaillez sur la branche Main ou sur votre branche personnelle. A vous de gérer les conflits et la synchronisation des produits. Réservé à un public averti.

# Poedit
## Téléchargement
Téléchargez à partir du site propriétaire -> [https://poedit.net/download](https://poedit.net/download)
### Version gratuite / payante
* La version gratuite est suffisante pour le travail de traduction.
* La version payante (48 euros/an en 2024) débloque les limitations de la version gratuite en augmentant les possibilités.
## Utilisation
### Configurer
* traducteur + mail : mettez a jour votre nom et votre adresse mail. Il seront insérés dans les métadonnées du fichier lors de sa sauvegarde sous "Last-Translator"
* encodage des caractères : UTF-8 apparaîtra sous "Content-Type/charset"
* version du fichier .po : recuperez dans le fichier .pot  la version pour laquelle vous proposez la traduction. Apparaîtra dans les métadonnées sous "Project-Id-Version"
### Traduire
* afficher dans le menu la barre d'état; elle indique la progression du travail et combien il reste de messages à corriger.
   * à 100 % tout est traduit, le fichier est éventuellement en relecture
* utiliser les ordres de tri du menu pour identifier ce qu'il y a à faire:
   * les fuzzy sont ceux sur lesquels on attire l'attention: problème de compréhension, de forme....; vous générez un fuzzy en cliquant sur le switch de revision
   * les triangles signalent des erreurs
   * le reste est composé de messages déjà traduits (volet supérieur gauche et droit)
   * et de messages à traduire (volet supérieur gauche seul, le droit est vide); c'est ce qui nous intéresse
* n'hésitez pas à utiliser les suggestions de traduction (ouvrir le volet latéral du menu). Elles sont très fidèles. Choisir de préférence les messages longs du fichier .po qui offrent plus d'intétêt, et cliquer dessus pour faire apparaître la suggestion dans le volet.
* utiliser l'option du menu permettant de recopier les longs messages EN dans le volet FR; facilite le suivi des termes à traduire et évite les erreurs de format %
* utiliser les tabs pour les formes plurielles; très pratique.
### Relire
* ouvrir le fichier dans l'interface web et vérifier la cohérence des métadonnées en tête. Exemple: 
<pre><nowiki>
"Project-Id-Version: data.table 1.14.99\n"
"POT-Creation-Date: 2023-12-28 12:46+0000\n"
"PO-Revision-Date: 2024-05-13 12:47+0200\n"
"Last-Translator: Paul Dupont &lt;mymail@mysite.com&gt;\n"
"Language-Team: \n"
"Language: fr\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
"Plural-Forms: nplurals=2; plural=(n > 1);\n"
"X-Generator: Poedit 2.4.2\n"
</nowiki></pre> 
* passez en revue chaque message et corrigez s'il y a lieu
* enlever la bascule pour révision et supprimer le fuzzy 
* les messages en fin de fichier précédés de # (commentaire) ne sont pas à traduire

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