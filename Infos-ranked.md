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

### Le nombre de game

```ruby
nombre_de_game = rltracker."mode de jeu"_nb("pseudo")

solo_nb = rltracker.solo_nb("pseudo")
```
