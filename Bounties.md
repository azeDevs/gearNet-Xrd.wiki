# *gearNet: Bounties*
The bounty scoring systems in **gearNet** are loosely inspired by **Premier Boxing Organisation**'s [ranking rules](https://premierboxingorganisation.com/about-us).

Player lobby data is scanned from local memory and aggregated with data from other players in the same lobby. This data is then used to solve for certain events and states to determine the resulting changes to Bounty scores and any other values not sourced directly from **Guilty Gear Xrd**'s local memory state.

### ⛓️ Bounty Chains
When one player defeats another, the winning player takes up to half of their opponent's Bounty. If a fighter's bounty ever drops below 100 W$, they lose the rest and *gearNet* says they're Free.

### ⏳ Standby Counter
Refreshes after playing a match. Counter replenish amount is based in online player count. When it's 0, the player is either loses a point of Chains and refreshes, else they are set to idle. (Soon™)

### 🈴 Risk Rating
An arbitrary letter rating system used to gauge your short-term statistical strength. (Soon™)
- D
- C
- B
- A
- S