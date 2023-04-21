### Gameloop

The game is started in the [main.py](../tree/master/Data/__main__.py "main program") file. 

That creates an instance of AppleGame in [game.py](../tree/master/Data/game.py "game class")
The AppleGame sets up the different game states and starts the gamecontroller

Finally the main game loop gets called in in the GameController class of [GameStates.py](../tree/master/Data/GameStates.py "game state machine")

The game loop calls upon the different game states (for example "Main Menu" or "Game"


### Components
All abstract components are created in [ParentComponents.py](../tree/master/Data/Utils/ParentComponets.py "main program")

- BaseSprite

     This component draws an image to the screen. It also has added functionality to reset the position of a given "Sprite" (Sprites are images)

- GameObject

     GameObjects derive from BaseSprites and therefore always have an image. GameObjects are the base class all entities should derive from.

- Rigidbody

     The rigid body calculates physics. It works in a worldposition in units while the sprite works in a screen position in pixels

### Tags
Every component can have multiple tags in the set self.tags. Certain tags do certain things:

     "DRAWABLE" - shows the camera it should treat the object as a sprite

     "GROUND" - shows the camera it should treat the object as ground (unsorted an behind sorted sprites)

     "COLLECTION" - shows the camera the object is a collection of sprites
