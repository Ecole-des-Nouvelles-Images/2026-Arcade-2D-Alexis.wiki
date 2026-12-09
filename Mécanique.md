# Mécanique 
## Déplacement 
Les joueurs peuvent se déplacer de façon orthogonal de case en case sur une grille, deux joueurs ne peuvent pas être sur la même case. 

## Vol de case 
Les joueurs peuvent se voler des cases entre eux, c'est a dire que si un joueur passe sur une case déjà colorés par l'un des joueurs la case aura un effet visuel qui montrera au joueur qu'il a bien volé la case en passant par dessus.

## Élément interactif
Dans Data Hack Battle il y'a plusieurs éléments interactifs comme les QTE, en effet pour par exemple valider ses cases nous allons avoir besoin  d'effectuer un combo de touche appelé QTE (Quick Time Event), se combo aura 4 touches pour valider les cases au niveau des antennes et 2 touches pour prendre un bonus. En cas de stun d'un adversaire le QTE s'interrompt.  

### Antenne

Les antennes vont permettre de pouvoir valider ses cases afin de pouvoir gagner du score elles sont disposés de manières aléatoires au bord de la map, le nombre d'antenne varie selon le nombre de joueurs, aucune antenne est attribué a un joueur c'est a dire que n'importe qui peut utilise n'importe quel antenne, une fois une antenne utilisé elle est repositionné de manière aléatoire. En cas d'échec du QTE le joueur est propulsé d'une case en arrière et stun pendant quelque seconde.        


### Bonus 

Différent bonus sont disponibles dans Data Hack Battle ce qui va permettre d'aider les joueurs en difficultés car les bonus auront un effet de rubber band ce qui veut dire que le plus en difficultés aura plus de chance d'avoir des bonus autour de lui pour lui permettre de rattraper son retard. En cas d'échec du QTE le joueur est propulsé une case en arrière.

Il existe 3 types de bonus : 

*   Les bonus stun cela affecte les adversaires qui applique un effet négatif pour ralentir l'avancer des joueurs
*   Les bonus d'obtention de case ce qui va aider le joueur a avoir plus de cases d'un coup 
*   Les bonus power-up cela donne une amélioration temporaire à celui qui l'obtient           


## Liste bonus

|Nom|Description|Type|
|---|---|---|
|Café|Il permet aux joueurs d'avoir un boost de vitesse durant quelques secondes afin de pouvoir se déplacer plus vite et colorés plus de cases que d'habitude|Power-up|
|AutoHack|Le autohack permet au joueur de ne pas perdre de temps durant la phase de QTE pendant un temps imparti car ce bonus permet d'appuyer sur n'importe quelle touche durant un QTE|Power-up|
|FireWall|Le firewall permet de protéger les cases du joueurs qui l'active car cela va permettre de bloquer le déplacement des adversaires sur ces cases afin que cela bloque le vole de cases pendant un certain temps|Power-up|
|Vague de Glitch|La vague de glitch va permettre au joueur de hacker toutes les cases sur l'axe vertical ou horizontal tout dépendra de la version ramassée|Obtention de case|
|Ondulation|Le bonus d'ondulation permet de créer une zone autour du joueur afin de hacker les cases autour de lui dans un rayon de 2 cases autour|Obtention de case|
|Backdoor|Le bonus backdoor va faire glitch certaines cases qui vont exploser et qui vont hacker les cases autour de celle-ci|Obtention de case|
|Inversé|Le bonus inversé va permettre d'inverser les touches de ces adversaires pendant un certain temps|Stun|
|Vague de Glitch|La vague de glitch va permettre au joueur de stun tout les joueurs sur l'axe vertical ou horizontal tout dépendras de la version ramassé|Stun|
|Ondulation|Le bonus d'ondulation permet de créer une zone autour du joueur afin de stun les joueurs autour de lui dans un rayon de 2 cases autour|Stun|
  

## Score
Dans Data Hack Battle le système de score est simple le score s'incrémente en fonction du nombre de case validé par le joueur ce qui signifie que si il valide 10 case son score s'incrémente de 10 pour la manche actuel, le score s'incrémente entre les manche c'est à dire que si le joueur a eu 10 de score à la manche 1 et 40 de score à la manche 2 il a au total 40 de score. 
