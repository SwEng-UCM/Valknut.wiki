# Sprint Planning

##  User Story 1: As a player, I want to have the rest of the characters added to the GUI to be able to select them

* Create the sprites for the other heroes
* Add a picture of the to the charachter selection screen
* Sync the logic

## User Story 2: As a player I want the the enemies to be added to the GUI to be able to see what i'm fighting
* Finish creating the normal enemies sprites
* Dispay them in the combat screen
* Sync the logic


## User Story 3: As a user, I want an automatic player for when i'm alone

Create the strategy of the automatic player (first version)


## User Story 4: As a team member , i want Sprint 6 planning to be done timely

Do the sprint six planning when we finish planning, not when we finish the sprint


## User Story 5: As a user I want a multiplayer so I can play with friends at a distance

Develop same wifi network sockets and integrate with game logic

## User Story 6: As a player, I want to have an undo option for when i make mistakes

We need to decide:

* When can we undo ? -> can we undo in the middle of a comba or only between? Can you do it in the story?
* Is it going to be an item (if done in combat)? A command?
* How far back does it undo?


## User Story 7: As a user, I want to follow the game's plot

Create something (a class, a function in the controller or something) that orders the battles with the story. something that calls:

Players select characters

//Story starts
Story.getIntro()
Story.startFisrtChapter()

//First combat
call combat with the first gigants

//Continiue story
Story.middleFirstChapter()

//No matter what the player chooses
Story.startSecondChapter();
Story.middleSecondChapter();

//Second combat
call combat against the Dragurs

....And so on


## User story 8: As a player, I want the USE ITEM to work to be able to use my items

Sync the USE ITEM button to the logic of the game and decide how the items are going to be displayed.

## User Story 9: As a team member, I want to try planning poker for task weighing

Try https://planningpokeronline.com/ for task weighing.

## User Story 10: As a player, I want to have a combat screen so that I can fight

Finish the combat screen:

* Relocate the Enemy and the Hero spaces in the GUI
* Create the Info panel with names and lives of heroes and enemies
* Make it so when you press a button the become invisible and the text with the action shows up in that space (EX: you press attack, the buttons disappear, you click an ice gigant, a text saying ([hero name] attack ice gigant with [movement name], it was [super effective / it was weak] your made [amount of damage] )

## User Story 11: As a player I want a final battle that culminates my journey through the game
Create the final battle with its unique mechanics

## User Story 12: As a team member, I want the save mechanism updated after the new changes in game code.
Update the saving/loading for the infected heros and ther changes

# Sprint Review
In this sprint we:
* Finished fully integrating the story
* Added extra game over and game clear screens
* Implemented the final battle mechanics
* Updated the load/save to adapt to the new code
* We fixed Use Item  and Stats command (this time for real) 
* We made very good advances on the multiplayer
* 




 
# Sprint Retrospective
## What went well?

We finished the major tasks 
Everyone worked on their assigned tasks
Better and more frequent reviews
More frequent commits


## What went wrong?

We still forgot to review a couple of things
Some unexpected complications at the end of the sprint (coding - difficulty wise)
Lots of last minute ideas
Understimated the size of the project as a whole 

