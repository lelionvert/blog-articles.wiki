Avant la publication d'un article, une phase de relecture a lieu. Celle-ci a pour but de s'assurer de l'intégrité des informations et de la qualité de la rédaction. Lors de cette phase, un correcteur peut, à la fois, effectuer des corrections mineures (orthographiques, de style, de ponctuation, etc) qui ne nécessitent pas forcément un échange avec l'auteur mais aussi avoir besoin d'engager un vrai dialogue avec lui lorsque des changements plus importants sont perçus comme nécessaires. Peu importe le cas de figure, Github offre tous les outils nécessaires à la bonne réalisation de cette opération. 

## La procédure en bref
Lorsqu'un alchimiste souhaite publier son article, il commence par le soumettre à la relecture en effectuant une **pull request**. Commence alors un échange entre l'auteur et le relecteur qui conduit soit à l'acceptation de l'article, soit à son refus. 

Dans le cas de l'acceptation de l'article, la phase de relecture est alors suivi d'une publication nommé **merge**. 

## Accéder aux demandes de relectures
Les demandes, aussi appelées **pull request**, sont accessibles <a href="https://github.com/lelionvert/blog/pulls" target="_blank" rel="noopener noreferrer">ici</a> ou depuis la **page d'accueil du projet**, par l'onglet suivant :

![vue projet onglet pull request](https://cloud.benett.io/s/EGdTbEjxQnKTdsN/preview)

## Voir les relectures en cours 
Cette page sert de répertoire pour toutes les modifications qui font ou ont fait l'objet de relecture. Parmi celles-ci peuvent se trouver à la fois des **soumissions de nouveaux articles** et des **améliorations ou des corrections apportées du moteur du blog** (changement de police, de la charte graphique, ajout de l'élément de SEO, ...).

![vue pull request](https://cloud.benett.io/s/LWMbA8So3HmAnDD/preview)

### Filtrer les pull requests concernant les articles
Afin de distinguer les demandes de relectures d'articles et celles concernant les modifications internes du blog, il est possible d'utiliser les **labels**. Le **label** ![article](https://cloud.benett.io/s/jibW7pQGbHAbPys/preview) est tout spécialement prévu à cet effet.

Afin d'appliquer le filtre sur sa recherche, deux méthodes sont possibles :
 1. cliquer sur le **label** correspondant
 2. utiliser la barre de recherche avec la requête suivante : `is:pr is:open label:article`.

L'utilisation de l'une des deux méthodes restreint alors la visibilité des demandes (`is:pr`), à celles qui ne sont en traitement (`is:open`) et qui concernent exclusivement des relectures d'articles (`label:article`).

![vue pull request filtre label article](https://cloud.benett.io/s/pmArHftqc49fSge/preview)

### Suivre l'évolution de la relecture
Ci-dessous une description des différentes zones avec lesquelles un relecteur est amené à intéragir.

S'y trouve :

* la zone de suivi des modifications (en rouge)
* la zone de commentaires globaux (en orange)
* l'onglet d'accès à l'article (en vert)
* la zone de review (en bleu)

![pull request vue globale](https://cloud.benett.io/s/cyJ4QmGSW4AnKMY/preview)


#### Suivi des modifications
La zone en rouge permet de voir toutes les interactions qu'il y a eu avec la **pull request**. C'est comme un journal des évenements. S'y trouve par exemple l'ajout de libellés, les informations de déploiements, les commentaires, les nouvelles modifications, etc. 

#### Commentaires globaux
Cette zone est moins intéressante pour un relecteur mais connaître son existence peut s'avérer utile. Elle permet de rajouter manuellement des informations dans la zone de de suivi des modifications de la **pull request**. 

#### L'article
L'onglet `Files changed` (en vert sur l'image précédente), lorsqu'il est cliqué, permet de visualiser l'article soumis par l'auteur. 

![vue article brut](https://cloud.benett.io/s/8rHMRb2iZqNwSZf/preview)

Cette page présente l'article dans un **format brut** (aussi appelé **plain-text**, ou **vue source**) et plus particulièrment en [markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet)

Pour avoir une **vue enrichie**, il suffit de cliquer sur le bouton situé en en-tête du document. 

![passage vue article brut vue enrichie](https://cloud.benett.io/s/jz9e7xHHgrk65tZ/preview)

Cette **vue enrichie** permet un rendu de l'article proche de celui qu'il aura sur le blog. 

![vue article enrichie](https://cloud.benett.io/s/YiW8RNT38RFmteR/preview)

En effets, les divers éléments du langage markdowm sont **interprétés**, c'est-à-dire que les liens, les images, les effets de style sur le texte (italque, gras, ...) et autres sont maintenant visibles à l'écran. 


### Demander une correction locale à l'auteur

En revenant sur la vue **format brut**, le correcteur peut faire des demandes de **corrections locales**.

La première étape consiste à faire passer son curseur dans la gouttière du document sur la ligne où une erreur a été repérée. En faisant cela, un bouton `+` sur fond bleu apparaît (voir ci-dessous) : 

![correction locale ligne à commenter](https://cloud.benett.io/s/dMxzEiJscgGZQAM/preview)

En cliquant dessus, une zone de texte apparaît permettant de faire un commentaire.

![correction locale debut commentaire](https://cloud.benett.io/s/dCmsof4jD9f3Ley/preview)

Une fois le commentaire rédigé, cliquer sur `Add review comment` pour que l'auteur puisse le consulter. La page se met alors à jour avec le commentaire présent et la mention **pending** (en attente) qui signifie que l'auteur a une action a effectuer.

![correction locale commentaire validé](https://cloud.benett.io/s/mtyWRKsWYaZ2zmw/preview)


### Corriger en tant que relecteur

**IMPOSSIBLE DEPUIS UN FORK DU REPOS**

En tant que relecteur, il est aussi possible de corriger directement, par exemple pour supprimer une typo. Pour ce faire, **la première opération consiste à passer en mode édition**.

En en-tête du document se trouve un menu à dérouler avec une entrée **Edit file**. 

![ve article brut menu edition](https://cloud.benett.io/s/RnSq8DGewTxAyoR/preview)

...

### Demander une correction globable à l'auteur

## Voir le rendu de l'article sur un site de test

Dans la vue 

## Valider et publier un article

Que ce soit dans la vue **suivi des modifications** ou dans la vue **article**, un article peut-être validé depuis le menu **add your review** en haut de page à droite. 

Depuis la page **suivi des modifications** : 

![pull request vue globale add review](https://cloud.benett.io/s/cMNfA6oTN36emws/preview)

Ou depuis la page de consultation de l'**article** :

![vue article add review](https://cloud.benett.io/s/jANbJb525qcwKT2/preview)

Dans les deux cas, la même fenêtre s'ouvre

![final review](https://cloud.benett.io/s/NDDngmXHtyf8FTx/preview)


Dans cette fenêtre les deux options intéressantes sont : 

- la soumission d'un commentaire SANS approbation (en rouge)
- l'approbation des correction -avec ou sans commentaire- (en vert)

La validation se fait à l'aide de bouton vert en bas à gauche.
