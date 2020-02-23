# Le Camp
Tout fait de base parti du "Defense System". Pour que quelque chose puisse attaquer il doit faire parti des "Siege Machines".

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

## 1. Catapulte (`inside`)
### En attaque
- dégâts raisonnables sur la château

### En défense
- dégâts raisonnables sur tout

## 2. Trébuchet (`inside`)
### En attaque
- dégâts monstrueux sur le château

### En défense
- `long_range` : ne tire *qu'une seule fois* avant tout le monde

## 3. Baliste (`inside`)
### En attaque
- `defense_only`: c'est une arme de siège qui fait parti des "Defense System" et donc n'attaque pas

### En défense
- `piercing` : dégâts multipliés contre les unités sans armure

## 4. Pique (`outside`)
### En attaque
- `defense_only`

### En défense
- `piercing`
- `anti-cavalry` : cible prioritairement la cavalerie

## 5. Palissade (`wall`)
### En attaque
- `defense_only`

### En défense
- Position : `wall` - empêche l'ennemi de faire des dégâts à tout ce qui se trouve à l'intérieur des murs

# Le Château
## 1. Soldat
- `contact` : ne font de dégâts que `outside` tant que le mur est debout

## 2. Soldat en armure
- `contact`
- `armored` : résiste au piercing

## 3. Archer
- `range` : font des dégâts légers aux `inside` (bâtiments, armes de siège)
- `arrow` : peuvent toucher les joueurs, et sans armures ils peuvent mourir de ~3 flèches

## 4. Catapulte
- `range`

## 5. Cavalier / Cavalier en armure
- `contact`
- `cavalry` : peuvent faire des dégâts `inside` dès que le mur est à 50%

## 6. Bélier
- `anti-wall` : cible uniquement le mur

# Attributs
## Camp
- `long_range` : ne tire *qu'une seule fois* avant tout le monde
- `defense_only`: c'est une arme de siège qui fait parti des "Defense System" et donc n'attaque pas
- `piercing` : dégâts multipliés contre les unités sans armure
- `anti-cavalry` : cible prioritairement la cavalerie

## Château
- `contact` : ne font de dégâts que `outside` tant que le mur est debout
- `range` : font des dégâts légers aux `inside` (bâtiments, armes de siège)
- `arrow` : peuvent toucher les joueurs, et sans armures ils peuvent mourir de ~3 flèches
- `armored` : résiste au piercing
- `anti-wall` : cible prioritairement le mur

Stratégies (au sens du design pattern aussi):
- `inside structures` : n'attaque que les `building` et `siege_machine` en position `inside`
- `rampage` : 
  - attaque sans distinction dehors tant qu'ils ne peuvent attaquer à l'intérieur
  - attaque à hauteur de 60% les `building`, puis à hauteur de 50% de ce qu'il reste les `siege_machine`, puis le reste sur les joueurs (minimum de 20% des dégâts initiaux donc)

# Positions
`is_wall` : empêche l'ennemi de faire des dégâts à tout ce qui se trouve à l'intérieur des murs

- `inside` : ne peut prendre des dégâts que à distance
- `outside` : prend tous les dégâts tant que le mur est à plus de 25% de pv