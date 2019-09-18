# Unity : v0.4, Server : v0.4
À venir

# Server
- Refactor des routes : 
  - utilisation de l'option _shallow_ pour réduire le _nesting_ des routes à venir
  - mettre plus de 'REST' virer l'action _build_ pour utiliser _create_ de base
- renommage de `siege weapon` en `catapult` pour le moment, ça sera ensuite hérité / imbriqué dans un _siege machines_
- utilisation de [paper-trail](https://github.com/paper-trail-gem/paper_trail) pour garder en mémoire les actions des joueurs
  - garder en mémoire les actions qui ont provoqués ce changement !!!
- utilisation des _Validate_, _Build_, _Persist_ de Trailblazer

# Unity
Prendre en compte les changements de routes du serveur.

# Unity : v0.3, Server : v0.3
En cours

## Unity
Ajout de la 3D dans la vue du camp : 
[X] modèles 3D gratuits
- UI fonctionnelles
  - construire une arme
  - tirer
- lightweight render pipeline

## Server
Aucuns changements notables

# v0.1, v0.2
Déjà livrée et vraiment basique