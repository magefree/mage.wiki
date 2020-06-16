## Introduction

MAGE consists of 11 main projects:
* Mage - contains main logic (entities)
* Mage.Server - RMI server, maintains tables & games, sends updates to clients, and receives client events
* Mage.Client - Swing UI, displays game state, and sends player events to the server
* Mage.Common - elements shared between the client and the server
* Mage.Sets - contains card sets and cards

* Mage.Verify - MTGJSON data verification
* Mage.Tests - testing API

* Mage.Tournament - tournament-related logic (full list below)
* Mage.Game - game-related logic (full list below)

* Mage.Deck - deck-related validators (full list below)
* Mage.Player - player and AI-related logic (full list below)


There are also currently many server plug-in projects:
* Mage.Deck.{Constructed,Limited} - deck validator for decks
* Mage.Game.{Brawl{Duel,FreeForAll},CanadianHighlanderDuel,Commander{Duel,FreeForAll},FreeForAll, FreeformCommander{Duel,FreeForAll},FreeformUnlimitedCommander,Momir{Duel,Game},Oathbreaker{Duel,FreeForAll},DreadfruitCommanderFreeForAll,TinyLeadersDuel,TwoPlayerDuel}
* Mage.Player.{AI.{Draftbot,MA,MCTS,Minimax},Human}
* Mage.Plugins.Counter
* Mage.Tournament.{BoosterDraft,Constructed,Sealed}

## Requirements & Documentation

The primary source of requirements and rules is the [Comprehensive Rules guide](https://magic.wizards.com/en/game-info/gameplay/rules-and-formats/rules).

Wherever possible, the exact meaning of the guide should be implemented. Class and property names should reflect the entities that the guide refers to. Avoid shortcuts, workarounds, and hacks because these will almost inevitably cause issues or bugs.

Throughout the code there are comments with the following format:  
`//20091005 - 704.5a/704.5b/704.5c`

These refer to sections of the Comprehensive Rules guide. The first number represents the date the rules guide was published, followed by a list of section numbers that apply to the code that follows the comment. There may be sections of code that apply to a specific section of the rules guide, but that aren't commented. This is most likely an oversight; feel free to update the code with the appropriate comment.

## Design Goals & Principles

One of the primary design goals of MAGE was to decouple the game display logic from the game play logic. This required that MAGE adopt a client/server model. This has the added bonus of allowing clients to be created for a variety of platforms.

One of the principles that was adopted was that of not trusting the client. No privileged data should be sent to the client at any time. This prevents a person from modifying or creating a client that would give them an unfair advantage.

Another design goal was server modularity. The server loads several different types of plug-ins at run-time. These plug-ins control what types of games are available on the server, what types of players are allowed, and what types of decks can be used. Servers can be configured via XML configuration files without having to rebuild. Hopefully, a variety of deck types, game types, and several different levels of AI players will become available over time.

## Projects

### Mage

The Mage project contains all common game logic. The primary classes of interest are:
* mage.game.GameImpl - entry point for a game, contains logic common to all game types
* mage.game.GameState - holds the current game state
* mage.players.PlayerImpl - contains logic common to all player types
* mage.cards.CardImpl - contains logic common to all card types
* mage.game.permanent.PermanentImpl - contains logic common to all permanents
* mage.abilities.AbilityImpl - contains logic common to all abilities
* mage.abilities.effects.EffectImpl - contains logic common to all effects

#### GameState class

The mage.game.GameState class holds the current game state. Game state consists a list of all players in the game, the current turn, the spell stack, exiled cards, the battlefield, continuous effects, triggered abilities, etc. A property of _mage.game.GameImpl_ called gameStates holds a list of all past game states in order. A particular game state can be bookmarked and the state of the game can be rolled back to that bookmarked state if an illegal action occurs. Bookmarked states are stored in a property of _mage.game.GameImpl_ called savedStates. savedStates is a stack of pointers into the gameStates collection.

### Mage.Common

Data is passed to the client using views. A view is a simplified version of the game state for the purposes of rendering. All views can be found in the mage.view package.

In order to facilitate server callbacks without requiring an extra RMI connection and port, a callback method on the server is continuously called by the client. The server blocks until there is data to send back to the client, at which point a return value is supplied to the pending client call. The classes that perform this functionality are found in the mage.interfaces.callback package.

### Mage.Client

The Mage.Client project consists of two main parts: an RMI Client that sends messages/requests to the server and a Swing user interface.

### Mage.Server

The Mage.Server project manages clients, players, games, tables, and chat rooms.

## Testing the Server

The server can be run in a test mode by supplying the command line argument `-testMode=true`. Test mode disables any deck validation allowing very small decks to be loaded.

When the server is running in test mode, a Quick Start button will be available on the Tables screen. This will create a two player game with a human and AI player, and load each player with a deck named test.dck located in the client root folder.

Test mode also enables a Cheat call from the client. A button labeled `Cheat` can be found on the Client in each player status region. Clicking this button will load a deck called cheat.dck located in the client root folder and send it to the Cheat method. This will put every card in that deck onto the battlefield under the control of the respective player.

A file called `init.txt` – located in the server config folder – can also be used to setup a particular game state. It'll be parsed and loaded when the Cheat button is used. The file has the following format:
```
# Format: <zone>:<nickname>:<card name>:<amount>
#
# zone ::= hand | battlefield | graveyard | library
# nickname: Computer | Human | <nickname>
#
#
hand:Human:Lightning Bolt:1
battlefield:Human:Brindle Boar:2
graveyard:Computer:Brindle Boar:1
library:Human:Doom Blade:1
battlefield:Human:Swamp:2
```
**Important!** To use cheat button you need to login with the same nickname as specified in init.txt, the computer's name should be also the same as specified there. For the example above, your nickname should be 'Human' while computer should have 'Computer'. In other words you may use any nicknames, just make sure they are the same both in the game and in init.txt.

In addition, the server's logging level can be changed to display fewer – or more – messages in the console.

## Debugging from your IDE

In case you use Debug mode in your IDE, you may start getting Mage.Client timeouts (mostly happens in IDEA, ok in Eclipse). To manage that use -Ddebug.mage VM argument when running Mage.Client.