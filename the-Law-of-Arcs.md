## Golden Rules

**Structure of a rule.** Each paragraph in this document is a rule. Each rule have a title, written in bold. Each rule may have a paragraph. The rules form a forest structure, which allows each rule to be indexed with a unique number.

**Game mode annotation.** Arcs has a few **game modes**. Some rule are only in effect in one of the game modes. If so, its title will be annotated as: (b) for base game, (c) for campaign game, (2p) for 2 player game, (4p) for 4 player game, (opt) for optional rule. This annotation is not part of a rule's title.

**Clarifications**. Clarifications are text written in italics and parentheses (*like this*) that clarifies a rule, but are not part of the rule. (*This document will be functionally the same if all clarifications are removed.*)

**Classes of rules.**

1. **Definition.** This rule defines a term in bold.
2. **Imperative.** This rule defines an effect that must be executed. (*Some will use the word "must".*) It may refer to a player who must execute it.
  - **Prohibition.** A prohibition defines an effect that must not be executed. A prohibition typically contains the word "cannot".
3. **Permission.** A permission contains the word "may" or "can". Players can choose to take the action defined in a permission.
4. **Trigger.** This rule defines a **condition**, followed by an imperative or a permission / prohibition. Some condition check a game state using "if", in which case the trigger happens immediately when this game state occurs. Some condition check for an effect using "when". Then the trigger is a modifier.
   1. **Modifier.** A modifier is a trigger whose condition checks for an effect.
   2. **Non-recursive.** A modifier doesn't apply recursively to an effect caused by the modifier itself (*e.g. Sprinter Drive*).
   3. **No self-triggering.** If a card contains a modifier for secure, the action that secures the card does not trigger this modifier.
   4. **Replacement modifier.** Some modifiers have the structure "When A, instead B". If it applies, the new effect B replaces the original effect A that triggered the modifier. The parent effect of A is still the parent effect of B. Other modifiers that check for effect A no longer apply. Instead, modifiers that check for effect B apply.

**Combining rules.** If two rules that are in effect contradict, one must supersede the other. If a rule is superseded, it is no longer in effect. A rule written on a card supersedes a rule written in this document, and a rule that uses the term "instead" supersedes a rule that does not, and a rule that does not uses the term "by default" supersedes a rule that does, but a rule that uses the term "cannot" is absolute. An absolute rule supersedes other rules, unless another rule uses the term "ignore" and refer to its title.

**The Law.** The combination of all rules that are in effect is **the Law of Arcs**, or **the Law** for short. Players must follow the Law.

**Knowledge.** By default, all information are **public information**, all players may check it at any time. Some information are **private information**, known only to certain players. Players cannot reveal private information to other players, unless instructed. Information that is not known to any player is **hidden information**.

**Sequential.** In general, actions are executed in sequential order, unless a rule uses the term "simultaneous" or "simultaneously".

**Rollback.** In general, as long as an action does not reveal new information to the acting player, it can be undone with the consent of other players.

**Piece Limits.** All component supplies are limited, unless explicitly defined as **unlimited**. When a piece must be placed from an unlimited supply but the physical supply is empty, place a placeholder instead.

**Placeholder.** If an effect placed a placeholder for a piece, replace it with the real piece as soon as its supply becomes available.

**Do as Many as Possible.** If an imperative requires a player to place or return more pieces than possible, do the maximum possible.

**Tiebreakers.** When there is a tie for selecting a player, turn order is the default tiebreaker.

**Simultaneous effects.** If multiple effects happen simultaneously, and depend on each other, the current player chooses the order of resolution. If no player is taking a turn, the player with initiative chooses.

**Like vs. As.** *Verb A like B* is a shorthand for "Perform the action verb on A, follow the same rule as B, but A is not B". Therefore, if an imperative says "Verb all B", it would not apply to A. *Verb A as B* is a shorthand for "Perform the action verb on A, follow the same rule as B. A counts as B." Therefore, if an imperative says "Verb all B", it would apply to A.

**X to Y.** If a rule contains **X to Y**, it means to take Y action, the acting player must first take X action. **Y by X** means the same.

## Players

Arcs can be played by 2, 3, or 4 players. Each player has a color. The colors are Red, White, Yellow, and Blue. Throughout the game, players take turns and execute actions that change the game state. At the end of game, one player becomes the winner.

**Pieces.** Each player has 15 ships, 10 agents, 5 cities, 5 starports, a personal board, 2 power track markers, and an objective marker. Each piece has the player's color. The ships, buildings, agents, power track markers, and objective marker that belong to a player are called **Loyal pieces**.

**Rivals.** Other players are Rivals of a player. Pieces that belong to rivals are **rival pieces**.

### Identities

Players can have identities. If a player has an identity, rules applying to that identity apply to the player.

**Titles (c).** Titles are identities represented by cards. A title card contains rules that apply to the title. A player has a title while the title card is in their play area.

#### The First Regent (c)

The First Regent is an identity. Up to one player can have the First Regent identity. When a player **becomes the First Regent**, they take the First Regent Tile.

**The First Regent takes trophies.** When the Empire defends in battle, if there is a First Regent, the First Regent takes non-Loyal attacking pieces that are destroyed as trophies instead.

**The First Regent controls.** If no player is taking a turn, the First Regent controls Empire-controlled systems.

#### Regent (c)

Regent is a title. When a player **becomes a Regent**, they flip the Regent/Outlaw title card to the Regent side.

