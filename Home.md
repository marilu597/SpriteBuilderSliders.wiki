Game Design Documentation
=========================

Objective (Goal)
----------------
Destroy all enemies by making your soldiers pass through them.

Mechanics
---------
Touch any point in the screen to make your soldiers move to that point. Your soldiers will pass through each other, so if you have 2 soldiers, they will move to the point you touched and keep moving forward for a while, so they'll form an X.

The more enemies you eliminate with a single touch, the more points you obtain.

Level Design
------------
There is just one gameplay scene, so the user won't be able to pick levels. The game is always started at level 1 and the user has to keep killing enemies to increase the difficulty.

**Elements that vary per level**

* Amount of enemies that appear at the same time
* Amount and type of power ups that appear 
* Amount of obstacles that appear

Technical Documentation
=======================

Scenes (screens)
----------------
* MainScene: it will show:
 * Gameplay
 * Overlay: Title & play
 * Overlay: Score


Controls/Input
--------------
 - Touch anywhere to move your soldiers in that direction.

Classes (ccb files in SpriteBuilder)
------------------------------------
* MainScene.ccb
* TitleOverlay.ccb
* ScoreOverlay.ccb
* Hero.ccb
* EnemyBasic.ccb

MVP Milestones
==============

Week 1
------
* Have the full experience of the game: start game screen, game screen, score screen.
  * Save game progress if the user exits the game and load that progress when the user re-enters the game
* Have the final mechanics for the soldiers movement implemented.

Week 2
------
* Define 10 levels for the game: enemies and rocks/obstacles
  * obstacles: rocks
  * unbreakable: soldier cannot be killed
  * more attack: to kill enemies in les hits.

Week 3
------
* Add power ups in levels
* Polish look and feel of the game

Week 4
------
* Design on boarding experience

Week 5
------
* Add missions to the game to be completed in each run of the game

Week 6
------
* Add game analytics
* Try to convert the game to Android