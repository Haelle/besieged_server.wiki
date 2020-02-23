# Le Camp
Tout fait de base parti du "Defense System". Pour que quelque chose puisse attaquer il doit ??

### Pour tout ce qui attaque (?)
- il faut mettre des munitions (gratuit, à part le coût de construction des munitions)
- ils faut x points pour armer la catapulte
- les dégâts sont proportionnels (linéaire ?) aux points de vie 
  - pv >= 90% : 100% 
  - 90% > pv >= 50% : 75%
  - 50% > pv >= 25% : 50%
  - 25% > pv : 0%

### Pour tout ce qui défend
- les dégâts sont répartis (sauf mention contraire ?)

## 1. Catapulte
### En attaque
- dégâts raisonnables sur la château

### En défense
- dégâts raisonnables sur tout

## 2. Trébuchet
### En attaque
- dégâts monstrueux sur le château

### En défense
- `long_range` : ne tire *qu'une seule fois* avant tout le monde

## 3. Baliste
### En attaque
- `defense_only`: c'est une arme de siège qui fait parti des "Defense System" et donc n'attaque pas

### En défense
- `piercing` : dégâts multipliés contre les unités sans armure

## 4. Pique
### En attaque
- `defense_only`

### En défense
- `piercing`
- `anti-cavalry` : cible prioritairement la cavalerie

## 5. Palissade

# Le Château
## 1. Soldat
## 2. Soldat en armure lourde
## 3. Catapulte
## 4. Cavalier
## 5. Bélier

# Attributs
- `long_range` : ne tire *qu'une seule fois* avant tout le monde
- `defense_only`: c'est une arme de siège qui fait parti des "Defense System" et donc n'attaque pas
- `piercing` : dégâts multipliés contre les unités sans armure
- `anti-cavalry` : cible prioritairement la cavalerie