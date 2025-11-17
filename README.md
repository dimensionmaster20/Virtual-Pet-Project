Project explanation:
This project is an interactive virtual pet interface with various features.
The game is ran by going into visual studio code, going to the top left corner and pressing file, pressing open folder, navigating to the pet game folder, selecting it, and then opening it.
The main screen features a sprite in the center which changes based on the values of the bars at the top of the screen.
There are four buttons that can be used to change the values of the bars (Pet, Feed, Clean, and Play).
Pet affects happiness, feed affects fullness and slightly affects happiness, clean affects cleanliness and slightly affects happiness, and play affects happiness through a minigame.
The minigame that plays when the play button is pressed is one where the player must move the pet around the bottom of the screen to catch five balls within a short time frame.
If the player is successful, the pet's happiness will increase by 20%. If they fail it will decrease by 10%.
There is a decay rate implemented within the game that causes each stat to go down by 1% every five seconds.
The game saves the current bar stats upon closing which will be reloaded upon reopening the game.

modules and libraries used:
pygame,
random,
sys,
json

Third party documentation:
Pygame: https://www.pygame.org/docs,
JSON: https://docs.python.org/3/library/json.html,
Sys: https://docs.python.org/3/library/sys.html,
Random: https://www.w3schools.com/python/module_random.asp