**Command the Imperial Fleet.** On their turn, a regent controls empire-controlled systems. A Regent can move and repair imperial ships, battle with imperial ships, and build at imperial ships. When a regent attacks in battle, they may choose Imperial ships in the battle system as attacking ships. When a regent battles another regent, the attacker may choose any imperial ships in the battle system as attacking ships, the rest adds to defending ships, ignoring Imperial Fleet protection.

**Imperial Fleet protection.** When a regent defends in battle, Imperial ships are defending ships. 

**Presence Law.** Regents cannot Command the Imperial Fleet unless they have presence in the system.

**Movement Law.** Throughout a move (*including catapult move*), the number of moving Loyal ships cannot be lower than the moving Imperial ships.

**Truce Law.** Regents cannot harm the Empire. Regents cannot harm or tax Rival regents in systems with Imperial ships.

#### Outlaw (c)

Outlaw is a title. When a player **becomes an Outlaw**, they flip the Regent/Outlaw title card to the Outlaw side.

**No Safe Passage.** Empire-controlled gates end catapult move for Outlaws.

#### Flagship rider (c)

Flagship rider is an identity. A player is a Flagship rider if they have a Flagship piece.

**No building on map.** A Flagship rider cannot build buildings in building slots on the map.

**Flagship Raid-dice limit.** When a Flagship rider defends, attacker ignores the *Building-less Raid-dice limit*.

## Non-player Factions

Non-player Faction are not Players.

### The Empire (c)

**Pieces.** The Empire has 15 Imperial ships, colored purple.

**Defender.** The Empire can be chosen as defender.

#### Imperial Supremacy

1. The Empire controls any system that has any fresh Imperial ship, ignoring player control. The systems controlled by the Empire are called **Empire-controlled** systems.

2. When an Imperial ship is in a catapult move, gates controlled by Regents cannot end catapult move.

### The Blight (c)

**Pieces.** The Blight has 24 blight tokens.

**Empty supply.** If a Blight must be placed but the supply is empty, take it from the player with the most Blight trophies, ignoring Do As Much As Possible.

**Defender.** The Blight can be chosen as defender.

### The Free States (c)

**Pieces.** The Free States has an unlimited supply of cities and starports, colored gray. Buildings that belong to the Free States are also called **Free buildings**; a city that belongs to the Free States is also called a **Free city**; a starport that belongs to the Free States is also called a **Free starport**.

**Defender.** The Free States can be chosen as defender.

**Raiding.** Players can raid the Free State. When they do, if the battle system is a planet, they may spend exactly 1 key symbol per battle to gain 1 resource of the planet resource type. This is a steal action.

### The Merchant (2p)

**Merchant hoards resources.** The Merchant has the resources stored on ambition boxes. These resources cannot be taken.

**Merchant War Profiteering.** The Merchant's Weapon resources count towards Warlord ambition.

**Merchant competes for ambitions.** The Merchant competes for ambitions. The Merchant does not score.

## Game State

### Zone

A zone is a logical object. A zone is a place that can contain a piece or a logical object. (*A zone can contain other zones.*). If the content of a zone is hidden, the zone is a **hidden zone**.

**Empty.** A zone that contains nothing is **empty**.

**Deck.** A deck is a zone that contains cards. The content of a deck is hidden and ordered.

**Discard pile.** A discard pile is a zone that contains card. The content of a discard pile is ordered.

#### Supply

A supply is a zone that contain one type of pieces. Pieces are in their supply by default.

**Unique.** At any time, for a type of piece, there can only be one supply.

**Supply on card.** If a rule says "hold" or "keep" a supply on a card, and the supply is in the general supply or in a play area, that supply is on that card instead. (*If that card is scrapped, discarded, or in the Court, that supply is back where it was by default.*)

### The Map

The Map is a zone.

**System.** The map is made up of **systems**. Systems are zones. There are two kinds of systems: **planets** and **gates**. A planet has a **planet resource type**, which can be one of the resource type. A planet has a **planet symbol**, which can be Arrow, Crescent, or Hexagon. A planet may have one or more **building slots**.

**at.** "At" is a shorthand for "in the same system as".

**Cluster.** The map has six **clusters**. Clusters are zones. Each cluster is identified by a **cluster number**, 1 through 6. Each cluster is made up of 1 gate and 3 planets. This allows each planet to be uniquely identified by the combination of cluster number and planet symbol.

**Out-of-play systems.** Some systems can be out-of-play, indicated by out-of-play markers. Pieces cannot be placed in or moved into an out-of-play system.

**Control.** Each system can be **controlled** by a player, a Non-player factions, or not controlled by anyone. A player controls a system if the number of their fresh Loyal ships in the system is greater than the number of fresh Loyal ships belonging to any other players. (*The Empire ignores this rule.*) If a system is controlled by a player, all the pieces in the system are controlled by the player. If a system is not controlled by a player and is controlled by a rival or a non-player faction, it is said to be **blockaded** for that player.

**Presence.** If a player or non-player faction has a Loyal piece in a system, they have **presence** in the system.

**Building slot.** A building slot is a zone that contains up to 1 building.

### The Court

The Court is a zone. The court contains the court deck, the card row, and the court discard pile.

**Court deck.** The content of the court deck is hidden information.

**Base card row.** For 2 player game, this contains 3 card slots. For 3 and 4 player games, this contains 4 card slots. In campaign game, this contains an extra card slot on the very left, containing the Imperial Council card.

