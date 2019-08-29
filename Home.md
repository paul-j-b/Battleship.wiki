# TETRISship!
![a bunch of tetris pieces menacing a small child](https://raw.githubusercontent.com/paul-j-b/Battleship/master/child.jpg)

## Team
### Team Designation
s2-2019-05-06

### Team Members
* Paul Broersen - 102671673
* Amelia Chin - 102453648
* Nicholas Hasan - 102254579
* Cameron Anderson - 101098802

## Gameplay Overview
TetrisShip is a battleship game on Windows that uses Tetris blocks in place of ships. The game is designed for 2 players and each player needs to place their 7 “battleships” on a 10x10 grid. Each ship is in the shape of one of the 7 tetris pieces and takes up 4 cells of the grid. The other player must not be watching this step and once complete, this player then places their own ships while the first player looks away. Once the ships are all placed, the players take turns selecting one grid cell at a time trying to “hit” the opponent’s ships. If a player "sinks" an enemy ship by hitting all the grid cells that the ship occupies, the opponent must declare that a ship has been sunk. Once one of the players has sunk all the opponents ships, that player wins and the game is over.

## Game Screens and Flow
![](https://i.imgur.com/USzEK7O.png)
![](https://github.com/paul-j-b/Battleship/blob/0672aa0f70dcaffd27d65b22b5d3b1de065b2d26/1.png)
![](https://github.com/paul-j-b/Battleship/blob/master/game%20plan.png)

## User Interface
Once started, the program displays a splash screen before transitioning to the Main Menu. This menu has 3 choices, “Start Game”, “Options” and “Quit”.  Choosing “Quit” exits the program immediately, while choosing “Start Game" transitions to the game screen and prompts Player 1 to arrange their ships. 

Once the player has arranged their ships they have to press the confirm button on the place your ships screen they will wait for player 2 to place their ships as well, after which the game will start. 

The gameplay screen is quite simple for the interface. There is a grid as the main display on the left. Players on their turn will click with the left mouse button on one individual square, which will then indicate a hit with an x icon or miss with an o icon. 

On the right hand side of the screen there is a display of game information, showing which player’s turn it is, and which ships have been sunk completely for each player. 


## Gameplay
Gameplay loop goes like this:

#### **PLACEMENT PHASE**

* Player One places seven pieces
  * Player One confirms placement
  * Screen changes to an intermediary blank grid
  * Player One switches seats with Player Two
* Player Two places seven pieces
  * Player Two confirms placement
  * Screen changes to an intermediary blank grid
  * Player Two switches seats with Player One
* Player one confirms they are sitting down

#### **BATTLE PHASE**

* Screen changes to display Player One's shots
* Player One chooses one square
  * The game confirms a hit with a X or a miss with a O
* Screen changes to intermediary blank grid
* Player Two switches seats with Player One and confirms their turn
* Screen changes to display Player One's shots
* Player Two chooses one square
  * The game confirms a hit with a X or a miss with a O
* Screen changes to intermediary blank grid
* Player One switches seats with Player Two and confirms turn
* Repeat BATTLE PHASE

A hit is defined as when a player picks a square that is occupied by the other player's battleship/piece. One hit is added to the player's score. When all of the squares that make up a single battleship is hit, the battleship is considered "sunk". 

* When a player successfully "sinks" all of their opponent's battleship pieces, the game switches to the victory screen showing all of the pieces that both players have sunk.
* The game is over and the user is prompted to either quit the game or begin a new game.



## Assets
![tetris pieces, the original 7](https://raw.githubusercontent.com/paul-j-b/Battleship/master/tetris.jpg)
Pieces for the game

[![youtube thumbnail for tetris 99 main theme](https://raw.githubusercontent.com/paul-j-b/Battleship/master/tetris99.png)](https://www.youtube.com/watch?v=63hoSNvS6Z4)
Music for the game




