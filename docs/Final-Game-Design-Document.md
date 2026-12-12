# Threatline – Game Design Document

## Overview

### Game Concept

Threatline is a competitive, two-player strategy card game in which one player takes the role of the Attacker and attempts to move Threat cards through three lanes into a shared Protected Area. The other player takes the role of the Defender and uses Response cards to intercept and eliminate incoming Threats.

Players must strategically place, move, and manage their cards while anticipating their opponent's actions. Matching Threat and Response cards trigger successful defenses, while mismatched cards allow Threats to continue advancing.

The Attacker wins by successfully moving three Threat cards into the Protected Area. The Defender wins by preventing the Attacker from achieving this objective before the end of Turn 25.

The intended game experience focuses on strategic decision-making, resource management, timing, and competition between two players.

**Developed Version:** The completed version includes local two-player gameplay, three Threat and Response card pairs, three Special card types, collision mechanics, turn management, victory conditions, a help screen, and a restart system.

### Genre

- Strategy
- Card game
- Turn-based competitive game
- Local multiplayer

### Target Audience

Threatline is intended for players who enjoy strategy games, card games, and competitive experiences that reward planning and tactical decision-making.

The game is designed for casual players and people who enjoy playing strategy games with friends or family. Its straightforward controls and in-game help screen make the rules accessible to new players, while its card interactions and special abilities provide opportunities for more advanced strategies.

### Game Flow Summary

When the game launches, players are taken directly to the main game board.

The game automatically initializes the decks, shuffles the cards, and distributes three cards to each player. The Attacker takes the first turn.

During gameplay, the Attacker and Defender alternate actions. Players can place cards, move cards already on the board, or draw additional cards. Special cards provide additional strategic options for the Attacker.

The game continues until the Attacker successfully moves three Threats into the Protected Area or the Defender survives until the end of Turn 25.

Players can access the Help screen during gameplay to review the rules and card interactions. They can also restart the match using the Restart button and confirmation prompt.

### Look and Feel

Threatline uses a clean, colorful, board-based interface designed to make card types, board positions, and game information easy to distinguish.

The visual style is minimalistic and uses colored UI elements rather than detailed character artwork or realistic environments.

