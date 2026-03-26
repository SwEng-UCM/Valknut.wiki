# Sprint Planning

##  User Story 1: As a coder, i need to implement Exceptions to make sure the game doesn't crash

Implement exceptions statements for controlling inputs to the game or posible null values that may affect the logic of the code. Make the code safe.

## User Story 2: As a coder, i want to have a basic MVC structure to see things clearly
Reorganized the current code into a Java MVC model with classes for controller, the view (UI) and the logic wich may be all in the same package and needs a Game class and a GameObjectContainer class

## User Story 3: As a player, I want to have an inventory for my items
Implement needed code to use items from heroes in battles or even in the middle of the story. Propose your ideas. You have to develop the inventory logic and representation on console

## User Story 4: As a player, I want weapons to keep up with the story
Decide on the first few weapons dropped by Thrym. Names ? type (bow, sword, etc) ? Special mechanics? Do they have elements?

## User Story 5: As a player, I want boss fights to spice up the game
Choose a few bosses. Do bosses have two elements? (or more). can they attack multiple times? do they have a chance to dodge?

## User Story 6: As a player I want to have a way of leveling up so that I feel my progress throughout the game
Implement the code for the level up system.

## User Story 7: As a player, I want my hero to have attributes to increase power when I level up

Decide the attributes that our charachter will have.

# Sprint Review
In this sprint we:
 - Added the introduction of the story to the game.
 - Made an Inventory for the items, and made the Use Item command display it
 - Implemented the level up system, so now the enemies drop experience when you defeat them, and the heroes attributes increase upon level up
 - Created the Stat command, that displays the heroes current stats
 - Started dividing the code following the MVC model
 - Added exceptions to avoid crashing the game when we mistype something


# Sprint Retrospective
## What went well?

We made good progress on our game, the level up system and the heroe's attributes.
Also, our code became easier to understand and expand for future sprints, and it's now safer thanks to the exceptions.
On a different note, our communication improved and this time around everyone was on the same page of what needed to be done.

## What went wrong?
We forgot to create a gitignore file, so our commits were messy and bigger than necessary. This is now fixed
We didn't assing anyone to do reviews, so one person ended up reviewing enerything and no one reviewed what that person did.

## What could be improved? 
We can assing people to reviews beforehand.