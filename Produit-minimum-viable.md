# MVP
Se concentrer uniquement sur la fin du jeu. Construction collaborative d'un siège face au château ennemi.

Sans tout le passif de la partie ça semble moins intéressant tout d'un coup. Ça ne doit pas être un jeu en soit, sinon ça sera trop compliqué

## Mode normal voulu
La partie est gagnée quand : Le château de la bête est détruit

La partie est perdue quand : tous les joueurs sont morts, incapacités ou ont abandonné.

- avoir une réserve de matériaux initiale (car on ne peut plus rien récolter dans le monde)
- pouvoir attaquer seul ou à plusieurs le château de la bête pour ralentir les assauts ennemis
- pouvoir construire, réparer et actionner des armes de sièges pour détruire le château

### Mort, incapacité et abandon
#### Mort
La mort doit arriver quelques fois et a un coût énorme. Mais il ne faut pas que le joueur ne puissent plus rien faire pendant ce temps là ; genre 5-10min ?

#### Incapacité
Par contre on peut dire qu'un joueur est incapacité quand il a par exemple moins de 20-25% de ses points de vie, dans ce cas là il ne peut participer aux donjons et ne peut actionner d'armes de sièges. Les autres actions restent cependant possible avec un malus ?

#### Abandon
Comme l'échec de la partie peut être difficile à atteindre ; le joueurs peuvent décider d'abandonner quand ils pensent ne plus avoir aucune chance de gagner.

On peut aussi mettre d'autres déclencheur d'échec de la partie pour palier aux joueurs déconnectés et aux morts lentes. Idées ?

# Versions suivantes
## Ajout de classes/spécialités
Cela peut donner divers avantages : 
- un éclaireur a un coût de déplacement plus faible
- un chasseur a un taux de récolte plus élevé
- un artisan a une efficacité pour construire plus élevée

Il ne faut cependant pas que ça spécialise trop les joueurs ils doivent toujours pouvoir tout faire.
Par exemple un artisan est tout de même utile en donjon car il augmente de 10% la chance de trouver du matériel de construction même s'il est moins fort au combat.

## Donjons
Deux types de donjons : solo ou à 3.
L'objectif est de récupérer du matériel pour la construction de la ville, bien sûr les donjons à 3 rapportent beaucoup plus.
- celui qui initie le donjon de groupe est le seul à pouvoir mourir, les autres n'auront qu'une faible pénalité en cas d'échec
- seul le chef du groupe va pouvoir jouer le donjon les autres ont des actions de jeu réduites pendant ce temps (max 5-10 min)
- le mécanisme de jeu doit être simple, un système basé sur un chi-fu-mi semble bien, chaque classe/métier représentant une variable du chi-fu-mi
- les donjons ont une fin il est possible d'arrêter avant et même recommandé, c'est sensé être difficile
- les donjons de fin n'ont pas de fin, ils ont uniquement pour but de récupérer un peut de matériel, mais surtout de retarder la l'échec de la partie.