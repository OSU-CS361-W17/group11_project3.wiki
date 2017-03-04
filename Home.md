**Welcome to the group11_project3 wiki!**

## #User Stories
### User Story 1:
* **Card**: As a user, I would like to be able to place civilian ships. These civilian ships should sink in one hit irrespective of their actual length. 
* **Conversation**: Two civilian ships will be added, a Clipper (size 3), and a Dinghy (size 1). Each of these will sink after only one hit. The Cruiser and Destroyer will be removed, so the user still only places 5 ships, and find 5 of the opponents ships. The Civilian ships also will not be searched for in the "scan" function. 
* **Confirmation**: Two civilian ships were added, which are of type "CivilianShip" class, which inherits from "ship" class. The scan function does not check for them (returns false). The user uses the same placing mechanism at the beginning of the game to place the civilian ships. The Cruiser and Destroyer ships are removed. 

### User Story 2:
* **Card**: As a user, I would like some of the ships to have stealth properties. These ships cannot be detected via scan; they can only sink if the user fires at them.
* **Conversation**: The battleship and submarine should have stealth properties. The scan feature cannot detect ships that have stealth, on the computer board, and the opponent cannot scan for the user ships. They will still be able to be hit by the firing mechanism.
* **Confirmation**: A new Boolean variable will be added to the "ship" class (also inherited by civilian ships). The new variable, "stealth", will be true if the ship cannot be found by a scan, and false if it can. A new check in the ship class member function will check for the stealth element, making the scan function return false for all ships with stealth.


## #UML Diagrams

### Sequence Diagram: 
http://imgur.com/S5hr3Ly

### Pre-Class Structure
http://imgur.com/a/RwW7M

### Expected Class Structure: 
[[https://github.com/OSU-CS361-W17/group11_project3/blob/master/CS361_ClassUML.png]]
### Final Class Structure:
[[https://github.com/OSU-CS361-W17/group11_project3/blob/master/Final%20UML%20Diagram.png]]