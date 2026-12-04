# Feudal

Welcome to **Feudal**! Feudal is a **two-player, turn-based psychological strategy board game** set in a world inspired by feudal Japan. Each player commands six pieces with hidden roles, using tactical movement, special abilities, deduction, and deception to outmaneuver their opponent and achieve victory through multiple paths.

**Rules version:** v1.3.0

[Download Feudal](https://github.com/prince-zheng/Feudal/releases/latest)

## **Contents**

- [Getting started](#getting-started)
- [Game setup](#game-setup)
- [Boards and movement](#boards-and-movement)
- [Roles](#roles)
- [Specialization](#specialization)
- [Killing and frisking](#killing-and-frisking)
- [Reinforcing and summoning](#reinforcing-and-summoning)
- [Castle infiltration](#castle-infiltration)
- [Win conditions](#win-conditions)
- [Match rules](#match-rules)
- [Statistics](#statistics)
- [Controls](#controls)
- [Board editor](#board-editor)

## **Getting started**

### **System Requirements**
- macOS (Apple Silicon or Intel 64-bit) or Windows (x64)
- Java 17 or newer (Java 21 recommended) if using an external Java runtime
- Internet connection for Public and Private lobbies and updates

### **Installation**

Download the appropriate ZIP from the [releases page](https://github.com/prince-zheng/Feudal/releases):

| Platform | Download |
| --- | --- |
| **macOS (Apple Silicon)** | `Feudal-macos-arm64.zip` |
| **macOS (Intel 64-bit)** | `Feudal-macos-x64.zip` |
| **Windows (64-bit Intel/AMD)** | `Feudal-windows-x64.zip` |

Extract the entire ZIP into a writable folder and launch Feudal. On macOS, `Feudal.app` is self-contained and can be moved out of the Feudal folder, including into Applications. On Windows, keep the application, installation marker, and accompanying data and libraries together. A compatible Java runtime is included in the packaged downloads.

Feudal checks for updates automatically. Enable **Include prerelease updates** in Settings to receive alpha, preview, beta, and release candidate builds as well as stable releases. Disabling it does not downgrade an installed prerelease. You can also select **Check for Updates** in Settings or click the version number on the main menu to check for updates and view release notes. Updates may include required intermediate versions or special editions. Legacy macOS installations may require a manual installation of the latest release to support future automatic updates. Automatic updates require a writable installation; on macOS, move the application to its intended location in Finder if macOS launches it from a temporary location.

### **User data**

Settings, custom boards, saved replays, statistics, player identities, and reconnection credentials are stored separately from the installation.

| Platform | User data folder |
| --- | --- |
| **macOS** | `~/Library/Application Support/Feudal/` |
| **Windows** | `%APPDATA%\Feudal\` |

Custom boards and saved replays are stored in the `Boards` and `Replays` folders, respectively. Existing user data is migrated automatically when updating from older releases. User data is preserved when updating or reinstalling Feudal.

### **Playing a match**

In the **Host** tab, select a lobby type, board, and turn time limit, then start hosting.

| Lobby type | Instructions |
| --- | --- |
| **Public** | Create a lobby listed in Public Rooms. Other players can join from the list or enter its four-letter room code. |
| **Private** | Create an unlisted lobby and share its four-letter room code with the other player. The host must approve join requests. |
| **Direct IP** | Share your reachable IP address with the other player. |
| **Local** | Start a two-player match on the same device. No network connection is needed. |

In the **Join** tab, enter a room code, IP address, or hostname, then select **Join**. You can also select an available lobby from **Public Rooms** or select **Join Random Game** to join a random available public lobby. Room codes are not case-sensitive.

Public and Private lobbies use a Cloudflare-hosted relay and do not require port forwarding or a private virtual network. Direct IP uses port `21826` and requires both players to be able to reach each other over a trusted network, such as a shared local network or a private virtual network. Online players must use the same version, build, and network protocol. Special editions of the same version and build can play together if they use the same network protocol. The host must keep Feudal running throughout the match.

Enter a **Display Name** of up to 24 characters in the Host or Join tab. Names may contain letters, numbers, spaces, underscores, and hyphens. Names do not have to be unique, and no account is needed. If left blank, the name defaults to Guest. The display name is ignored in Local mode.

In Local mode, the current player's view remains visible after their turn. Select **Pass View** or press **Space** or **Enter** to hide the board. The next player selects **Continue** or presses either key again to see their own perspective. Passing the view does not pass the turn.

## **Game setup**

The two factions are **Shinto** and **Buddhist**. Shinto moves first. In online matches, factions are randomly assigned once both players are connected.

Each faction has six pieces: Fox, Koi, Dragon, Phoenix, Crane, and Deer. Each piece is randomly assigned one of the six roles, with **exactly one of every role per faction**. The identity of a piece does not determine its role. Each Ninja is also randomly assigned a specialization, and the two opposing Ninjas cannot have the same special role.

You can see your own pieces' roles and abilities, but your opponent's roles remain hidden until revealed. **Revealed pieces remain revealed**, even if captured or reinforced.

Players alternate turns, taking one legal action at a time by moving, killing, frisking, reinforcing, or summoning. *There is no voluntary turn pass.*

## **Boards and movement**

A board consists of tiles joined by connections. Two tiles that appear next to each other are not necessarily connected.

| Tile | Appearance | Function |
| --- | --- | --- |
| **Field** | White | N/A |
| **Base** | Black | Starting position and friendly reinforcement destination |
| **Castle** | Black with crown | Starting position, friendly reinforcement destination, and enemy infiltration target |
| **Castle Wall** | Black with striped crown | A protected castle tile that normally prevents enemy entry and actions |
| **Portal** | Black and white swirl | Permits movement to any other portal without movement cost |
| **Wind Shrine (+)** | Shrine ring with plus sign | Increases the wind level by one while activated |
| **Wind Shrine (-)** | Shrine ring with minus sign | Decreases the wind level by one while activated |
| **Water Shrine** | Shrine ring with anchor | Permits entry onto Water |
| **Water** | Circular breaking wave | Aquatic terrain |

| Connection | Appearance | Direct | Function |
| --- | --- | --- | --- |
| **Path** | Solid | Yes | N/A |
| **Trench** | Dashed | No | Permits movement through enemy Castle Walls |
| **Wind Path** | Wavy | Yes (directional) | Movement depends on the wind level |

- Moving across a connection costs one movement point, except when crossing a Wind Path during Turbo Winds without Tengu possession or when Kappa moves between Water tiles.
- Pieces are considered **directly adjacent** if there is a direct connection between the tiles they occupy. Adjacency through Wind Paths depends on their currently permitted directions.
- Pieces normally cannot move through occupied tiles.
- Pieces can enter enemy Castle Walls through Trenches without destroying the walls.
- Pieces starting on a Castle or Castle Wall *at the very beginning of the game* have a default movement of 1-2 tiles, regardless of role.
- The same complete game state may occur **at most three times**. An action that would produce a fourth occurrence is illegal.

### **Official boards**

| Board | Dimensions | Features |
| --- | --- | --- |
| **Hachiman Battlefield** | 6 × 10 | Castle Walls and Portals |
| **Fujin Valley** | 8 × 10 | Portals, Wind Paths, and Wind Shrines |
| **Ryujin Islands** | 8 × 11 | Water, Water Shrines, and Wind Paths |

### **Water**

Pieces may enter Water only from a Water Shrine or another Water tile and may leave Water through any otherwise legal connection. Each faction has one ship, so at most one ordinary piece may occupy or traverse Water at a time. Tengu ignores Water entry and ship restrictions. Kappa ignores the ship limit but must use a Water Shrine to enter from land. Kills that require entry onto Water follow these same restrictions. Frisking and Shogun danger follow the usual direct-connection rules, except that ordinary land cannot interact in either way toward Water unless the acting piece is possessed by Tengu. Frisking and danger toward Water also require ship availability, subject to the Tengu and Kappa exemptions.

### **Wind level**

The wind level is shared by both factions and starts at 1. It increases by one for each activated Wind Shrine (+) and decreases by one for each activated Wind Shrine (-).

| Wind level | Name | Wind Path appearance | Movement |
| --- | --- | --- | --- |
| -1 | Reversed Winds | Reversed arrowhead | Against the original direction |
| 0 | Gentle Winds | Arrowheads on both ends | In either direction |
| 1 | Active Winds | Single arrowhead | In the original direction |
| 2 | Turbo Winds | Double arrowhead | In the original direction without movement cost |
| 3 | Overbearing Winds | No arrowheads | No movement across Wind Paths |

Positive and negative Wind Shrines can only be activated when they are occupied by a piece that started on a Castle or Castle Wall *at the very beginning of the game*. The tile's effect ends when the piece moves away or is captured. Passing through a tile does not activate it. Movement uses the wind level at the start of the action, and the wind level is updated after the action is completed. All other pieces treat these tiles as Fields.

Wind Paths cannot connect orthogonally adjacent tiles. Pieces possessed by Tengu treat Wind Paths as normal Paths, regardless of the wind level.

## **Roles**

| Role | Default movement | Default ability |
| --- | --- | --- |
| **Shogun** | 1 | Reinforce and summon |
| **Daimyo** | 1-2 | N/A |
| **Samurai** | 1-2 | Kill |
| **Ashigaru** | 1 | Kill |
| **Ninja** | 1 | Specialize |
| **Ronin** | 1 | Frisk |

## **Specialization**

| Special Role | Ability |
| --- | --- |
| **Swordsman** | Kill once |
| **Thief** | Frisk once |
| **Elite** | Move 1-2 tiles per turn |
| **Vengeant** | If killed, then the killer is also killed |

Reinforcing a Ninja **does not replenish** a spent one-use ability.

### **Last stand**

If a faction's Shogun, Ashigaru, Samurai, and Ronin are all killed, the Ninja **permanently gains the ability to kill**.

- Swordsman and Thief lose their specialties and receive the killing ability instead.
- Elite and Vengeant keep their specialties in addition to their new killing ability.

## **Killing and frisking**

### **Killing**

A piece with the ability to kill can kill an enemy piece directly adjacent to it. The killer moves to the killed piece's position, and the killed piece is removed from the board. If the killed piece is a Vengeant Ninja, then both pieces are killed instead.

An enemy Castle Wall can also be "killed," which changes all of the enemy's Castle Wall tiles into Castle tiles without moving the killer or killing any piece that may occupy the Castle Wall.

### **Frisking**

A piece with the ability to frisk can frisk an *unrevealed* enemy piece directly adjacent to it. The frisked piece is revealed.

If the frisked piece is a Daimyo, **the Daimyo kills the frisker**. If the frisker is on a tile that the Daimyo can’t move to, the frisker is killed without the Daimyo moving. If a Daimyo infiltrates an enemy Castle when it kills the frisker, it reveals any enemy piece before the start of the Daimyo's faction's next turn.

### **Cooldowns**

Kill and frisk cooldowns are **separate and shared by all pieces of a faction**. Pieces with the corresponding ability can only perform a kill or frisk action when its cooldown is zero.

**Every move or action** reduces the acting faction's cooldowns by 1, down to zero. Killing sets the acting faction's kill cooldown to 2. Frisking sets the acting faction's frisk cooldown to 2, unless it has been disabled.

When a Daimyo kills its frisker, it **bypasses the kill cooldown** but still sets its faction's kill cooldown to 2.

## **Reinforcing and summoning**

### **Reinforcing**

A faction with a living Shogun can restore a killed friendly piece or rebuild its Castle Walls.

- **Reinforce a piece:** Select a captured friendly piece and place it on an empty friendly Base, Castle, or Castle Wall. The restored piece retains its role, specialization, revealed status, and original movement attributes.
- **Reinforce a wall:** Select the Shogun and *right-click* a friendly Castle while the faction's wall is down. All original friendly Castle Wall tiles are restored. Castles that never had a wall do not gain a wall.

Both types of reinforcement have the same cost:

- If the Shogun is *hidden*, it becomes revealed.
- If the Shogun is *already revealed*, it is captured as the cost of reinforcement.

### **Summoning**

A faction may sacrifice its living, *unrevealed* Shogun to summon a spirit that possesses one of its living pieces other than the Shogun or Daimyo. The possessed piece and Shogun are revealed, and the Shogun is killed.

| Spirit | Ability |
| --- | --- |
| **Yokai** | Move 1-3 tiles per turn. |
| **Tengu** | Move through occupied tiles; ignore Castle Wall, Wind Path, and Water functions. |
| **Kappa** | Move between Water tiles without movement cost, occupy Water without a ship, and cannot be killed while on Water. |

**Only one spirit** can be active across the entire battlefield at a time. When its host is killed, the spirit disappears.

To summon, select the piece that will be possessed, *right-click* the Shogun, and choose one of the spirits. Kappa is only available when the Shogun occupies a Water Shrine and the piece being possessed occupies Water. 

### **Danger**

A Shogun is **in danger** if there is an enemy piece directly adjacent to it. For Wind Paths, the permitted direction must lead from the enemy piece toward the Shogun. The enemy's role and ability to attack do not matter. An enemy on ordinary land does not threaten a Shogun on Water unless possessed by Tengu; enemies on Water or Water Shrines can threaten it only if the Water entry and ship availability restrictions permit it. A Shogun **cannot reinforce or summon spirits** while it is in danger.

## **Castle Infiltration**

Entering an enemy Castle reveals the infiltrating piece and grants a role-specific bonus ability. Pieces entering enemy Castle Walls through Trenches or while possessed by Tengu also infiltrate them. Passing through an enemy Castle or Castle Wall without ending the action on it does not grant an infiltration bonus.

| Role | Bonus ability |
| --- | --- |
| **Shogun** | Kill |
| **Daimyo** | Reveals an enemy piece |
| **Samurai** | Reveals the pieces it kills |
| **Ashigaru** | Can move +1 tile per turn |
| **Ninja** | N/A |
| **Ronin** | Disables the faction's frisk cooldown |

If a Daimyo infiltrates an enemy Castle by moving onto it, it reveals an unrevealed enemy piece, *including killed pieces*, at the end of its turn.

**The bonus ability is lost when a piece is killed.** Each piece can only earn its bonus ability once until it is killed, in which case it can infiltrate again.

## **Win conditions**

A faction wins as soon as it satisfies an applicable win condition.

| Victory | Condition |
| --- | --- |
| **Capture** | The enemy Shogun and Ninja are both killed |
| **Conquer** | Your Ninja enters an enemy Castle or Castle Wall |
| **Costly** | Your Daimyo is killed |
| **Court** | Reveal five enemy pieces, including killed pieces |
| **Confine** | The opponent does not have any legal moves or actions |
| **Concede** | The opponent voluntarily concedes |
| **Clock** | The opponent runs out of time |

**There are no draws.** If both factions satisfy a win condition simultaneously, Buddhist wins.

## **Match rules**

- **Undo:** Both players must agree to reverse the most recent gameplay action. A declined Undo cannot be requested again by the same player until another gameplay action occurs.
- **Concede:** Either player may concede without the opponent's approval. Concession ends the match and cannot be undone.
- **Rematch:** After a match ends, both players can agree to play again on the same board. Factions are swapped, and roles are randomized again.
- **Reveal Pieces:** After a match ends, both players can agree to reveal all pieces throughout the entire replay history. A declined request cannot be requested again by the same player. Undo is no longer available once all pieces are revealed.

### **Turn time limit**

In the Host tab, select a turn time limit of 10 seconds, 20 seconds, 30 seconds, 1 minute, 2 minutes, a custom time limit (up to 59:59), or Unlimited (default). The custom time limit is 5 minutes if left blank. The timer resets at the start of each turn. A player must complete their action, including any required revelation, before time runs out.

The timer continues while viewing menus or replays. In Local mode, the next player's timer starts when they select **Continue**. An accepted Undo restores the previous turn's remaining time.

### **Disconnects**

**Online matches pause if a player disconnects.** The disconnected player can automatically reconnect while the original host remains running and the reconnection reservation is valid. Rejoining manually using the same room code or host address can also restore a reserved seat when the original local credentials are retained. Leaving a completed match requires confirmation.

If a player leaves after a match ends, the remaining player returns to the waiting screen after 5 seconds. In Public and Private lobbies, the room code, board, and turn time limit are retained, and the remaining player becomes the host. Public lobbies are listed again in Public Rooms. Private lobbies still require host approval. In Direct IP lobbies, the lobby reopens only if the original host remains. A new match begins with randomly assigned factions once another player joins.

### **Replay**

**Replay** lets players review previous states from their own perspective without changing the game. It does not reveal previously hidden enemy information unless both players agree to reveal all pieces after the match ends.

Select **Save Replay** after a match ends to save the replay as a *Personal Replay*, or a *Public Replay* if all pieces have been revealed. Personal replays are shown in black, and Public replays are shown in red. Saved replays include the display names of both players, or their faction names in Local mode. The default filename follows the format `Shinto vs Buddhist Board Name Personal/Public Date Time`, with the corresponding display names and replay type substituted.

Saved replays can be played, renamed, or deleted from the replay library using the play, pencil, and trash icons, respectively. Click a replay to select it and click it again to view it. Multiple replays can be selected by dragging or holding Shift while clicking. Use the search field to find replays by filename and scroll or drag the scrollbar to browse the library. Use the timeline or playback controls to browse a replay manually or automatically.

### **Chat**

Select **Chat** or press **T** to open chat in an online match. Select **Mute** to stop receiving the opponent's chat messages and **Unmute** to receive them again.

### **Notes**

*Right-click* an enemy piece to open its notes. Multiple suspected roles can be selected, and clicking a selected role deselects it. The suspected roles replace **Hidden** when hovering over the piece (e.g. *Samurai/Ashigaru/Ninja?*). Once the piece is revealed, its actual role is shown instead.

Additional notes can be written in the same panel. Drag the heading to move the panel or drag its bottom-right corner to resize it.

Notes are **private** and can be edited during either player's turn without affecting gameplay. Notes are retained after Undo or reconnection but are cleared when starting a rematch or leaving the match.

### **Indicators**

**Legal-action indicators** are red dots. The **last-action indicators** are boxes, which are black for movement, red for killing, blue for frisking, green for reinforcement, and purple for possession.

In online matches, **ping indicators** appear beside both players’ display names. Hover over an indicator to view the corresponding ping in milliseconds. Hover over your own indicator to also view the response time of your last action.

## **Statistics**

Select **Statistics** on the main menu to view your performance across completed online matches.

| Tab | Contents |
| --- | --- |
| **Overview** | Overall performance, winning streaks, win conditions, and match details |
| **Gameplay** | Actions, factions, and turn time limits |
| **Roles** | Role performance, specializations, and spirits |
| **Boards** | Performance on individual battlefields |
| **Opponents** | Performance against individual opponents |
| **History** | Individual match records |

Statistics are recorded automatically for completed online matches. Local matches and playtests are excluded, and saved replays do not contribute to statistics.

Statistics are stored locally and preserved across updates. Opponents are identified by persistent player identities rather than display names whenever possible.

Select **Clear Statistics** to permanently delete recorded statistics without affecting settings, custom boards, saved replays, or your player identity.

## **Controls**

| Control | Function |
| --- | --- |
| Hover over a piece | View its known role and abilities |
| Left-click a friendly piece | Select or deselect it |
| Click a destination or drag a piece onto it | Move, kill, frisk, or reinforce |
| Right-click a friendly Castle with the Shogun selected | Restore Castle Walls |
| Right-click the Shogun with an eligible piece selected | Open spirit menu |
| Right-click an enemy piece | Open its notes |
| Click an unrevealed enemy after Daimyo infiltration | Reveal that piece |
| Left / Right arrows | Browse replay history |
| Replay timeline and playback controls | Browse replay history or toggle autoplay |
| Live or click outside the replay controls | Return to the live board during a match |
| Back | Return to the replay menu when viewing a saved replay |
| Space | Toggle autoplay in online or saved replays |
| Space / Enter | Pass View or Continue in Local mode |
| T | Open or toggle chat in online mode, when not typing |
| Ctrl / Cmd + F | Search the Rulebook or replay library while it is open |
| Enter / Shift + Enter | Find the next or previous match while searching the Rulebook or replay library |
| Space | View a single selected replay in the replay library |
| Enter | Rename a single selected replay in the replay library when not searching |
| Backspace / Delete | Delete selected replays |
| Ctrl / Cmd + A | Select all replays in the replay library when not searching |
| Esc | Close the active menu, return from replay, or request to concede or leave the match |

## **Board editor**

Create custom boards by selecting **Editor** on the main menu.

A valid board must have:

- A nonempty title and dimensions between 1 and 15 tiles on each axis.
- Exactly four Bases and two Castles or Castle Walls on each faction's side.
- At most two Wind Shrines of each polarity per board.
- No Wind Paths between orthogonally adjacent tiles.
- Every existing tile connected to the rest of the board through paths, trenches, or Wind Paths, ignoring wind direction for validation. *Portal jumps alone do not satisfy this requirement.*

The tools are divided into **Tiles**, **Connections**, and **Selection**. Select is the default tool. Click the selected tool again to return to Select, except the Shrine tool cycles through positive Wind Shrine, negative Wind Shrine, and Water Shrine. Switching between Select and Move preserves the current selection.

Click a cell or drag across a region with Select to select cells, including empty cells. Hold Shift to add or remove individual cells or regions from the selection. With Move, drag from within the selection to move it. If nothing is selected, Move can select a single cell. Moving a selection preserves its connections, while copying a selection preserves the connections between its copied tiles.

Select **Symmetry** to cycle between None, Horizontal, Vertical, Horizontal and Vertical, and Rotational symmetry. Symmetry applies to tile placement, erasing, and connections. Wind Path directions are mirrored accordingly.

Drag a handle on any edge of the board to add or remove rows or columns, then confirm the new dimensions. Tiles and connections outside the new bounds are removed when reducing the board size.

| Control | Function |
| --- | --- |
| Click with a tile tool | Place or replace a tile; clicking a matching tile selects it instead |
| Drag with a tile tool | Fill empty cells; Castle and Castle Wall can also replace each other |
| Click two tiles with Path selected | Toggle a chain of Paths through all existing tiles on the straight line between them |
| Click two tiles with Trench or Wind Path selected | Toggle their connection |
| Drag with Path selected | Connect consecutive tiles along the stroke |
| Drag with Trench or Wind Path selected | Connect the first tile to the last tile (directional for Wind Paths) |
| Right-click or right-drag | Erase tiles and their connections without changing tools |
| Click or drag with Eraser selected | Erase tiles and their connections |
| Click or drag with Select selected | Select a cell or rectangular region |
| Shift-click or Shift-drag with Select or Move selected | Add or remove cells from the selection |
| Drag with Move selected | Move the selection |
| Arrow keys | Move the selection with Select or Move selected |
| Scroll | Cycle through tools within the current category |
| V / M / E | Select / Move / Eraser |
| H | Cycle symmetry modes |
| Ctrl / Cmd + A | Select all existing tiles |
| Ctrl / Cmd + C / X | Copy / Cut the selection |
| Ctrl / Cmd + V | Paste at a single selected cell or choose a destination |
| Backspace / Delete | Delete selected tiles and their connections |
| Ctrl / Cmd + Z | Undo |
| Ctrl / Cmd + Y or Ctrl / Cmd + Shift + Z | Redo |
| Ctrl / Cmd + N | New board |
| Ctrl / Cmd + O | Open board |
| Ctrl / Cmd + S | Save |
| Ctrl / Cmd + Shift + S | Save As |
| Ctrl / Cmd + P | Playtest |
| Enter | Validate the board |
| Esc | Cancel an unfinished operation, clear the selection, or leave the editor |

When saving an untitled board under a new filename, its display title is set to that filename automatically.

Select **Playtest** to start a Local match on the current board without saving it. The board must be valid, and the match uses an unlimited turn time limit. Leaving the playtest returns to the editor with the board and its unsaved changes preserved.

**Official boards are protected and cannot be overwritten or deleted**, but can be opened and saved under a new name using **Save As**. Select a saved custom board in the Host tab to play on it.
