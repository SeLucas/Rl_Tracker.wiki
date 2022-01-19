# Les infos sur la ranked

```ruby
import from RlApi import*
```

### Les modes normaux

```ruby
#1v1
solo = rltracker.solo("pseudo")

#2v2
duo = rltracker.duo("pseudo")

#3v3
trio = rltracker.trio("pseudo")
```

### Les modes extras

```ruby
#panier
panier = rltracker.panier("pseudo")

#palet
palet = rltracker.palet("pseudo")

#rumble
rumble = rltracker.rumble("pseudo")

#dropshot
dropshot = rltracker.dropshot("pseudo")

#tournoi
tournoi = rltracker.tournoi("pseudo")
```

### Les infos supplémentaires


exemple = rltracker. "mode de jeu" _ "info" ("pseudo")

```ruby
#nombre de game
solo_nombre_de_game = rltracker.solo_nb("pseudo")

#winstreak
solo_winstreaks = rltracker.solo_ws("pseudo")

#pourcentage
solo_pourcentage = rltracker.solo_pourcent("pseudo")

#divisions
solo_division = rltracker.solo_div("pseudo")
```
