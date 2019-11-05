Si vous souhaiter contribuer au site en rédigeant un article voici les différentes étapes à suivre :

### 1. Cloner le dépot sur votre ordinateur
Clonez le dépot : **git clone https://github.com/lord-re/GoogHell.fr.git**

### 2. Installer *Hugo*
Cela dépend de votre Système d'exploitation.

###3. Créer un nouvel article
Chaque article est numéroté dans sa catégorie, regardez quel est le dernier article dans la catégorie que vous souhaitez compléter.
Maintenant créez un nouvel article avec **hugo new bourdes/XXX-titre-de-votre-article/index.md**

### 4. Trouver l'article :
Un nouveau fichier a été créé dans *content/bourdes/XXX-titre-de-votre-article/index.md*

### 5. Éditer le frontmatter :
Le fichier sera créé avec des métadonnées qu'il faut compléter:
  - Pensez à éditer le titre pour le rendre plus … français.
  - Si besoin, changez la date pour reflêter la date de publication.
  - Ajoutez des sources (plus il y en a mieux c'est)
  - Supprimmé les impact ne correspondant pas à votre article (pour l'instant ça n'apparait pas sur le site mais à terme ça sera le cas ou au moins utilisé pour les articles similaires).
  - Définissez le niveau technique requis pour comprendre l'article (à la louche).

### 6. Écrivez votre article :
Il ne vous reste plus qu'à rédiger votre article en suivant la [syntaxe MarkDown](https://www.markdownguide.org/basic-syntax).

Par habitude, je n'écrit qu'une phrase par ligne.
Pour faire un retour à la ligne il faut en fait en écrire deux.

Un article plus complet concernant le style sera rédigé sur le wiki

### 7. Prévisualiser votre article :
Placez vous à la racine du dépot et lancez la commande **hugo server --navigateToChanged --DisableFastRender -D -F**

Ouvrez la page *http://localhost:1313* dans votre navigateur. 

### X. Envoyez votre article :
À compléter.
Désolé.