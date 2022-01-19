# Les infos sur le joueur

```ruby
import from RlApi import*
```

### id de l'utilisateur

```ruby
user_id = rltracker.user_id("pseudo")
```

### id du joueur

```ruby
player_id = rltracker.player_id("pseudo")
```

### Pays du joueur

```ruby
pays = rltracker.pays("pseudo")
```

### Compte liés a epic

```ruby
compte = rltracker.compte("pseudo")
```

### Nombre de fois que son tracker a été vu

```ruby
profil = rltracker.profil("pseudo")
```

### Le joueur est-il louche ?

```ruby
louche = rltracker.louche("pseudo")
```