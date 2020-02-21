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

#### Onglet d'accès à l'article
Cet onglet permet d'accéder l'article à revoir. En cliquant dessus on arrive sur une page semblable à celle ci-dessous.

![vue article](https://cloud.benett.io/s/L7Xao2XDasoHJxZ/preview)

### Demander une correction locale à l'auteur

### Demander une correction globable à l'auteur
### Corriger en tant que relecteur
#### Voir l'article en preview
### Voir le rendu de l'article sur un site de test 