The card color palette is:
- Threat cards: Pink (#FF8BD4)
- Response cards: Green (#79FF89)
- Special cards: Yellow (#FFFA81)
- Board lane colors: Blue (#7FEDFF), yellow (#FFFA81), pink (#FF8BD4), and green (#79FF89)

The interface includes clearly labeled board spaces, player hands, turn information, card references, game messages, and interactive buttons.

The overall presentation prioritizes readability and functionality.

## Gameplay and Mechanics

### Gameplay

#### Game Progression

Threatline progresses through alternating turns between the Attacker and Defender.

The Attacker attempts to advance Threat cards through the board and reach the Protected Area. The Defender attempts to intercept those cards before they reach their destination.

Each completed round advances the turn counter. The game ends when either player satisfies their victory condition.

#### Mission/Challenge Structure

The game does not contain separate missions, campaigns, or stages.

Instead, each match is a self-contained competitive challenge. Players must adapt their strategies based on the cards available to them, the current board state, and their opponent's decisions.

#### Puzzle Structure

Threatline does not contain traditional puzzles or predetermined solutions.

Its strategic challenge comes from deciding where to place and move cards, identifying matching Threat and Response combinations, managing available actions, and determining when to use Special cards.

Players must evaluate the board and anticipate possible responses from their opponent.

#### Objectives

**Attacker Objective:**
- Move three Threat cards into the Protected Area.
- Prevent the Defender from successfully intercepting too many Threats.
- Use Special cards strategically to bypass or remove defensive obstacles.

**Defender Objective:**
- Prevent Threat cards from reaching the Protected Area.
- Use matching Response cards to eliminate Threats.
- Manage the available Response cards and maintain control of the board.
- Survive until the end of Turn 25.

#### Play Flow

1. The game initializes and shuffles the three decks.
2. The Attacker receives three Threat cards.
3. The Defender receives three Response cards.
4. The Attacker takes the first action.
5. The Defender takes their action.
6. The round completes and the turn counter advances.
7. Players continue placing, moving, and drawing cards.
8. Successful collisions may grant the Attacker an additional action and cause the Defender to skip their next action.
9. The game ends when either victory condition is achieved.
10. Players can restart to begin another match.

### Mechanics

Threatline uses a turn-based system in which cards represent offensive and defensive actions. The board is divided into three lanes, each containing three positions, followed by a shared Protected Area.

The main card types are:

**Threat Cards**
- FIRE
- BREACH
- JAM

**Response Cards**
- WATER
- REINFORCE
- REPAIR

**Special Cards**
- JUMP
- SLIDE
- DESTROY

#### Physics

Threatline does not use a physical simulation system.

All gameplay interactions are handled through logical rules, board positions, card data, and Unity UI elements.

There are no gravity, collision physics, or environmental physics systems. Card collisions are determined by the game's programmed rules.

#### Movement

The board contains three lanes. Each lane has three positions:

1. INCOMING
2. DANGER
3. DEFEND

Beyond these positions is the shared PROTECTED AREA.

Threat cards:
- Can only be placed in INCOMING.
- Move forward one position per action.
- Cannot change lanes through normal movement.
- Cannot advance into the Protected Area until they have reached DEFEND.
- Only one Threat can occupy a lane at a time.
- A maximum of three Threats can be on the board simultaneously.

Response cards:
- Can only be placed in DEFEND.
- Can move backward from DEFEND to DANGER.
- Can move from DANGER into INCOMING only when a Threat occupies that position.
- Cannot change lanes.

Special movement:
- JUMP allows a Threat to skip one position.
- SLIDE allows a Threat to move into the same position in an adjacent lane, provided that lane does not already contain another Threat.
- DESTROY removes a Response card located ahead of a selected Threat in the same lane.

#### Objects

The primary interactive objects are Threat cards, Response cards, Special cards, board spaces, decks, and discard piles.

Cards are represented using Unity UI elements and contain information identifying their type and name.

Players interact with cards by selecting them and then selecting a valid destination or target.

Cards are removed from the board when successfully discarded through a collision or Special card ability.

Discarded cards are placed into their respective discard piles and can return to play when the corresponding deck becomes empty.

#### Actions

Each player normally receives one action per turn.

Available actions include:

**Place a Card**
- Select a card from the player's hand.
- Select a valid board space.
- The card is placed if the move follows the game's rules.

**Move a Card**
- Select an eligible card already on the board.
- Select a valid destination.
- The card moves if the destination and movement satisfy the rules.

**Draw a Card**
- Draw exactly one card from the appropriate deck.
- Drawing consumes the player's entire action.

Players with an empty hand must use their action to draw a card when possible.

The Attacker can draw Special cards when exactly three Threats are on the board and they do not already hold a Special card.

The Attacker has no hand-size limit. The Defender has a maximum hand size of five Response cards.

At the five-card limit, the Defender cannot draw additional cards and must use another legal action.

If a deck becomes empty, its discard pile is shuffled to create a new deck. If both are empty and no legal action is available, the player skips their action.

**Special Card Actions**

JUMP:
- Moves a Threat from INCOMING directly to DEFEND, skipping DANGER.
- Moves a Threat from DANGER directly into the Protected Area, skipping DEFEND.
- Any Response in the skipped position remains unaffected.

SLIDE:
- Moves a Threat into the same position in an adjacent lane.
- The destination lane cannot already contain another Threat.
- A collision occurs if a Response occupies the destination.

DESTROY:
- Removes a Response card ahead of the selected Threat in the same lane.
- Does not move the Threat.

Using a Special card consumes an action, and the Special card is discarded after use.

#### Combat

Threatline does not contain traditional physical combat. Conflict is represented through interactions between Threat and Response cards.

A collision occurs when a Threat and Response occupy the same board position.

Matching combinations are:
- FIRE and WATER
- BREACH and REINFORCE
- JAM and REPAIR

**Successful Collision:**
- Both cards are discarded.
- The collision counts as a successful defense.
- The Attacker receives one additional action during the round.
- The Defender skips their next action.

**Mismatched Collision:**
- The Response card is discarded.
- The Threat remains in play.
- The Threat can continue advancing during a later action.

Collisions can occur when moving Threats, moving Responses, using JUMP or SLIDE, or placing a Response directly onto a Threat in DEFEND.

A successful attack occurs when a Threat reaches the Protected Area.

Threats that successfully reach the Protected Area remain there until the game ends.

#### Economy

Threatline does not use currency, purchasing, or an in-game economic system.

Its resource management revolves around cards, deck availability, discard piles, hand limits, and the number of actions available to each player.

Players must decide when to use their cards, when to draw replacements, and how to manage their available resources.

#### Screen Flow

Threatline uses one primary gameplay scene.

**Game Board:**
- Displays the three lanes and Protected Area.
- Displays both players' hands.
- Contains the turn indicator and turn counter.
- Displays the successful attack counter.
- Provides buttons for drawing cards and ending turns.
- Displays game messages and card interactions.

**Help Panel:**
- Displays the game objective.
- Explains the turn structure.
- Shows matching card combinations.
- Explains Special card abilities.
- Lists Attacker and Defender rules.
- Explains collision mechanics.

**Restart Confirmation Panel:**
- Appears when the Restart button is selected.
- Allows the player to confirm or cancel restarting the match.

The game does not use separate title screens, campaign menus, or level-selection screens in its current implementation.

### Game Options

The current version provides the following options:

- View the Help screen.
- Close the Help screen and return to gameplay.
- Restart the current match.
- Cancel a restart request.

The game does not currently include difficulty settings, sound settings, or alternative gameplay modes.

### Replay and Savings

Threatline supports replaying matches through its Restart function.

Restarting:
- Clears cards from the board.
- Clears both players' hands.
- Reinitializes and shuffles the decks.
- Deals three new cards to each player.
- Resets the turn counter and successful attack counter.
- Resets bonus actions and skipped actions.
- Returns the game to the Attacker's first turn.

The current version does not support saving or loading an unfinished match. Each new match starts with a fresh game state.

### Cheats and Easter Eggs

The current version does not contain intentional cheats or Easter eggs.

Development and debugging functionality may be used during testing, but it is not part of the normal player experience.

## The Story, Setting, and Character

### Story and Narrative

Threatline does not currently contain a traditional narrative, backstory, or scripted storyline.

The game focuses on an abstract competitive scenario in which one player attempts to breach a protected area while the other attempts to stop them.

The Threat and Response card names provide the thematic identity of the game without requiring individual character stories or cutscenes.

### Game World

#### General Look and Feel of the World

The game takes place on a structured, abstract game board.

The board represents three separate lanes through which Threat cards attempt to advance toward a shared Protected Area.

The visual environment is designed around colored spaces, cards, and informational panels rather than a realistic physical location.

#### Areas

**INCOMING:** The starting position where the Attacker places Threat cards.

**DANGER:** The middle position through which Threat cards advance.

**DEFEND:** The final lane position where the Defender can intercept incoming Threats.

**PROTECTED AREA:** The shared destination beyond the three lanes. Threats that reach this area count as successful attacks.

### Characters

Threatline does not currently feature individual characters, character models, or animated player avatars.

The two players are represented by their gameplay roles:

**Attacker:**
- Responsible for placing and advancing Threat cards.
- Attempts to breach the Protected Area.
- Can use Special cards to bypass or eliminate defensive obstacles.

**Defender:**
- Responsible for placing and moving Response cards.
- Attempts to intercept and eliminate Threat cards.
- Must manage a limited hand of Response cards.

Neither role has a separate character appearance, personality, backstory, or animation system.

## Levels

### Playing Levels

Threatline currently contains one playable game board rather than multiple levels.

Every match uses the same board layout, consisting of three lanes with three positions each and one shared Protected Area.

The board is initialized automatically when the game begins.

Players compete on this board until one of the victory conditions is satisfied.

### Training Level

There is no separate training level or tutorial stage.

Instead, the game includes an in-game Help screen that explains the objective, turn structure, card combinations, Special cards, player restrictions, and collision rules.

Players can access this information at any point during gameplay.

## Interface

### Visual System

Threatline uses a Unity UI-based interface.

The primary game screen includes:

- Three gameplay lanes.
- A shared Protected Area.
- Attacker and Defender hand containers.
- Card displays.
- Matching pairs reference panel.
- Turn indicator.
- Turn counter.
- Successful attack counter.
- Draw Card button.
- End Turn button.
- Game message panel.
- Help button.
- Restart button.

The Help screen uses a scrollable layout to display the rules.

The Restart function uses a confirmation panel to prevent accidental resets.

The game uses a fixed board layout designed for a widescreen display. The Canvas Scaler supports screen scaling.

### Control System

Threatline uses mouse-based controls.

The player interacts with the game by clicking UI elements.

Controls include:

- Click a card in the player's hand to select it.
- Click a valid board space to place or move a card.
- Select a Special card and then select its target or destination.
- Click Draw Card to draw one card.
- Click End Turn to finish the current action.
- Click Help to view the rules.
- Click Close to return to the game.
- Click Restart to open the restart confirmation.
- Confirm or cancel the restart using the corresponding buttons.

No keyboard-based movement system or controller support is currently implemented.

### Audio, Music, Sound Effects

The current version does not include a dedicated music or sound-effect system.

Gameplay feedback is provided primarily through visual messages, card displays, and interface updates.

Audio can be considered a potential addition in a future version.

### Help System

Threatline includes an in-game Help screen accessible through the Help button.

The screen contains information about:

- The main game objective.
- Turn structure.
- Matching Threat and Response combinations.
- Special card abilities.
- Attacker rules.
- Defender rules.
- Collision rules.

The Help screen uses a scrollable layout so players can review the rules without leaving the gameplay scene.

## Artificial Intelligence

### Opponent and Enemy AI

Threatline does not currently include computer-controlled opponents or enemy AI.

The game is designed for two human players sharing the same computer.

Both players make their own strategic decisions during gameplay.

### Non-combat and Friendly Characters

There are no non-combat or friendly AI characters.

### Support AI

Threatline does not require artificial intelligence for its gameplay systems.

Board validation, card interactions, collision detection, and movement restrictions are handled through programmed game logic.

The game uses board-space occupancy checks to determine whether cards can be placed or moved and whether a collision should occur.

## Technical

### Target Hardware

**Target Platform:** Windows PC and Web Browser

**Input Device:** Mouse.

Available as a standalone Windows executable with the required Unity runtime files and game data, as well as a Web build that runs directly in a web browser.
The current version is designed for a widescreen desktop display.

### Development Hardware and Software (including game engine)

**Game Engine:** Unity 6 LTS.

**Rendering Pipeline:** 2D Built-in Render Pipeline.

**Programming Language:** C#.

**Development Environment:** Unity Editor.

The project uses Unity GameObjects, UI elements, scripts, and data structures to implement the board, cards, decks, player hands, turn system, and gameplay rules.

The game is organized into separate scripts responsible for managing gameplay, board interactions, decks, player hands, card displays, and board spaces.

### Network Requirements

Threatline does not require an internet connection or network connection to play.

The game supports local two-player gameplay on one computer.

There is no online multiplayer, matchmaking, account system, or remote server functionality in the current version.

## Game Art

Threatline uses a minimalistic, UI-based visual style.

The primary visual assets consist of:
- Card backgrounds and borders.
- Colored board spaces.
- Text labels and card names.
- Player hand containers.
- Informational panels.
- Buttons and interface elements.

The card visuals use a consistent color system to distinguish Threat, Response, and Special cards.

The board uses colored lane sections to communicate the progression of Threat cards toward the Protected Area.

All visual elements are created using Unity UI components rather than externally illustrated assets.

The overall art direction prioritizes clarity, consistency, and functional gameplay presentation.

The completed version focuses on a clean and readable interface rather than detailed character artwork, environmental assets, or complex animations.
