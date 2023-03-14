## Index

* [Game Concept](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#game-concept)
* [Development Requirements](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#development-requirements)
* [Technical Goals](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#technical-goals)
* [Technical Risks](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#technical-risks)
  * [Performance budgets](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#performance-budgets)
* [Structure](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#structure)
  * [Folders organization](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#folders-organization)
  * [Naming rules](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#naming-rules)
* [Levels](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#levels)
  * [Town ](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#town)
  * [Dungeon 1](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#dungeon-1)
  * [Dungeon 2](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#dungeon-2)
  * [Dungeon 3](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#dungeon-3)
* [Stats](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#stats)
  * [Characters](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#characters)
  * [Enemies](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#enemies)
  * [Miscellany](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#miscellany)
* [Coding rules](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#coding-rules)
  * [Naming Convention](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#naming-convention)
  * [Variables](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#variables)
  * [Conditionals](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#conditionals)
  * [Loops](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#loops)
  * [Class](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#Class)
  * [XML Structure](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#xml-structure)
* [Mechanics](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#mechanics)
* [Physics](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#physics)
* [AI](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/TDD-(Tech-Design-Document)#ai)

## Game concept

We plan to create a turn-based RPG designed to be played on desktop computers or laptops. The game will feature several different zones, including a town, three dungeons. Additionally, the game will include puzzles and multiple playable characters, with all of the art created by us
## Development Requirements
To produce the video game, we will only utilize the resources available on our computers. We will use Visual Studio for coding, and our artists will use Photoshop and Pixel Studio to create pixel art graphics.
## Technical Goals

Our goal for this project is to create a fully playable and bug-free game that runs smoothly, with at least half an hour of gameplay time, and most importantly, is enjoyable and entertaining for the player. To achieve this goal, we will need to remain focused, take the project seriously, organize ourselves effectively, work consistently, and communicate with each other regularly.
## Technical Risks

Although our game may appear simple in certain aspects, the main challenges and obstacles may arise from our team's lack of programming experience. Some of the mechanics included in the game have never been attempted by our team and may take longer to complete than anticipated. Furthermore, there is a significant risk that during the game's development, the programming team may encounter a difficult-to-overcome bug, which may require us to rework an entire section of the game's code.
### Performance budgets

Since the game will be released for computers, there should not be any issues regarding the game's performance on players' machines, as it is relatively simple and will not require a powerful computer to run smoothly.
## Structure 

### Folders organization

For our folder organization, we will keep it simple. Within the folder that contains all the '.dll's', we will add a folder named 'Assets' that will contain everything needed for the game. The folder structure will look like this:
* Game	
  * Assets
    * Audio
      * Fx
      * Music
    * Textures
      * Characters/Enemies
      * General assets (Items etc.)
      * Maps
      * UI
      * Fonts
  * Game.exe
  * .dll’s

### Naming rules

All folder and document names must clearly indicate their contents, with the first letter of each word capitalized. This applies to both folders and variables within the code.

For documents within the 'Assets' folder, the name should be followed by an underscore ('_') and a capitalized letter indicating its category. For example, '_AF' for sound effects, '_AM' for music, '_TC' for characters, '_TE' for enemies, '_TG' for general assets, '_TM' for maps, and '_TU' for UI. '_TF' should be used for fonts.

If there are multiple variants of an asset or variable, a number should be added after the name. For example, 'Tree_TG_1'.

## Levels 
### Town 

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Village.png" width="50%" height="50%">

In the town, players can visit several locations, including the smithy, tavern, and the village leader's house where they can receive quests.

At the smithy, players can speak with the blacksmith, Sera, to purchase weapons, armor, and accessories.

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Smithing%20shop.png" width="30%" height="30%">

At the tavern, players can speak with the bartender, Bill, to purchase food and potions.

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Tavern.png" width="30%" height="30%">

### Dungeon 1

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Lake/1st%20room%20lake%20dungeon.png" width="40%" height="40%">

To enter the dungeon, players must first locate three rocks and find a way to cross the river. Once across, they will encounter two enemies that must be defeated in order to rescue Lapis and add her to the player's team.

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Lake/2n%20room%20lake%20dungeon.png" width="40%" height="40%">

In the following room, players must explore and defeat three enemies. To unlock the next room, players must locate rocks and place them on three pressure plates. At the end of the room, players will find a chest containing a special ring.

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Lake/Boss%20room%20lake%20dungeon.png" width="40%" height="40%">

In the last room of the dungeon there is the first boss, Naiadon.

### Dungeon 2

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Forest/Forest%20dungeon%20first%20room.png" width="40%" height="40%">

The initial room of the dungeon is a labyrinth. Players must touch three towers, represented as rhombi, in the correct order (red, yellow, and blue) to unlock the next room. The labyrinth also features four enemies that players must defeat.

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Forest/Restroom%20forest.png" width="40%" height="40%">

The second room will contain a chest with a great bow.

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Forest/Forest%20dungeon%20boss%20room.png" width="40%" height="40%">


The third and last room is the place for the fight with the boss of the area.

### Dungeon 3

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Cave/Cave%20dungeon.png" width="40%" height="40%">

The opening room of this area features a puzzle consisting of three cracked ground path which have one way to go, and if the player falls, they will have to fight an enemy and start from the beginning.. This room also contains three enemies and, at the end, a chest containing a sword.

<img src="https://github.com/Lluc-Studios/Guardians-of-Zenith/blob/main/Wiki%20docs/GDD/Levels/Cave/Cave%20dungeon%20boss%20room.png" width="40%" height="40%">

The next room is the boss fight of the area. 

## Stats

### Characters
![laurea](https://user-images.githubusercontent.com/99950000/225152806-9150bdd5-e81c-4266-8cb2-e7affd1991c0.PNG)
![Lapis](https://user-images.githubusercontent.com/99950000/225152857-63e8c559-3e11-4c19-9348-eb146d95b9c9.PNG)
![Lucca](https://user-images.githubusercontent.com/99950000/225152921-10cc1c9c-9660-44a3-bbb3-88e0bbcc7b36.PNG)

### Enemies
![Enemies](https://user-images.githubusercontent.com/99950000/225152949-a86ce0da-a6df-473c-8ec5-cf8812c7149f.PNG)

### Miscellany
![Miscelania](https://user-images.githubusercontent.com/99950000/225152972-5e29c01b-2985-4d93-b8d1-5b2d68626da7.PNG)

## Coding rules

### Naming Convention
* All names must be written in English.

* We will avoid using single-letter names or abbreviations, except for commonly known ones like "i" for index in loops.

* We will avoid using reserved keywords as names for variables, functions, classes, or other identifiers.

* We will use meaningful and descriptive names that accurately represent the purpose of the variable, function, or class.

* We will use `variable++` to increment the variable by 1 and `variable--` to decrement.

* We will use comments to explain code blocks or add clarifications, but avoid commenting obvious or redundant information.

* We will use PascalCase naming convention for classes, functions, structs, and constructors, starting with a capital letter and every subsequent word starting with a capital letter.

Example: 
```C++ 
Car, UserInterface, DrawMap()
```

* We will add whitespace between commas, variables and operations, etc. To improve the readability of the code.

Example: 
```C++ 
aux = damageSword + power
AddPlayer(player, id)
```

* We will use plural names for arrays, and singular names for individual items.

Example: 
```C++ 
players[], player
```

### Variables

**Normal variables**

Example: 
```C++ 
int points
float damage
```
Compound name variables: Second part starting in Uppercase.
Example: 
```C++ 
int idPlayer
```

**Temporary variables**

Example: 
```C++ 
int aux  
``` 

**Pointers**

Example: 
```C++ 
int* id= nullptr 
``` 

**Boolean (with prefix)**

Example: 
```C++ 
bool isAttacking
```

**Constants**

* We will use constants for values that do not change, and write them in all uppercase letters with underscores separating words.
Example: 
```C++
#define MAX_VALUE 150
#define PI 3.1415
```

### Conditionals structure
```C++
if (exemple == aux)
{
 //code
}
```
```C++
else if (exemple < aux)
{
 //code
}
```
```C++
else 
{
 //code
}
```
### Loops

* We will try not to use the `while`
```C++
for (int i = 0; i < 5; i++)
{
 //code
}
```
### Class
* Class elements must be written in this order:
```C++
class VideoGame {
private:
    // Member variables of the class
    
public:
    // Constructor & destructor of the class
    
    // Class methods
    
};
```

### XML structure


```XML
<character>
      <name> John Doe </name>
      <level> 10 </level>
      <class> Warrior </class>
      <attributes>
            <strength> 20 </strength>
            <agility> 10 </agility>
      </attributes>
      <equipment>
            <weapon> Ice Sword </weapon>
            <armor> Plate Mail </armor>
      </equipment>
</character>
```


## Mechanics

The player can move around the map and interact with NPCs and certain objects. When the player encounters an enemy, the game enters combat mode. During combat, the player can choose from the following options:

* **Attack:** allows the player to select a target and use different abilities displayed in another menu according to the character.
* **Defend:** allows the player to spend a turn to protect themselves and reduce damage by 60%.
* **Inventory:** allows the player to use healing, offensive or defensive items.
* **Run:** allows the player to attempt to escape from the battle. This option is not available in boss fights.

## Physics

The physics for the game will be implemented using Box2D. This will allow us to define colliders for the player, enemies, NPCs, and the environment.

## AI

AI will be needed for enemies. When an enemy detects you in a dungeon, it will start to follow you using simple pathfinding. While in combat, enemies will also have different attacks, and they will choose one of them randomly.