**Card slot.** A card slot is a zone that contains up to 1 **base card** and a queue of attached cards. When a new card is attached to a base card, it is put at the end of the queue.

**Attached cards.** Attached cards cannot be influenced. When a base card is secured, all of its attached cards are also secured simultaneously. (*Resolve When Secured triggers as simultaneous triggers*)

**Removal.** When a base card is removed (*likely due to crisis*), if it has an attached card remaining, slide the first attached card down into its place. When an attached card is removed, cards that are behind it slide down into its place in the queue. Then move all the agents on the original card to the new card. If it has no attached card remaining, return all agents on it, then refill its card slot.

**Imperial Council card (c).** The Imperial Council card has two sides, called the **In Session** side and **Council Decided** side. While the Imperial Council card is on its Council Decided side, it cannot be influenced or secured. When the Imperial Council card is secured, flip it to its Council Decided side and place it in the card play area, and it is not refilled.

**Court Discard pile.** This is a public discard pile.

### General Supply

The **general supply**, or **the supply**, is a zone that contains other supplies. (*Despite its name, the general supply is not itself a supply by definition.*)

**Resource supplies.** The supplies for the five resources are in the general supply by default.

**Pieces of non-player factions.** The general supply also contains the supplies for pieces of non-player factions.

### Common Law booklet (c)

In campaign game, cards can be added to the Common Law booklet, also known as the rules booklet. Rules contained on cards that are in the Common Law booklet are in effect.

#### Edict row (c)

This is a special zone in the Common Law booklet. It contains a list of Edict cards, ordered by their Edict number in ascending order.

**Multi-modal Policies.** If multiple Edict cards have the same Edict number, they are called **Policies**. Only one policy is in effect and may be resolved.

### Ambition Display

The ambition display is a zone. It contains ambition markers and ambition boxes.

**Ambition marker.** There are three ambition markers. Each of them has two sides. The blue side is the **lower side**; the orange side is the **higher side**. Each side shows two numbers. The big number on top is the **major power value**; the smaller number on the bottom is the **minor power value**. The major/minor power values on each markers and each faces are 9/5 and 5/3, 6/4 and 3/2, 4/2 and 2/0.

**Ambitions.** There are 5 ambitions. Their names, ambition numbers, and the algorithm to compute its **ambition values** are:
  - Tycoon (2): counts Material & Fuel icons
  - Tyrant (3): counts captives
  - Warlord (4): counts trophies
  - Keeper (5): counts Relic icons
  - Empath (6): counts Psionic icons

**Ambition box.** An ambition box is a zone. Each ambition box shows an ambition and its ambition number. When an ambition box contains an ambition marker, its ambition is **declared**.

**Assign places for ambition.** For each declared ambition, compute the ambition values according to its algorithm. Exclude players whose number is 0 and rank the rest. The player who has the highest ambition value is assigned the 1st place for the ambition; the player who has the second highest ambition value is assigned the 2nd place for the ambition. If there is a tie for the highest ambition value, all players tied for that ambition value are assigned the 2nd place for the ambition, and all other players are not assigned a place for the ambition. If there is a tie for the second highest ambition value, all players tied with that ambition value are not assigned a place for the ambition. The player who is assigned the 1st place for an ambition **wins the ambition**; players who are assigned the 1st or 2nd place for an ambition **qualify for the ambition**.

### Hand

A hand is zone that contains action cards. Each player has a hand, its content is private to the player.

### Card Play Area

The card play area is a zone. It contains the zero marker, the leading card zone, the following card zone, the action discard pile, and the resource limbo zone.

**Public except face-down.** If a card is placed face-down in the card play area, its other face is private information to the player who played it. 

**Leading card zone.** This holds up to one action card. The action card in this zone is called the **leading card**. Its suit is called the **leading suit**.

**Following card zone.**

**Zero Marker.** The zero marker is a black cardboard with a "0" written on it. When the zero marker is placed on top of the leading card, the number of the leading card is 0.

**Action discard pile.** It is a deck. It is also treated as a hidden discard pile.

**Split discard pile (opt).** Ignore the Action discard pile rule. There are two action card discard piles, one face-up, one face-down. The cards in the face-up discard pile are public information; the cards in the face-down discard pile are hidden information. Discard face-down action cards in the Following card zone into the face-down discard pile; discard other action cards into the face-up discard pile.

**Resource limbo zone.** This contains resources.

### Card pips pool

This is a logical zone that holds the pips emitted by an action card.

### Power track

Each player has a score called **power**. The power track can represent power scores from -50 to 150. (*However, there are no bounds to possible power scores.*)

**Thresholds (b).** When the game is played by 2/3/4 players, the threshold is at 33/30/27 power.

**Objective scores (c).** In campaign game, the Power track also tracks Fate **objectives**. Objective scores can take a value from 0 to 50.

### Play area

A play area is a zone. Each player has a play area. A play area contains the player board, the ship supply, the agent supply, the starport supply, the card tableau, and sometimes a Flagship board.

**Loyal piece supplies.** A player's play area contains the supplies for their loyal pieces.

**Has resources.** A player **has** all the resources in their play area.

**Resource icons.** The number of **resource icon** a player has is the number of resource in their play area plus the number of guild cards of that resource type. 

**Favor. (c)** Players can have Rival agents as favors.

#### Player board

**City track and resource slots.** Players place the leftmost city on the city track, and return to the rightmost city slot on the city track. When a city is placed from the city track, it uncovers resource slots or city bonus. A player board contains the uncovered resource slots.

