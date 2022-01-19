# Les stats du joueur

```ruby
import from RlApi import*
```

### Son nombre de wins

```ruby
wins = rltracker.wins("pseudo")
wins_pourcentage = rltracker.wins_pourcent("pseudo")
```

### Son nombre de buts

```ruby
buts = rltracker.goals("pseudo")
buts_pourcentage = rltracker.goals_pourcent("pseudo")
```

### Son nombre de fois MVP

```ruby
MVP = rltracker.MVPs("pseudo")
MVP_pourcentage = rltracker.MVPs_pourcent("pseudo")
```

### Son nombre de saves

```ruby
saves = rltracker.saves("pseudo")
saves_pourcentage = rltracker.saves_pourcent("pseudo")
```

### Son nombre d'assists

```ruby
assists = rltracker.assists("pseudo")
assists_pourcentage = rltracker.assists_pourcent("pseudo")
```

### Son nombre de tires

```ruby
tires = rltracker.shots("pseudo")
tires_pourcentage = rltracker.shots_pourcent("pseudo")
```

### Son ratio tirs/buts

```ruby
ratio = rltracker.goalShotRatio("pseudo")
ratio_pourcentage = rltracker.goalShotRatio_pourcent("pseudo")
```

