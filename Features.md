# Features
* Randomized decks following a set of rules to make the games fairer
* Play with 1, 2, or 4 suits
* Ask for a hint if you are stuck
* Undo your last move
* Restart the game with the same deck
* Statistics tracking
* Save an unfinished game for later
* Tweak some aspects of the game to your preferences
### Randomized decks
All decks, be it 1 or 4 suits are generated randomly. Each generation is checked via some rules to assure a more solvable game. However, since they are after all generated randomly, not every game is solvable! 1 suit games are almost always solvable, and 2 suit games are solvable about 75%. (I don't play 4 suits so I have no idea about that).
### Suits
You can play games that include 1 suit with spades, 2 suits with spades, and hearts
### Hint
If you are stuck, you press the hint button. This will show you an outline of cards that you can pick up and a suggested place to put them down.
### Undo
In case you made a bad move or you evaluated that you should have taken a different path, you can undo your move by pressing the undo button
### Restart
You can restart the game by pressing the restart button, this will return you to a state the game was at the start. This action is not being counted as a new game and no cards will be changed. Think of it as an "undo all" button
### Statistics
The game tracks some statistics that be viewed from the main menu. They do not have any gameplay effect.
### Save and Load
If you have not finished your game and wish to continue, you can close the window or return to the main menu if you wish. The progress of the game is saved throughout the duration of a game. To load a game press the Load game button in the main menu
### Settings
You can tweak some aspects of the game (mainly visual) in the settings window, scroll down for a full explanation

# UI Explanation
### Main menu
The main menu is divided into two main parts (1, control) and (2, information). Refer to the image below to see these parts. Each button on the control part has its own function:
* Play with 1 suit - starts a game with one suit of cards
* Play with 2 suits - starts a game with two suits of cards
* Play with 4 suits - starts a game with four suits of cards
* Load Game - loads a game from an autosave file
* How to play - shows a how-to-play section in the information part (default)
* Statistics - shows statistics in the information part
The information part is used solely to display the aforementioned information. Since there is quite a bit of it, you can scroll down and up the text.

![](https://i.imgur.com/N2CA3Ee.jpeg)

### Game UI
In-game, there are 4 main parts of the screen (again, refer to the image below):
* 1 - The main playing area. This is the part where you spend most of your time playing the game by moving the cards. To move a card (or cards) click on the top-most one you want to move. After that, click on a different column where you want to place them (for further explanation, visit eighter [How to play](https://github.com/CrusaderSVK287/Spider-Solitaire/wiki/How-to-play) page or an in-game how to play section)
* 2 - If you want to add a row of cards, you can click on the pile of uncovered cards, and a new row will be dealt
* 3 - This is the area where assembled suits will be placed
* 4 - Buttons section for various purposes:
  - Home button to return to the main menu
  - Restart button to restart the game
  - Undo button to undo your last move
  - Hint button to show a hint

![](https://i.imgur.com/j6YkRYT.jpeg)

# Settings
Currently, there are 5 settings you can change:
* Card size - Is a scale factor at which the cards will be rendered
* Card spacing - Determines how far apart will the cards be (increase if you play with 4 suits)
* Play animations - Determines whether or not to play animations, if disabled, animations will be instant
* Hint mode - see below for an explanation
* Language - changed the language of the application

![](https://i.imgur.com/l7dmXaQ.png)

Note: this is an old picture from version 0.1.0, therefore some settings are not present (Language for example). Unless something drastic changes, there is no need to update the picture

### Hint mode
Hint mode is a special feature that determines how accessible hints are in the game.
You can allow hints, forbid hints and restrict them.
When you allow hints, you can use as many as you wish to use. By forbidding them, they will not be available to you no matter what.
The restricted mode gives you a "hint pool". You can take hints as long as you have at least 1 remaining. You start with 3 hints and get 1 additional hint for every suit you assemble.

### Other
The reset statistics button resets all statistics to 0. The default settings button sets all settings to default (but doesn't apply them).
In order to apply the settings, press the Apply button. If you are in-game, reload it for changes to take effect (go to main menu and load).