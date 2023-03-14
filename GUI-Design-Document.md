## Index

* [GUI Design Document](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#gui-design-document)
  * [Flow Diagrams](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#flow-diagrams)
* [User Interface](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#user-interface)
  * [Title Menu](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#title-menu)
  * [Settings Menu](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#settings-menu)
  * [Combat UI](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#combat-ui)
  * [Main Menu](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#main-menu)
  * [Inventory Menu](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#inventory-menu)
  * [Equipment Menu](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/GUI-Design-Document#equipment-menu)


## GUI Design Document

### Flow Diagrams

As for the menus design, we have chosen to make them similar to other games:

![Main menu flow diagram.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/Main%20menu%20flow%20diagram.png)

The main menu, just as the majority of videogames, will appear right after the team logo and will have all the basic main menu options: 

#### Start a game: This option start a brand new game, this is the only option available to start playing the game if there is no available saves files to start/load a game.

#### Load game: Load a game save file and start playing from a previously saved game state.

#### Options: With this option the player can adjust many different game variables, such as the music, the sounds, check the binding keys and change them etc.
#### A ‘‘Back’’ button is included to go back to the main part of the main menu.

#### Credits: Selecting this option will show the player all of the team members that have participated in the creation of the videogame.

#### Quit: Leave the game and go back to your computer desktop.

As for the pause menu, it will pop out with a binded key and will include some features from the main menu, like the options button. Furthermore, it will also give you the option of going back to the main menu or going straight back to the desktop.
![Pause menu flow diagram.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/Pause%20menu%20flow%20diagram.png)

## User Interface


### Title Menu

Title menu counts with 6 buttons, one of them links to our github web and another one exits the game. With the New Game button you can start the game, and  create a save. After that, with the Continue button you can restart your save when you left.
Finally, there are two buttons to Settings and Credits, which lead to 2 different screens. The credits screen will show the developers of the game.

![title_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/title_menu.png)


### Settings Menu

In this screen you can configure the basic options of the game, the game’s volume (music and SFX), toggle Vsync and Fullscreen, and view the game’s controls. At last, a Back button to return to the title screen. 

![settings_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/settings_menu.png)


### Pause Menu

This menu is accessed by pressing the ESC key in game and will show similar options to the Title Menu. First, the option to resume the game, then the Settings buttons to change the option in game, and last, the button to return to the title screen and the button to exit the game.

![pause_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/pause_menu.png)


### Combat UI

When you enter combat, this screen will be displayed. On the left will be the player’s party (green squares) and on the right, the enemies you have to beat (red squares). Under the enemies’ health bar will appear their weakness, so you can know which character will do more damage. 

On the top center of the screen will appear the order of action of every character on the field and the turn limits of the fight. On the button of the screen will show the status of your party members, such as health and mana.

Finally, the action menu will be displayed below the party's sprites. You can defend, that reduces the damage taken of self, or run away from the fight if you are not encountering a boss.
![combat_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/combat_menu.png)

Attack action will display the menu of the characters abilities and the mana cost of each of them. 
![combat_habilities_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/combat_habilities_menu.png)

Inventory action will display the menu of all your items that can be used in the fight and how many of each you have.

![combat_inventory_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/combat_inventory_menu.png)





### Main Menu

This menu is displayed when the player presses a binded key to access it in-game. It’s like some sort of character menu, in which the player can check the current active quests, the inventory and all of the equipment that each of the characters currently have on them. Last but not least, the map can also be checked from this menu.

Also, on the right part of the screen, we can see all of the current characters that the player possesses, their name, health points and mana points.

![main_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/main_menu.png)

### Quest Menu 

In this menu to which you can access from the main menu or ‘‘character menu’’, as previously mentioned, we can see all of the current active quests that the player has. Furthermore, each quest displays its own description in other to help the player know what he has to do to complete that quest.

![quest_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/quest_menu.png)


### Inventory Menu

This menu shows the player all of the items he possesses and the amount of them to the right of the item names. 

In order to make the inventory navigation much easier for the player, we decided to add a filter, in which we can see that it contains a ‘‘All’’ filter so that everything is shown. Next, we have a sword icon, which is a filter that shows weapons only. Then a armor plate, a filter that shows armor-only items. Next we have the consumables filter, which shows all the possessed consumables. Lastly we have the quest items filter that allows us to see all the necessary items for quests-only.

![inventory_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/inventory_menu.png)

### Equipment Menu

The equipment menu allows the player to select between characters and check/change their equipment. It also includes all of their attributes, current stats state, name and level.

![equipment_menu.png](https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GUI/equipment_menu.png)
