## Index

* [Workflow](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#workflow)
  *  [Pre-production](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#pre-production)
  *  [Alpha and Beta](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#alpha-and-beta)
* [Software](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#software)
* [Milestone Delivery Protocol](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#milestone-delivery-protocol)
   * [Assignments](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#assignments)
* [Bug reporting](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#bug-reporting)
   * [Report structure](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#report-structure)
   * [Labels](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#labels)
* [Bug fixing](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#bug-fixing)
* [Process for Quality Testing](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#process-for-quality-testing)
   * [Internal QA Test](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#internal-qa-test)
   * [External QA Test](https://github.com/Lluc-Studios/Guardians-of-Zenith/wiki/QA-Workflow#external-qa-test)

## Workflow

### Pre-production

During this pre-production phase we decided what was our game going to be including the game genre, a 2D turn-based RPG, and  a more or less accurate idea of the game lobby, the distribution of the dungeons and puzzles, the players and NPC, the combat system, the leveling and upgrades system, and a bit of narrative for the game.
We also assigned the roles of every member of the group.

Whole group meetings on Wednesdays and Fridays to agree on the most important decisions at the beginning of the project.

### Alpha and Beta

In this part we will start making the first version of the game with the essentials such as the game loop with a player, some NPC and enemies, some locations of interest and a primitive combat system.
Secondly, we will implement items and an inventory, dungeons with puzzles, some quests and adding sound effects and UI to start making the game funny.
For the final part of the project, we will polish the game mechanics and features such as particle effects, sound feedback, game menus and more.

Whole group meetings on Wednesdays and Fridays, partial meetings for artists, designers and programmers to work together and help each other, starting from two times a week and increasing as we approach the assignments. QA testing sessions once a week.

## Software

The software we will be using to ensure the Quality Assurance is the Issues tool on Github to report the bugs we found and explain them accurately. They will be classified in either high or low relevance and effort. Furthermore, a general task for all the bugs will be added to the organization table from Trello that we use for the project.

## Milestone Delivery Protocol

In addition to the weekly QA testing session, the whole weekend before a milestone and the days between them will be reserved to test the game and fix bugs.

### Assignments

- **Concept discovery - March 14th**
Research, organization and making decisions on the game.
- **Vertical Slice - April 20th**
First version of the game to give the player an idea of what the game is going to be.
- **Alpha - May 16th**
The game will include all the essential content to be fun to play at this point.
- **Gold - June 13th**
The final version: polished, tested and balanced to offer the best experience possible.

## Bug reporting

### Report structure

- Title of the bug
- Brief description of the bug
- How you found the bug
- Relevance (high / low)
- Difficulty (high / low)

### Labels

![Labels](https://user-images.githubusercontent.com/99950000/225131444-a516a081-5640-44f1-92ce-c167a384a39a.PNG)

## Bug fixing

The bugs we find in QA testing sessions will be reported in Github Issues. The report will include a description of the bug and how to encounter it. Also, the relevance and the difficulty of fixing the bug.
![Diagrama en blanco](https://user-images.githubusercontent.com/99950000/225114251-b5d7e37a-e33e-49e5-a7f8-f77f5f681a8e.png)


## Process for Quality Testing

### Internal QA Test

Every Sunday, the QA leader, depending on the equipment updates in the project, will decide if internal tests will be carried out to the weekly compilation. If so, the following Monday, the Q&A leader will be responsible for confirming a definitive and functional code version in Github's repository in the main/teacher branch.

The objective of these sessions is to verify that the functions implemented work correctly and look for as many errors as possible. At the end of each session, the quality control leader will verify the informed problems and the problem solving procedure will begin. If it is necessary to obtain external feedback, the QA leader will also decide if an external quality guarantee session must be carried out to ensure that the feedback is obtained.

### External QA Test

We will carry out external quality tests every two weeks. The process begins with the random selection of an experienced video game player from each team member's contacts. The number of testers will depend on the needs of the game at the time, and they will be given a clear objective before the testing session.

Testing can be remote or face-to-face at the university, and testers will complete a questionnaire before and after the session to collect information about their player profile and experience with the game. During the session, the QA lead will take notes on player actions and ask players to perform specific tasks to assess gameplay and user experience.

After the session, testers will provide feedback and suggestions on the game, and any issues identified will be logged in a Github issue template. In the Friday weekly meetings, we will discuss the feedback received and how to address it in game development.