**Covering resource slot.** When a returning city covers a resource slot, the player rearranges. (*Even if the covered resource slot was empty.*)

**City bonus.** Uncovered when the 4th and 5th cities are placed.

**Captive box.** Pieces in the captive box are **captives**.

**Trophy box.** Pieces in the trophy box are **trophies**.

#### Outrage slots

This zone contains agents or placeholder that mark the outrages of a player, one per resource type. If there is an agent or placeholder in a slot for a resource type, the player is said to have outrage of that type. Resources of that type are said to be **outraged** for that player.

#### Reception zone

It is a temporary zone to hold tokens.

#### Resource slots

A resource slot is a zones that contain up to 1 token.

**Raid cost.** A resource slot may have a raid cost, denoted by at least one key symbol. The content of a resource slot with a raid cost can be stolen in a raid by spending key symbols.

**Collection condition.** Some resource slots have a **collection condition**, which limits when and what kind of tokens can be put into the resource slot.

**Card resource slot.** Some card use the term "holds resources". These cards contain resource slots. If a card or piece that contain resource slots are taken by a player, the content of the resource slots stay on the piece or card. If a card or piece that contain resource slots is buried, discarded, or scrapped, the content of the resource slots return to the supply.

**Unlimited.** Some card resource slots are **unlimited**. They count as infinite number of resource slots that are all the same.

