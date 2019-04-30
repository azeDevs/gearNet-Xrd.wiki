# *GearNet: Bounty Ranking System*
The bounty ranking system in ***GearNet*** is loosely inspired by the fighter ranking from [Premier Boxing Organisation](https://premierboxingorganisation.com/about-us). Instead of ranking fighters by wins exclusively, which incentivized fodder fights to pad win ratios, PBO's rules promote fighters to seek more meaningful fights by motivating them to challenge at or above their own skill level.

***GearNet*** works by scanning **Guilty Gear Xrd**'s player lobby data from local memory, and then aggregates that with data from other players in the same lobby. The cumulative data is then used to solve for certain events and states, determining any change to bounty scores, and any other variables not sourced directly from **Guilty Gear Xrd**'s memory state.

### ⛓️ Chains & Bounty
Every win will increase a player's `Chains` counter by `+1`, and reduce it by `-2` every loss. After a fight, both combatants get `(chains * chains) * n` in `W$` added to their bounties, where `n = 100` for the winner and `n = 10` for the loser. When one player defeats another of higher rank, the winning player takes `50%` of their opponent's bounty `W$`. If a high ranking player defeats a lower rank, the winning player takes only `25%`. If a fighter's bounty ever drops below `100 W$`, they lose the rest of it and ***GearNet*** labels them Free. 

### ⏳ Standby Counter
Events in ***GearNet*** are almost entirely driven by matches being completed. All data is processed, refreshed in the UI, and everyone's `Standby` is reduced by `-1`. If `Standby == 0`, then that player's `Chains` are reduced by `-1` and that player's `Standby` is set equal to the current count of players with `Standby`. If a player's `Chains == 0` and their `Standby == 0`, then they are labeled as `Idle`. In order for a player to avoid losing their `Chains` bonus, they need to complete a match to reset their `Standby` back to the current active player count.

### 🈴 Risk Rating
A letter rating system used to roughly gauge any fighter's short-term strength. It fluctuates heavily with any changes to a fighter's `Chains`, but is partially based on a player's win/loss ratio for the past `100` fights. This prevents a devaluation of each match and creates a more immediate and relatively accurate representation of how well that fighter has been doing.  
  
**Risk Rating: D**  
[insert description]  
  
**Risk Rating: C**  
[insert description]  
  
**Risk Rating: B**  
[insert description]  
  
**Risk Rating: A**  
[insert description]  
  
**Risk Rating: S**  
[insert description]  