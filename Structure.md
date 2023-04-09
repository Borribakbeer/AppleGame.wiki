### Gameloop

The game is started in the [main.py](../tree/master/Data/__main__.py "main program") file. 

That creates an instance of AppleGame in [game.py](../tree/master/Data/game.py "game class")
The AppleGame sets up the different game states and starts the gamecontroller

Finally the main game loop gets called in in the GameController class of [GameStates.py](../tree/master/Data/GameStates.py "game state machine")

The game loop calls upon the different game states (for example "Main Menu" or "Game"