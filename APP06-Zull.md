# App06: Zuul Game Console Application
*Started by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template*
## Description (10 Marks)
*You woke up in a bed in a weird house and understand that you need to get out of it asap. Go trough different rooms and gather 
items that will help you escape* 
   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
Game Contains 8 rooms for individual programmer.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score. (added)
2. A set of Items that the player can pick up and use (8 items added)
3. A Map object that contains a set of interconnected rooms (done)
4. An increased set of recognised command words (9 added)
5. A clear single objective. (added)

## Game Requirements
My game will consist of 8 rooms based on the classic Calossal Cave Adventure and the objective is to escape the house which is locked and the key for the door is hard to find. Most of the rooms have items that must be used in order to progress.
### Item List
1. leaf
2. crowbar
3. key
4. cup
5. H2O_cup
6. broom
7. acid
8. gloves

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/vytautasKravcenka/IJ-App06-Zuul-game/blob/main/diagram%20use%20cases.png)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/vytautasKravcenka/IJ-App06-Zuul-game/blob/main/UML%20diagram.png)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from Hallway | "go north" from Hallway | Enter Bedroom | You are in bedroom. | worked |    
| 02 | South from Hallway | "go south" from Hallway | No exit message | There is no door! | worked |    
| 03 | No Direction | "go" from Hallway | Go where? message | Go where? | worked |  
| 04 | Take cup | "take cup" in living room | unreachable message | You try to reach up the wardrobe but the cup is too high to reach. Perhaps you should try to use something to get it. | worked |    
| 05 | Take gloves | "take gloves" in bedroom | successful message | You picked up gloves | worked |    
| 06 | Take broom (wrong room) | "take broom" in bedroom | no item message | There is no item with 'broom' name in this room. | worked |  
| 07 | Use broom (wrong room) | "use broom" in hallway | can't use in room message | Can't use broom in this room! | worked |    
| 08 | Use gloves | "use gloves" in garden | successful use message | You put on the gloves and take the leaves of the plant. You picked up leaf | worked |    
| 09 | Add 1 ingredient to mixer | "use leaf/H2O_cup" | need 1 more message | Successfully added leaf to the mixer! Seems like we need to add more products in the mixer (needs one more item) | worked |  
| 10 | Add 2 ingredient to mixer | "use leaf/H2O_cup" | Acid acquired | Successfully added H2O_cup to the mixer! beep bloop blab mixer worked fine! You made acid! | worked |    
| 11 | Score check | "score" | prints your score | Your current score is: 40 | worked |    
| 12 | Long room description | "look_around" | long description printed | A weird living room with lots of bookshelves. There seems to be a cup on one of the tall wardrobes.. Exits: east south north west. There seems to be no items in this room. | worked |  
| 13 | Inventory | "inventory" | inventory printed | Items in your inventory: gloves cup  | worked |    
| 14 | Quit application | "quit" | App closed message | Thank you for playing.  Good bye. | worked |    
| 15 | Win | "use key" | won message | Congratulations you have beaten the game! Final score: 460 | worked |  
| 16 | Lost | any command | no time left message | You lost all energy and fainted! Thank you for playing.  Good bye. | worked |    
| 17 | Enter locked room | "go south" in living room | locked message | Whatever lies behind this door smells delicious! A rusty handle on the door doesn't move and you can't open the door.. | worked |    
| 18 | Use item (not in inventory) | "use gloves" | no item in inventory | There is no item like that in your inventory! | worked |  
| 19 | No item | "use" | use what? | Use what? | worked |    
| 20 | Unlock room | "use acid" in living room | unlocked message | The handle was melted! Now you can access the kitchen | worked |    
  
## Game Walkthroughs (Testing 40% of total)
*will be done in class or via recording*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
## Programming Issues (20 marks for 5* issues)
*done*

## Application Evaluation (10 Marks for 5 improvements)
* Adding multiple uses to items could make the game mechanics more advanced
* It would be nice if the game would have an external score board (to make it more competitive)
* Visual map of the house
* Some kind of enemies and health system
* More trap rooms and puzzles like that