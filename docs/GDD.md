# Game Design Document: Planetarium Imperium

## Overview

### Game Concept
Planetarium Imperium is a science-fiction competitive deck-building card game where two players battle to conquer planets and gain control of solar systems. Players build stronger decks as they progress, using cards, upgrades, and augments to defeat their opponent.

### Genre
Strategy, competitive card game, deck-building.

### Target Audience
Players who enjoy strategy games, collectible card games, deck-building mechanics, and science-fiction themes.

### Game Flow Summary
Players begin by drawing 10 random cards to create their starting decks. They then compete in a series of turn-based battles, each taking place on a planet with its own unique effect. The winner claims the planet and chooses the next planet from three randomly revealed options. After five planetary battles, the player who conquered at least three planets wins the solar system. The game continues until there are no planets left.

## Gameplay and Mechanics

### Gameplay

#### Game Progression
Each playthrough begins with both players creating a starting deck of 10 random cards. Players compete in battles to conquer planets and earn new cards. After every battle, each player chooses one new card from three random options. After each solar system, both players receive a permanent upgrade and an augment, also chosen from random options. Players gradually improve their decks throughout the game.

#### Mission/Challenge Structure
Each solar system contains five consecutive planetary battles. Every planet has a unique effect that changes the conditions of its battle. Winning a battle allows the player to claim that planet and choose the next planet from three random choices.

#### Objectives
The main objective is to conquer more solar systems than the opponent. Players must win at least three out of five planetary battles to claim a solar system. Individual battles are won by reducing the opponent's health to zero.

#### Play Flow
1. Both players draw 10 random cards to create their starting decks.
2. The first planet is randomly selected.
3. A coin flip determines who goes first in the first battle.
4. Each player starts with 100 HP.
5. Players draw five cards each turn and use up to three energy to play cards.
6. The battle continues until one player reaches zero HP.
7. Both players choose a new card from three random options.
8. The winner chooses the next planet from three randomly revealed options.
9. After five planetary battles, the player who won at least three claims the solar system.
10. Both players receive a permanent upgrade and an augment.
11. The process repeats until no planets remain.

### Mechanics

The game is turn-based and built around card selection, energy management, and strategic deck-building. Players use cards to attack their opponent and take advantage of the unique effects of each planet.

#### Objects
The main objects are playable cards, planet cards, upgrade cards, and augment cards. Players select cards from their hands and use them during battles. In the digital version, cards can be selected or dragged into the play area.

#### Actions
Players can:
- Draw five cards at the beginning of each turn.
- Play cards by spending energy.
- End their turn.
- Use one augment per turn on a card of their choice.
- Select new cards after battles.
- Choose the next planet after winning a battle.
- Select permanent upgrades and augments after completing a solar system.

The main interaction is through selecting and playing cards.

#### Combat
Combat is turn-based. Each player begins every battle with 100 HP. Players draw five cards per turn and use them to attack their opponent. Each card requires a certain amount of energy to play. Players start with three energy per turn, and unused energy does not carry over. Once a turn ends, all cards, whether played or not, return to the player's deck and the deck is shuffled.

The goal is to reduce the opponent's HP to zero. The loser of the previous battle goes first in the next battle.

#### Economy
The main resource is energy. Each player has three energy per turn to spend on cards. Cards have different energy costs. Players also build their collections by choosing new cards after every battle and gaining permanent upgrades and augments after every solar system.

#### Screen Flow
The game primarily uses two screens:

- **Battle Screen:** Displays both players' health, energy, decks, the current planet, the player's five-card hand, the play area, the augment slot, and the End Turn button.
- **Solar System Progress Screen:** Displays the five planets in the current solar system, which player conquered each planet, the total planets and systems won, and three planet options for the next battle.

The battle screen leads to the progress screen after a battle. The progress screen then leads to the next battle or the next solar system.

### Replay
A new playthrough begins with both players drawing 10 random cards from the playable deck. The planets and card choices are randomized, making each playthrough different. 

## The Story, Setting, and Character

### Story and Narrative
Planetarium Imperium takes place in a science-fiction universe where two competing players fight for control of different solar systems. The main narrative is the competition to conquer as many planets and solar systems as possible. 

### Game World

#### Areas
The main areas are the solar systems. Each solar system contains five planetary battles. Planets are selected from a shared pool, and conquered planets are permanently removed from the planet deck. The winner of each battle chooses the next planet from three random options.

### Characters
The two main characters are represented by the players and their opponents. Each competes to conquer planets and solar systems. 

## Levels

### Playing Levels
Each solar system acts as a level and contains five planetary battles.

Each planet has its own unique effect that changes how the battle is played. The first planet is randomly selected. After each battle, the winner chooses the next planet from three randomly revealed options.

The objective is to win at least three of the five battles to claim the solar system. The player who wins the most solar systems by the end of the game wins.

## Interface

### Visual System
The game uses a card-based interface with a space-themed background.

The battle HUD includes:
- Opponent health bar.
- Player health bar.
- Current planet card and its effect.
- Player deck.
- Five cards in the player's hand.
- Three energy indicators.
- Play area.
- Augment slot.
- End Turn button.

The solar system progress screen displays the five planets, battle results, each player's planet totals, solar systems won, and the three choices for the next planet.

The camera uses a static, two-dimensional view focused on the cards and game interface.

### Control System
Players interact with the game by selecting or dragging cards into the play area. They can select an augment, choose a planet, select new cards and upgrades, and press the End Turn button. The game is primarily controlled through mouse or touchscreen inputs in a digital version.

### Audio, Music, Sound Effects
The game could use atmospheric science-fiction music and sound effects for card plays, attacks, victories, and menu interactions. However, the game currently does not have these features.

### Help System
A help system has not yet been implemented. Basic instructions and a tutorial could explain the rules, card effects, energy costs, and progression system.

## Artificial Intelligence

### Opponent and Enemy AI
The game is designed primarily for two competing players. A more developed version could include an AI opponent that selects cards, manages energy, and makes strategic decisions.

## Technical

### Development Hardware and Software (including game engine)
The development hardware is a Lenovo ThinkPad X1 Carbon Gen 10 using Unity. 
