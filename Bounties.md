# *gearNet: Bounty Ranking System*
The bounty ranking system in ***GearNet*** is loosely inspired by **Premier Boxing Organisation**'s [ranking rules](https://premierboxingorganisation.com/about-us). Instead of ranking fighters by wins exclusively, which incentivized fodder fights to pad win ratios, PBO's rules promote fighters to seek more meaningful fights by motivating them to challenge at or above their own skill level.

***GearNet*** works by scanning **Guilty Gear Xrd**'s player lobby data from local memory, and then aggregates that with data from other players in the same lobby. The cumulative data is then used to solve for certain events and states, determining any change to bounty scores, and any other variables not sourced directly from **Guilty Gear Xrd**'s memory state.

### ⛓️ Chains & Bounty
Every win will increase a player's Chains counter by `+1`, and reduce it by `-2` every loss. After a fight, both combatants get `(chains * chains) * n` in `W$` added to their bounties, where `n = 100` for the winner and `n = 10` for the loser. When one player defeats another of higher rank, the winning player takes `50%` of their opponent's bounty `W$`. If a high ranking player defeats a lower rank, the winning player takes only `25%`. If a fighter's bounty ever drops below `100 W$`, they lose the rest of it and ***GearNet*** labels them Free. 

### ⏳ Standby Counter
Refreshes after playing a match. Counter replenish amount is based in online player count. When it's 0, the player is either loses a point of Chains and refreshes, else they are set to idle. (Soon™)

### 🈴 Risk Rating
An arbitrary letter rating system used to gauge your short-term statistical strength. (Soon™)
- D
- C
- B
- A
- S