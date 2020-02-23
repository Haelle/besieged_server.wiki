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

# Réflexions
Interface des antagonists :

attributs de conf:
  max_health_points
  damages
  exposure_weight
  wall?
  
methode à passer outre:
  can_attack?
  current_damages
  exposure_weight

tentative de dev :
```ruby


def can_attack?
  !wall? && current_damages > 0
end

def current_damages(target)
  multiplier = case(health_points/base.max_health_points)
  when >= 0.9:
    1
  when >= 0.75:
    0.75
  when >= 0.5:
    0.5
  when >= 0.25:
    0.25
  else:
    0
  end
  
  base.damages * multiplier
end

def attack(target)
  target.injure(current_damages)
end

def injure(damages)
  health_points -= damages
end

def exposure_weight
  base.exposure_weight
end

def available_targets
  battle.available_targets # which is => targets.where(&:alive?)
end

def split_damages
  # créer un tableau {real_weight, target}
  # réparti les dégâts proportionnellement
end

def computed_weight(target)
  battle.exposure_weight(target) # which is => target.exposure_weight +/- if wall holding etc...
end

############
# Decorators tests

# LongRangeDecorator
def can_attack?
  battle.first_round? && super
end

# ArmoredDecorator
def injure(damages)
  super(damages/2)
end

# PiercingDecorator - rôle pas très clair encore...
def current_damages(target)
  multiplier = target.armored? ? 1 : 2
  super * mutiplier    
end

# AntiCavalryDecorator - prioritaire ou uniquement cavalry ?
def available_targets
  super.where(type: :cavalry)
end

# CavalyDecorator
def compute_weight(target)
  if battle.wall.holding
    super
  else
    case target.type
    when :building
      super + 10
    when :character
      super + 5
    else
      super
    end
  end
end

# AntiWallDecorator
def available_targets
  super.where(type: :wall)
end

# RangeDecorator
def computed_weight(target)
  case target.type
  when :building || :siege_machine
    min(super * 2, 10)
  else
    super
  end  
end

# ArrowDecorator
def computed_weight(target)
  if target.type == :character
    min(5, super*2)
  else
    super
  end
end
```