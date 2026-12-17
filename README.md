# Heano (Hex-Fano)

An abstract strategy board game for 2 players.

Prototype. Rules are WIP.

[Play](https://casimirkapazi.github.io/heano-game/)

Rock-Paper-Scissors is the smallest 1-paradoxical tournament. The smallest 2-paradoxical tournament has 7 types and comes from the Fano-plane.

This game is using this 7 type RPS idea with hexagonal tiles placed beside each other (similar to HIVE). Player each get a full set. They place simultaneously with the type hidden and then reveal. Placed tiles belong to no player. It is possible to capture tiles when dominated by three neighbors. However runs out of tiles first looses. When player actions conflict they can enter a RPS style duel to decide.

This game has no turns and tries to minimize the use of randomness, such that there is no first player advantage for any player and no randomness to skew the result. It therefore depends on skill only. However this strategy requires recursive modeling between the players, so it is undecidable in some cases.

A physical game will differ from this prototype once it's build in important ways. Simultaneous play and conflict allows to bargain over moves. It also comes with the social subtleties of RPS and trying to predict your opponent. The game can potentially also be extended to include more players.

# License and notes on copying

Code under AGPL v3 or later.

Game idea and rules without license (CC-BY if you need one for legal reasons). HTML has been written by AI (Claude) for the most part. The game itself (concept, ideas, rules, etc.) is 100% human made.

For the unlikely case that anyone wants to sell this game in any form, then please contact me beforehand and share some of the profits. Selling versions of this game out of plastic or printed cardboard is highly illegal and shall be punished by contempt and ridicule.
