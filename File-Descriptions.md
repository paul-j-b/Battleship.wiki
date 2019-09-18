## Resources Folder

    1. Animations Folder
        * splash.txt
        - This file describes the animation identifiers for the start up screen
        * startup.txt
        - This file describes how many frames to play the splash animations for when starting the game

    2. Bundles Folder
        FileDialog.txt
        - This file describes some of the sound and image file types used during the game
        splash.txt
        - This file is used to load any resources used on the splash screen

    3. Fonts Folder
        * arial.ttf
        * cour.ttf
        * ffaccess.ttf
        * maven_pro_regular.ttf
        - All of the above files have the sentence "The quick brown fox jumps over the lazy dog. 1234567890" in their respective fonts

    4. Images Folder
        - This folder contains many .png and .jpg image files, used at various points during the game

    5. Panels Folder
        FileDialog.txt
        - This file loads the bitmaps for various panes within the game display.

    6. Sounds Folder
        - This folder contains many .wav files, as well as a .mp3 and a .ogg file, used for various sound requirements during the game.

    7. Files not in separate folders
        highscores.txt
        - This folder contains the current high score data in hexadecimal format. 
        SwinGame.ico
        - The icon image file used for Swin Game.

## TMP Folder
    
    This folder is used to store temporary files used during an individual iteration of the game which do not need to be retained long term for the game to function. 

## SRC Folder

    DeploymentController.vb
    - This file contains the code used to control the period of the game where the players place their ships.

    DiscoveryController.vb
    - This file contains the code used during the main game, where the players are attemtping to sink each other's ships.

    EndingGameController.vb
    - This file contains the code used at the end of the game, used to display the win/lose screens.

    GameController.vb
    - This file contains the code to manage user input, and display the state of the game, such as what screen is currently in use

    GameLogic.vb
    - This file contains the code used to keep the file running on a loop of drawing the game screen in the correct state and handle user input until the program is closed.

    GameResources.vb
    - This file contains the code to load all resources used during the game, such as images and sounds.

    GameState.vb
    - This file contains the code to indicate the game state, in other words, which screen the player is using, or what stage of the game they are up to, such as the battle phase or the deployment phase.

    HighScoreController.vb
    - This file contains the code used to collect, save and display high score data.

    MenuController.vb
    - This file contains the code used to draw the menus, and control the user's interactions with the menus. 

    UtilityFunctions.vb
    - This file contains the code used to draw the game maps and handle mouse interaction

## Other Files
    
    build.sh
    - Compiles the code to be run

    clean.sh
    - Deletes any files that are in the tmp folder, used to store temporary data relevant to a specific iteration of the program. 

    contributors.txt
    - Presumably, the original writers of the code provided, based on this file containing the names of 5 people.

    run.sh
    - Start the game!
 
   
 
  



   
        
