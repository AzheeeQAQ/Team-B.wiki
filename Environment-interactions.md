This page reserved for Environment interactions

## Door Interaction
The [DoorInteraction](https://github.com/Jordan-Teaching-Technologist/Team-B/blob/main/Assets/Scripts/Environment/DoorInteraction.cs) script manages the interaction between players and doors within the game environment. It controls the opening and closing of doors and triggers visual effects related to cheese presence.

### Overview
The `DoorInteraction` script provides the following functionalities:
* Player Proximity Detection: Detects when players are near the door and displays interaction prompts.
* Door Opening: Allows players to open and close doors by pressing a designated input key.
* Audio Feedback: Plays sound effects when the door is opened.
* Visual Effects: Triggers visual effects when the door is opened and cheese is present inside.

## Check Cheese Inside
The [CheckCheeseInside](https://github.com/Jordan-Teaching-Technologist/Team-B/blob/main/Assets/Scripts/Environment/CheckCheeseInside.cs) script detects the presence of cheese within a specified area and updates a boolean flag accordingly.

### Overview
The CheckCheeseInside script provides the following functionality:
* Cheese Detection: Detects when cheese enters or exits a specified trigger zone.
* Boolean Flag Update: Updates a boolean flag to indicate whether cheese is present inside the trigger zone.
### Key Components
* `isCheeseInside`: Boolean flag indicating whether cheese is present inside the trigger zone.