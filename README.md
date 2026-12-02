# Feudal

Welcome to **Feudal**! Feudal is a **two-player, turn-based psychological strategy board game** set in a world inspired by feudal Japan. Each player commands six pieces with hidden roles, using tactical movement, special abilities, deduction, and deception to outmaneuver their opponent and achieve victory through multiple paths.

**Rules version:** v1.1.6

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
- [Controls](#controls)
- [Board editor](#board-editor)

## **Getting started**

### **System Requirements**
- macOS (Apple Silicon) or Windows (x64)
- Java 17 or newer (Java 21 recommended)
- Internet connection for online multiplayer and updates

### **Installation**

Download the appropriate ZIP from the [latest release](https://github.com/prince-zheng/Feudal/releases/latest):

| Platform | Download |
| --- | --- |
| **macOS (Apple Silicon)** | `Feudal-macos-arm64.zip` |
| **Windows (64-bit Intel/AMD)** | `Feudal-windows-x64.zip` |

Extract the entire ZIP into a writable folder and launch Feudal from that folder. Keep the application, installation marker, and accompanying data and libraries together. A compatible Java runtime is required.

Feudal checks for updates automatically. You can also select **Check for Updates** in Settings or click the version number on the main menu to check for updates and view release notes.

### **User data**

Settings, custom boards, saved replays, and reconnection credentials are stored separately from the installation.

| Platform | User data folder |
| --- | --- |
| **macOS** | `~/Library/Application Support/Feudal/` |
| **Windows** | `%APPDATA%\Feudal\` |

Custom boards and saved replays are stored in the `Boards` and `Replays` folders, respectively. Existing user data is migrated automatically when updating from older releases. User data is preserved when updating or reinstalling Feudal.

### **Playing a match**

| Mode | Instructions |
| --- | --- |
| **Host** | Select a battlefield and port, then start hosting. Share your reachable IP address and port with the other player. |
| **Join** | Enter the host's IP address and port, then connect. |
| **Local** | Select a battlefield and start a two-player match on the same device. No network connection is needed. |

The default port is `21826`. Online players must use the same release and be able to reach each other over a trusted network, such as a shared local network or a private virtual network. The host must keep Feudal running throughout the match.

In Local mode, the current player's view remains visible after their turn. Select **Pass View** or press **Space** or **Enter** to hide the board. The next player selects **Continue** or presses either key again to see their own perspective. Passing the view does not pass the turn.

## **Game setup**

The two factions are **Shinto** and **Buddhist**. Shinto moves first.

Each faction has six pieces: Fox, Koi, Dragon, Phoenix, Crane, and Deer. Each piece is randomly assigned one of the six roles, with **exactly one of every role per faction**. The identity of a piece does not determine its role. Each Ninja is also randomly assigned a specialization, and the two opposing Ninjas cannot have the same special role.

You can see your own pieces' roles and abilities, but your opponent's roles remain hidden until revealed. **Revealed pieces remain revealed**, even if captured or reinforced.

Players alternate turns, taking one legal action at a time by moving, killing, frisking, reinforcing, or summoning. *There is no voluntary turn pass.*

## **Boards and movement**

A board consists of tiles joined by connections. Two tiles that appear next to each other are not necessarily connected.

| Tile | Appearance | Function |
| --- | --- | --- |
| **Field** | White | N/A |
| **Base** | Black | Starting position and friendly reinforcement destination. |
| **Castle** | Black with crown | Starting position, friendly reinforcement destination, and enemy infiltration target. |
| **Castle Wall** | Black with striped crown | A protected castle tile that prevents enemy entry and actions. |
| **Portal** | Black and white swirl | Permits movement to any other portal without movement cost. |

| Connection | Appearance | Direct | Function |
| --- | --- | --- | --- |
| **Path** | Solid | Yes | N/A |
| **Trench** | Dashed | No | N/A |

- Moving across a connection costs one movement point.
- Pieces are considered **directly adjacent** if there is a direct connection between the tiles they occupy.
- Pieces normally cannot move through occupied tiles.
- Pieces starting on a Castle or Castle Wall *at the very beginning of the game* have a default movement of 1-2 tiles, regardless of role.
- The same complete game state may occur **at most three times**. An action that would produce a fourth occurrence is illegal.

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
| **Tengu** | Move through occupied tiles and ignore Castle Walls. |

**Only one spirit** can be active across the entire battlefield at a time. When its host is killed, the spirit disappears.

To summon, select the piece that will be possessed, *right-click* the Shogun, and choose one of the spirits.

### **Danger**

A Shogun is **in danger** if there is an enemy piece directly adjacent to it. The enemy's role and ability to attack do not matter. A Shogun **cannot reinforce or summon spirits** while it is in danger.

## **Castle Infiltration**

Entering an enemy Castle reveals the infiltrating piece and grants a role-specific bonus ability. Pieces possessed by Tengu may also infiltrate enemy Castle Walls.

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
| **Conquer** | Your Ninja enters an enemy Castle |
| **Costly** | Your Daimyo is killed |
| **Court** | Reveal five enemy pieces, including killed pieces |
| **Confine** | The opponent does not have any legal moves or actions |
| **Concede** | The opponent voluntarily concedes |
| **Clocked** | The opponent runs out of time |

**There are no draws.** If both factions satisfy a win condition simultaneously, Buddhist wins.

## **Match rules**

- **Undo:** Both players must agree to reverse the most recent gameplay action. A declined Undo cannot be requested again by the same player until another gameplay action occurs.
- **Concede:** Either player may concede without the opponent's approval. Concession ends the match and cannot be undone.
- **Rematch:** After a match ends, both players can agree to play again on the same battlefield. Factions are swapped, and roles are randomized again.
- **Reveal Pieces:** After a match ends, both players can agree to reveal all pieces throughout the entire replay history. A declined request cannot be requested again by the same player. Undo is no longer available once all pieces are revealed.

### **Turn time limit**

In Host or Local mode, select a turn time limit of 10 seconds, 20 seconds, 30 seconds, 1 minute, 2 minutes, a custom time limit (up to 59:59), or Unlimited (default). The custom time limit is 5 minutes if left blank. The timer resets at the start of each turn. A player must complete their action before time runs out.

The timer continues while viewing menus or replays. In Local mode, the next player's timer starts when they select **Continue**. An accepted Undo restores the previous turn's remaining time.

### **Disconnects**

**Online matches pause if a player disconnects.** The disconnected player can automatically reconnect while the original host remains running. Rejoining manually using the same host address and port can also restore a reserved seat when the original local credentials are retained. Closing the host ends the match. Leaving a completed match requires confirmation.

### **Replay**

**Replay** lets players review previous states from their own perspective without changing the game. It does not reveal previously hidden enemy information unless both players agree to reveal all pieces after the match ends.

Select **Save Replay** after a match ends to save the replay as a *Personal Replay*, or a *Public Replay* if all pieces have been revealed. Saved replays can be played, renamed, or deleted from the replay menu. Use the timeline or playback controls to browse the replay manually or automatically.

### **Notes**

*Right-click* an enemy piece to open its notes. Multiple suspected roles can be selected, and clicking a selected role deselects it. The suspected roles replace **Hidden** when hovering over the piece (e.g. *Samurai/Ashigaru/Ninja?*). Once the piece is revealed, its actual role is shown instead.

Additional notes can be written in the same panel. Drag the heading to move the panel or drag its bottom-right corner to resize it.

Notes are **private** and can be edited during either player's turn without affecting gameplay. Notes are retained after Undo or reconnection but are cleared when starting a rematch or leaving the match.

### **Indicators**

**Legal-action indicators** are red dots. The **last-action indicators** are boxes, which are black for movement, red for killing, blue for frisking, green for reinforcement, and purple for possession.

## **Controls**

| Control | Function |
| --- | --- |
| Hover over a piece | View its known role and abilities. |
| Left-click a friendly piece | Select or deselect it. |
| Click a destination or drag a piece onto it | Move, kill, frisk, or reinforce. |
| Right-click a friendly Castle with the Shogun selected | Restore Castle Walls. |
| Right-click the Shogun with an eligible piece selected | Open spirit menu. |
| Right-click an enemy piece | Open its notes. |
| Click an unrevealed enemy after Daimyo infiltration | Reveal that piece. |
| Left / Right arrows | Browse replay history. |
| Replay timeline and playback controls | Browse replay history or toggle autoplay. |
| Live or click outside the replay controls | Return to the live board during a match. |
| Back | Return to the replay menu when viewing a saved replay. |
| Space | Toggle autoplay in online or saved replays. |
| Space / Enter | Pass View or Continue in Local mode. |
| T | Open or toggle chat in online mode, when not typing. |
| Replay icon | Open the replay menu. |
| Rulebook icon | Open the in-game Rulebook. |
| Ctrl / Cmd + F | Search the Rulebook while it is open. |
| Enter / Shift + Enter | Find the next or previous match in the Rulebook. |
| Esc | Close the active menu, return from replay, or request to concede or leave the match. |

## **Board editor**

Create custom boards by selecting **Editor** on the main menu.

A valid board must have:

- A nonempty title and dimensions between 1 and 15 tiles on each axis.
- Exactly four Bases and two Castle or Castle Wall tiles on each faction's side.
- Every existing tile connected to the rest of the battlefield through paths or trenches. *Portal jumps alone do not satisfy this requirement.*

| Control | Function |
| --- | --- |
| Click or drag with a tile tool | Place tile. |
| Click two tiles with Path or Trench selected | Toggle their connection. |
| Drag with Path or Trench selected | Connect consecutive tiles along the stroke. |
| Right-click or right-drag | Erase tiles and their connections without changing tools. |
| Click the selected tool again | Deselects tool, left-click or drag now erases. |
| Left / Right arrows | Cycle through tools, including no selection. |
| Ctrl / Cmd + Z | Undo. |
| Ctrl / Cmd + Y or Ctrl / Cmd + Shift + Z | Redo. |
| Enter | Validate the battlefield. |
| Esc | Cancel an unfinished connection or leave the editor. |

**Protected boards cannot be overwritten or deleted**, but can be opened and saved under a new name using **Save As**. Select a saved custom board in Host or Local mode to play on it.