**Frozen.** A resource slot can be **frozen**, which means the token it contains cannot be spent, discarded, or returned, except when an effect explicitly refers to the resource slots or the card containing the resource slots. (*They cannot be discarded even when provoking outrage. They can still be stolen, taken, or scrapped. An example of explicit reference is [Policy of War](https://cards.ledergames.com/card/ARCS-AID03), which explicitly refers to the Imperial Trust.*)

**Player board resource slots.** Each uncovered resource slots on the player board can hold 1 resource token. The raid cost is indicated by the key symbol(s) above it.

**First Regent Tile (c).** The First Regent Tile is a cardboard piece. It contains an unlimited frozen resource slot called the **Imperial Trust**.

### Pieces

**Fresh / Damaged.** Some pieces has a **damaged** state. A piece that has a damaged state but is not damaged is **fresh**.

**Tough.** Some pieces are tough.

#### Initiative marker

The initiative marker is a wooden piece.

**Unseized / Seized.** The initiative marker has two states, unseized or seized. The seized state is shown by lying down the initiative marker.

**Initiative player.** The player who currently holds the initiative is the **initiative player**.

#### Tokens

**Attach.** Some tokens can be attached to other tokens. (*e.g. Seat tokens can be attached to building tokens.*) When you do, place the tokens touching each other.

##### Buildings

Buildings are triangle tokens.

**Damaged.** Buildings can be damaged or fresh.

**Activation.** Each building has an **activated** state.

**City.** A city is a building.

**Starport.** A starport is a building.

##### Blight tokens (c)

Blight are round tokens.

**Tough.** Blight are tough.

**Damaged.** Blight can be damaged or fresh.

**Stops catapult.** Blight in a gate end catapult move.

#### Ships

Ships are wooden pieces.

**Damaged.** Ships can be damaged or fresh.

#### Flagship & Flagship board

A Flagship is a ship. It is combined with a **Flagship board**. The Flagship board represents the internal state of a Flagship. It has two rows of building slots. Buildings on the lower row are **Upgrades**; buildings on the upper row are **Armor**. Upgrades and Armor are **Flagship buildings**.

**Flagship buildings.** The buildings on the Flagship board are in the system of the Flagship. But they are not on the map. When the Flagship is defending, the Flagship buildings are also defending.

**Always Fresh.** A Flagship is always fresh.

**Upgrade benefit.** If the Flagship board has a building in an Upgrade slot, that Upgrade rule shown on the [Flagship Upgrades ability card](https://cards.ledergames.com/card/ARCS-AID10A) is in effect. It is said the Flagship piece has that Upgrade. (*Damaged Upgrade still gives benefit.*)


#### Agents

Agents are wooden pieces. (*Agents do not have a damaged state.*)

### Cards

#### Action Cards

Action cards are the most important cards in Arcs and drive all the actions in game. Each Action card shows a suit, a number, several pips, and an ambition.

##### Suit

Each suit correspond to a different set of actions that can be taken by spending its pips.

- Construction: Build, Repair
- Mobilization: Move, Influence
- Administration: Tax, Influence, Repair
- Aggression: Battle, Secure, Move

##### Number and ambition

The initiative player can lead an action card and declare the ambition shown on the action card.

**The 1s. (4p)** The 1s of the four suits don't show an ambition. The initiative player cannot play a 1 to declare an ambition.

**The 7s. (4p)** The 7s of the four suits show a question mark for ambition, this means any one ambition.

##### Event cards (c)

Event cards are used in campaign game. They don't have pips, suit, or number. They can only be played face-up in the follow card zone.

**Pips.** An event card emits no pips if another Event card has been played this round, or the Imperial Council card is secured and placed in the card play area prior to the card being played. Otherwise, it emits the same pips as the leading card.

**Must pass.** Because Event cards can not be played as the leading card, if an initiative player has only Event cards in hand, they must pass.

#### Lore Cards

A Lore card contains some rules.

#### Guild Cards

A Guild card has a resource icon, a raid cost or a protected symbol, and some rules.

**Protected. (c)** A guild card may be protected, indicated by the protected symbol. A protected guild card cannot be removed from its holder's play area except when they provoke outrage, or when a card refers to it explicitly. (*A card may refer to itself, e.g. Sycophants.*)

#### Leader (b)

#### Fate deck (c)

#### Title cards

### Dice area

The dice area is a zone. It contains the dice supplies, dice pool, and the symbol pool.

**Dice supplies.** The dice start the game in respective dice supplies.

**Dice pool.** The dice are collected into the dice pool to be rolled.

**Symbol pool.** The symbol pool is a logical zone, it contains symbols emitted by rolled dice form the symbol pool to be resolved.

#### Battle dice

**Skirmish dice.** There are six skirmish dice. Skirmish dice are blue. The six faces are blank, blank, blank, 1 Hit, 1 Hit, 1 Hit.

**Assault** **dice.** There are six assault dice. Assault dice are red. The six faces are blank, 1 Hit, 2 Hit, 1 Hit + 1 Self-hit, 2 Hit + 1 Self-hit, Intercept + 1 Hit.

**Raid dice.** There are six raid dice. Raid dice are orange. The six faces are Intercept, 1 Building-hit + 1 Self-hit, 1 Building-hit + 1 Self-hit, 1 Building-hit + 1 Key, 1 Self-hit + 1 Key, 1 Intercept + 2 Key.

#### Number die (c)

A black die with number 1 through 6.

#### Event die (c)

A black die. The faces show the three planet symbols (Arrow, Crescent, Hexagon) combined with Event or Crisis symbol. The six faces are Edict + Arrow, Edict + Crescent, Edict + Hexagon, Crisis + Arrow, Crisis + Crescent, Crisis + Hexagon.

## Phases

### Campaign game

A campaign game consists of three Acts, an Intermission between every two Acts, and a Determine Winner phase.

### Base game

A base game of Arcs, also known as single-session, or short Arcs, consists of a Setup phase, up to 5 chapters, and a Determine Winner phase.

### Act (c)

Acts are only used in campaign game. An Act consists of a Setup phase and one or more chapters. Act I and Act II of a campaign game consist of 3 chapters; Act III consists of up to 4 chapters.

### Setup

See Setup aid for the steps. In a Setup phase, ignore all rules that prohibits removing pieces. (*e.g. for Flagship*)

### Intermission (c)

An Intermission is a Setup phase that happen after Act I and II in campaign game. See Intermission aid for the steps.

### Chapter

A chapter is the basic unit of Arcs game. A chapter consists of a number of rounds and an End of Chapter phase.

#### End of Chapter phase

1. **Scoring Ambitions**
   1. Resolve effects that happen *at the start of scoring*.
   2. Score ambitions. (In Act 3, also score grand ambitions.)
   3. Advance objectives that happen at the end of a chapter.
   4. Resolve effects that happen *after scoring*.
2. **Clean Up & Flip Ambition Marker.** If Tyrant ambition was scored, return all captives. If Warlord ambition was scored, return all trophies. Flip the ambition marker that is on its lower side and has the smallest number, if any. Return ambition markers to the slots in descending order.
3. **End Game or Advance Chapter.**
   1. **Check objective (c).** If a player's final objective is at “0”, the game ends.
   2. **Check threshold (b).** If a player's power score reaches the threshold, the game ends.
   3. If it was the last chapter, the game ends.
   4. If the game ends, resolve effects that happen *at end of game*. Then enter the Determine Winner phase.
   5. Advance the chapter marker.
4. **Draw Cards.** Each player draws 6 cards for the next chapter.

#### Score Ambitions

For each declared ambition, sum up the ambition markers in the ambition box. The player who is assigned 1st place for the ambition gain the total major power scores. The players who are assigned 2nd place for the ambition gain the total minor power scores.

#### Scoring Grand Ambitions (c)

In campaign games, each A or B Fate has up to 2 Grand Ambitions in Act III. When the condition of a Grand Ambition is met, it is said to be **fulfilled**. Fulfilling one Grand Ambition at end of chapter 1/2/3/4 awards 2/3/4/5 power, and fulfilling two Grand Ambitions at end of chapter 1/2/3/4 awards 4/8/14/20 power. (*Fulfilling more awards no additional point.*)

### Round

1. Initiative player must either pass initiative or take a turn. If the player's hand is empty, they must pass initiative.
2. Clockwise, each player who has a card in hand takes a turn.
3. **Check Initiative.** If initiative was seized, it becomes unseized. Otherwise, initiative is given to the player who surpassed with the highest card. If nobody surpassed, the initiative player keeps the initiative.
4. **Resolve Council or Event (c)**
5. **Discard Cards & Check for New Round.** Resolve effects that happen at end of round. Discard all cards in the card play area. If any players have any action cards left in their hand, start the next round. Otherwise, enter the End of Chapter phase.

### Turn

While a player takes a turn, they are the **acting player** of the turn.

1. **Play a card.** Acting player must Lead, Surpass, Copy, or Pivot.
2. Initiative player may declare the ambition on their leading card. Other players may play a card to seize initiative. (*Some card allows a player to do both. In this case, they may do it in either order.*)
3. **Prelude.** Acting player can takes any prelude actions of resources and cards.
  - **End of prelude.** Return resources in resource limbo zone to supplies.
4. **Card actions.** Acting player can spend any pips emitted from the card to optionally take standard actions or New Actions. These actions are child actions of the action in step 1.

### Resolve Council or Event (c)

This phase only happen in campaign game. If the Imperial Council card is placed in the card play area, resolve Council. Otherwise if any player played an Event card, resolve Event.

#### Resolve Council

1. Return the Imperial Council card to its card slot
2. The securer may call a Summit
3. If the securer is a Regent, they become the First Regent. If the securer is an Outlaw, they steal resources from the Imperial Trust up to their number of empty resource slots. The First Regent loses 1 Power for each resource stolen this way.
4. The securer chooses to resolve either an Edict phase or a Crisis phase.

#### Resolve Event

1. The initiative player may call a Summit.
2. The initiative player rolls the event and number dice.
3. If the Event die emits an Edict symbol, resolve an Edict; if the Event die emits a Crisis symbol, resolve a Crisis.

### Summit (c)

A Summit phase consists of the Call to Order phase and Negotiations phase.

**Speaker.** The player who called the Summit is also known as the Speaker.

#### Call to Order

The Speaker may take Call to Order actions, in any order.

- **Return favors.**
- **Petition the Council.**
- **Leave the Empire.**
- **Revive the Empire.**

#### Negotiations

Any player may take any negotiation actions targeting a Rival with their consent.

- **Promise Favor.** Give 1 Loyal agent from supply to a Rival as a favor.
- **Cede Control.** Replace 1 Loyal piece on the map with 1 Rival piece of that type. A player cannot replace a Loyal building this way if there is a Loyal ship in its system. A player cannot replace their last city, last starport, or last ship on the map.
- **Delegate Authority.** Replace 1 Loyal agent on a card in the Court with a Rival agent.
- **Transfer Asset.** Give 1 captive, trophy, favor, or resource to a Rival. If it is their Loyal piece, return it to their supply. Forcing a player to give a resource with Return Favors costs Favors equal to its raid cost instead.
- **Invite to Empire.** Only the First Regent can take this action. Target Outlaw becomes a Regent.

**Multipart negotiations.** Players may agree among themselves to simultaneously take any number of Negotiation actions that can be resolved immediately.

**Ending Summit.** If there is no negotiation underway, the Speaker can count down from five seconds. If no one starts negotiating, the Summit ends.

### Edict (c)

Resolve each card in the Edict row in ascending order.

### Crisis (c)

Resolve the following effects. These effects have no acting player.

1. **Blight Crises.** Resolve a Blight Crisis effect in each system with Blight.
2. **Fate Crises.** In turn order, resolve the crisis box of all cards in players' play areas.
3. **Court Crises.** The player who resolves the Crisis rolls the event and number dice unless they already rolled them this round. Resolve the Crisis box on each Vox card in the Court from left to right.
   * Resolve Crisis box on attached cards before the base card. If there are multiple attached cards, resolve their Crisis box in the reverse order in the queue.

### Determine Winner

1. **Check final objectives (c).** If a player has final objective marker at “0” and has at least 1 Power, the player wins the game. If multiple players satisfy the condition, consider only these players for step 2. Otherwise, consider all players for step 2.
2. **Check power scores.** For the players eligible for victory, the player with highest power wins the game.
3. **Campaign tiebreaker. (c)** In campaign game, break ties for highest power in favor of “A” Fates over “B” Fates, and “B” Fates over “C” Fates.
4. **Final tiebreaker.** If there is still a tie, break tie in turn order. 

## Effects

An effect is a change of game state. An effect may be executed by a player. The player who executes the effect is the **acting player.**

**Nesting effects.** If the definition of an effect uses another effect, it **contains** the other effect. If effect A contains effect B, B is a **child effect** of A, A is the **parent effect** of B.

**Target.** Some effect mentions any number of targets. A target is a piece or logical object as described by the effect itself. An effect cannot be executed if a target does not exist.

**All must be allowed.** If an effect is not optional and cannot be executed, its parent effect cannot be executed.

### Actions

Action is an umbrella term for Standard actions, Prelude actions, and New actions. Actions are effects. Actions always have an acting player. A player who executes an action is also said to be **taking an action**.

#### Standard actions

Standard action is an umbrella term for Build, Repair, Move, Tax, Battle, Influence, and Secure. These actions appear on the action cards.

##### Build

Place a piece. If the system is blockaded, the piece is placed damaged instead.

**Build a building.** Players can build a building in target empty building slot in a system with presence.

**Build a ship.** Players can activate a Loyal starport to build a ship at the starport.

**Build a ship using Flagship.** Players can activate a Loyal Flagship to build a ship.

**Build Upgrade/Armor.** Players can build buildings as Upgrade or Armor on their Flagship board, if the Flagship is in a system that meets the condition shown on the building slot. Players cannot build an Armor cannot if the Upgrade below it is damaged.

##### Repair

Transition target piece to the fresh state.

**Repair Loyal pieces.** Players can repair Loyal pieces.n

**Free-riding. (c)** Players can repair controlled Free buildings.

**Repair a Flagship.** When a Flagship is repaired, instead repair 1 Upgrade or Armor.

##### Move

1. **Choose starting system.** Choose a system to move from.
2. Acting player may use a target in the starting system to declare catapult move.
3. **Take a move.** Choose a subset of pieces in the starting system as moving pieces. Choose a destination system. Transfer the moving pieces from the starting system to the destination system.
4. If Catapult move was declared in step 3, check if the destination system or something in the destination system ends catapult move. If not, the player may return to step 3.

**Move Loyal ships.** Players can choose Loyal ships as moving pieces.

**Move to adjacent system.** Players can move pieces into an adjacent system.

**Cannot catapult move.** Some pieces cannot catapult move. They cannot be chosen as moving pieces if catapult move was declared in step 2. (*Even if the catapult move ends at an adjacent system.*)

**Planet stops catapult move.** Planets end catapult move.

**Rival control stops catapult move.** A gate controlled by a Rival ends catapult move.

##### Tax

Activate target to gain a resource.

**Taxing on a planet.** If the target is on a planet, gain a resource of the planet resource type.

**Tax occupied rival cities.** Players can tax rival cities under their control. When a player taxes a rival city, capture a rival agent from supply.

**Tax like Loyal.** "Tax like loyal" is a shorthand for "tax ignoring control and don't capture agents". 

**Implicit association.** When a Loyal piece of a player is taxed, they are also taxed.

##### Battle

When a player takes the battle action, they are the **attacker**.

1. **Choose battle system and attacking ships.** Attacker chooses a system as the **battle system**. All Loyal ships in the battle system are **attacking ships**.
2. **Choose Defender.** Choose a player or non-player faction with presence in the battle system as defender. Loyal ships of the defender in the battle system are **defending ships**. Other Loyal pieces of the defender in the battle system are also **defending pieces**.
3. **Collect Dice.** For each attacking ship, attacker may collect up to 1 battle die.
4. **Roll and Resolve Dice.**
   1. Attacker rolls the collected battle dice.
   2. Attacker deals self-hits to attacking ships. If the attacker rolled any number of intercept symbol, they are intercepted.
   3. Attacker deals hits to defending piece, ships first, and deal building hits to defending building. Treat this as one single effect.
   4. If any attacking ship is not destroyed, attacker may spend key symbols to steal from defender.

**Raid.** **Raid** is a short hand for "Battle and collect raid dices".

**Flagship collects battle dice.** For a Flagship, instead collects battle dice up to its number of fresh starports on its Flagship board.

**Attacking Flagship takes hits.** When a Flagship is attacking, attacker deals self-hits to it like ships.

**Defending Flagship takes hits.** When a Flagship is defending, attacker deals hits to the it like buildings. (*Hit must be dealt to non-Flagship ships first. Building hit can be dealt to the Flagship.*)

**Raid building.** Players can raid if there are defending buildings.

**Building-less Raid-dice limit.** If the defender has no building on the map, the attacker can collect raid dice.

##### Influence

Place an agent on target base card in the Court.

**Influence base card.** Players can influence any base card.

##### Secure

0. Choose target card in the court.
1. Resolve its *When Secured* effects, if any. (*This can modify subsequent steps.*)
2. Capture rival agents on the card; return Loyal agents.
3. Take the card.
4. If it is a base card, draw a card from the court deck to refill.

**Secure by plurality.** Players can secure a card if they have more (and non-zero) Loyal agents on that card than any other players.

#### Prelude actions

A **prelude action** is written in the shorthand "Prelude: effects". The effect can be taken during the prelude phase.

##### Resource prelude action

Players can spend a resource to optionally take its prelude action.

* Material: Build or Repair.
* Fuel: Move.
* Weapon: Add Battle to the possible action that can be taken with card pips
* Relic: Secure.
* Psionic: Take an action listed on the lead card.

**Card prelude cooldown.** Players cannot use Prelude actions on cards secured in the same Prelude.

**Resource limbo.** A resource spent in prelude is put in the resource limbo zone instead. (*At end of prelude, they return to supply.*)

**Outraged resource.** A player cannot spend an outraged resource to take its prelude action.

#### New actions

A **new action** is a replacement modifier for a standard action, written in the shorthand "New Action (Standard Action): effects...". When a player takes the standard action by spending an action pip or a resource, they may instead apply the replacement modifier and take the new action.

### Other effects

**Activate.** Transition target piece to activated state.

- **Activate Loyal buildings.** Players can activate Loyal buildings.
- **Free-riding.** Players can activate controlled Free buildings.
- **Cannot activate Flagship building.** Players cannot activate Flagship buildings.

**Capture.** Take a piece and place it in the captive box.
- **Capture an agent from supply.** Place an agent into the captive box.

**Change policy (c).** Choose a different Policy Edict card to be in effect.

**Choose as defender.** Choose target player or non-player faction. They defend. A player cannot choose themselves as defender.

**Copy.** Play a card face-down into the follow card zone to emit a pip of the leading card.

**Damage.** Short hand for "transition a fresh piece into the damaged state."

**Deal hits.** Assign hits to pieces sequentially to hit the pieces.

- **Deal hits to tough pieces.** Players must assign 2 hits to a tough piece to hit it.

**Declare Ambition.**
1. Place the ambition marker with the biggest number in an ambition box. Players cannot declare ambition if there is no ambition marker available.
2. Place the zero marker on the leading card if there is one.

**Defend.** (*This effect does nothing by default. But some card rule may modify this effect.*)

**Destroy.** Return a piece from the map.

- **Take Non-Loyal piece as trophies.** When a player destroys a non-Loyal piece, they take the piece as trophy instead.
- **Destroy a city.** When a city on the map is destroyed, the acting player must
    1. Provoke outrage for the planet type of the system where the city was destroyed.
    2. If they destroyed a rival city, ransack the court against the rival.

**Discard.**
- **Discard a resource.** Return target resource from a resource slot to supply.
- **Discard a card.** Place target card into its discard pile. 

**Enforce policy (c).** Resolve a Policy Edict card that is in effect.

**Flip the Imperial Council to In Session. (c)** If the Imperial Council card is on its Council Decided side, flip it to In Session side. If the card is placed in the card play area, return it to Court. 

**Gain**.
  - **Gain a resource.** Place a resource into the reception zone. Rearrange.
  - **Gain a card.** Take a card from its deck.

**Give.** Transfer a piece into another player's play area.

- **Give a resource.** Transfer a resource into another player's reception zone. They rearrange.

**Harm.** Harm is an umbrella term for

* choose a player as defender
* hit a piece (except by dealing self-hits), damage a piece, destroy a piece

- **Implicit association.** When a Loyal piece of a player is harmed, they are also harmed. 

**Hit.** Damage target fresh piece, or destroy target damaged piece.

- **Hit a Flagship. (c)** When a Flagship is hit, instead hit a piece on its Flagship board. An Upgrade cannot be hit if it there is an Armor above it. (*If the Flagship board is empty, nothing happens.*)

**Intercept.**
- **Fresh ships intercept.** When a player is intercepted, they deal hits to attacking ships equal to fresh defending ships as self-hit.
- **Flagship doesn't intercepts by default.** If a Flagship is defending, don't count it when calculating the hits for Fresh ships Intercept.

**Lead.** Play a card face-up into the leading card zone to emit all the pips shown on the card.

**Leave the Empire. (c)** Outlaws cannot take this action. Become an Outlaw. If you are the First Regent, target Regent with the most Power becomes the First Regent. (*Resources stay in the Imperial Trust.*) If there are no other Regents, return all resources from the Imperial Trust to the supply, losing 1 Power per resource returned, and place the First Regent tile in the supply.

**Pass initiative.** Give the initiative marker to the next other player clockwise who has a card in hand. If none exists, keep the initiative. End the round. If all players whose hand are non-empty pass initiative consecutively, all players discard  their hand and enter the End of Chapter phase.

**Petition the Council. (c)** Flip the Imperial Council to in Session.

**Play a card.** Transfer a card from hand into the card play area.

**Place.** Transfer a number of pieces from their supply into a zone.
- **Loyal by Default.** Place fresh Loyal pieces by default.
- **Do as many as possible.**

**Pivot.** Play a card of a suit different than the leading suit face-up into the follow card zone to emit a pip of the played card.

**Provoke Outrage.** Place an agent onto the outrage slot of the resource type on the player board. If there is no agent in supply, use a placeholder instead. Discard all resources of the outrage type. Discard all Guild cards of the outrage type.

**Ransack the court.** Secure a card that has at least one of the defender's agent, taking all rival agents on the card as trophies instead.

**Rearrange.** Move tokens between resource slots and reception zone any number of time. Then discard all the tokens in the reception zone.

**Remove.** Transfer a piece out of its current zone.
- **Cannot remove Flagship.** A Flagship cannot be removed.
- **Upgrade/Armor integrity.** An Upgrade cannot be removed if it has an Armor above it.

**Replace.** Return a piece and place another piece in its place simultaneously. If the old piece was damaged, the new piece is placed damaged. The supply to place from must be non-empty, ignoring *Do as many as possible*.

**Reroll.**

1. Choose the dice
2. Roll all of them simultaneously

**Resolve.**
- **Resolve a card.** Execute the imperatives written on that card 
- **Resolve part of a card.** Execute the imperatives written in that part of the card.
- **Resolve a Blight Crisis. (c)** In a system, deals 3 hits per fresh Blight, plus 1 hit per damaged Blight to ships, Imperial ships first, fresh ships first. If no Imperial ships remain, deals the full remaining hits equally to Loyal ships of each player, fresh ships First.
  - **Blight hits Flagship.** In a Blight Crisis effect, deal hits to non-Flagship ships first. Then deal hits to the rightmost Armor on the Flagship board. Then deal hits to the leftmost Upgrade on the Flagship board.

**Return.** Remove a number of pieces and transfer them back to their supply.
- **Do as many as possible.**

**Return favors.** Return favors of a players to force them to take a negotiation action you choose, targeting you, in the way you choose. By default, each negotiation action costs 1 favor.

**Revive the Empire.** You can take this action only if there are no Regents. Become a Regent and take the First Regent tile.

**Roll dice.** Roll all dice simultaneously

**Scrap.** Remove target from the game.

**Seize initiative.** Take the initiative marker if it is unseized. If you do so, it becomes seized.
- **Play an extra card to seize.** After playing a card, once per turn, before taking any action, a player except the initiative player may play a card face down to seize initiative.
- **Surpass with a 7 to seize.** When a player surpasses with a 7, they seizes initiative.

**Spend.**

- **Spend a resource.** Return target resource from a resource slot to supply.

**Steal.** Take target piece from another player's play area.

**Surpass.** Play a card of the leading suit but higher in number than the leading card face-up into the follow card zone to emit the pips shown on the card.

**Swap.** Give the prompted piece and take the prompted piece at the same time.

**Take.** Transfer a piece into the acting player's play area.

- **Take a resource.** Put a resource into reception zone. Rearrange.
- **Take as trophy.** Take a piece and put it in the trophy box.

**Take hits.** Shorthand for "be dealt hits".

**Use to declare catapult move.** (*See Move action*)

- **Loyal starports enables catapult move.** Players can use Loyal starports to declare catapult move.
- **Free-riding (c).** Players can use a controlled Free starport to declare catapult move