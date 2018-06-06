## How to Create Doors

## Door configuration

Door in Unity hierarchy:

* **Door:** GameObject with door properties (door manager, visual information, rigidibody) and the main axis (for the door rotation);
  * **GameObject:** GameObject with the door body, stores the Cube Mesh Filter, Mesh Render, Nav Mesh Obstacle and Material;
  * **GameObject:** door handle;
  * **LocationReference:**  reference position of the door;
  
  * ![#cc0000](https://placehold.it/15/cc0000/000000?text=+) **OutClose:** position for the positioning of the agent outside if the door is closed;
  * ![#00cc00](https://placehold.it/15/00cc00/000000?text=+) **OutOpened:** position for the positioning of the agent outside if the door is opened;
  * ![#cc0000](https://placehold.it/15/cc0000/000000?text=+) **InClose:** position for the positioning of the agent inside if the door is closed;
  * ![#00cc00](https://placehold.it/15/00cc00/000000?text=+) **InOpened:** position for the positioning of the agent inside if the door is opened;
  * ![#ff9900](https://placehold.it/15/ff9900/000000?text=+) **PositionReference:** position of outside door handle;
  * ![#ff9900](https://placehold.it/15/ff9900/000000?text=+) **PositionReference:** position of inside door handle;
  * ![#ff9900](https://placehold.it/15/ff9900/000000?text=+) **PositionReference:** auxiliary position to help the agents close the door on the outside;
  
![#c5f015](https://github.com/JPedroRBelo/RHSDocumentation/blob/master/Images/door_robot_position.gif)
![Positions References](https://github.com/JPedroRBelo/RHSDocumentation/blob/master/Images/position_reference.gif)


