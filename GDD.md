### Objective
Try to get as high as possible by drawing lines for the character to jump off of. There will be monsters and obstacles, and the lines can also be used to protect the character from them.

### Gameplay Mechanics
The player can draw lines by swiping his or her fingers across the screen. Monsters can be killed(??not sure if I want to do this yet) by swiping a line through them. If the player hits a monster, obstacle, or falls down, he loses. If there is time, an upgrade shop and power-ups will be added. 

### Level Design
There are no levels; it's an infinite upwards scroller.

## Technical
### Scenes
* Main Menu 
* Gameplay
* Game Over/Play again
* Maybe an upgrade shop

### Controls
* Swipe based controls
  * Swipe to draw a line

### Classes/CCBs
* Scenes
  * Main Menu
  * Gameplay
  * Game Over/Play again
* Nodes/Sprites
  * Entity
    * Player
    * Monsters
  * WorldObject 
    * Obstacles(maybe falling rocks?)
    * Possibly power-ups(such as rockets)

## MVP Milestones
### Week 3 (7/6 - 7/10/2015) - _setting up scenes and basic gameplay_
* Implement platformer physics
  * Add gravity to player
  * polish gravity(can make player jump sideways)
  * Entity movement
    * Jumping off drawn line
* Finish swiping detection for drawing line
* Have camera follow player somehow

### Week 4 (7/13 - 7/17/2015) - _getting monsters and obstacles_
* Get monsters and obstacles(don't have to be good yet)
* Collision detection between obstacles, monsters and character
* Powerups(slo-mo if there's time)
* improve background images
* Maybe playtest?

### Week 5 (7/20 - 24) - _polishing_
* add sound
* maybe kill enemies with swipe?
* animate game over collisions
* make main menu and game over scene
* polish the line that player jumps off of(get different image)

### Week 6 (7/27-7/31) - _finishing polishing_

* polish player animation( such as blinking or looking up when jumping)
* polish monster and obstacle animations

### Week 7 (???)