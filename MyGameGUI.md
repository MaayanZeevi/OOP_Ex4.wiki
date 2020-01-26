This class represents the graphic interface of the Game.
methods:

•	DrawGraph- This method draws the graph. 

•	DrawFruit- This method gets each Fruit and draws it on the graph by getting its location and its image.

•	Drawrobots- This method gets each and draws it on the graph by getting its location and its image.

•	DrawTime- This method make a visualization of the time 

•	Manual- This method enables the user to choose which level he wants to play. In this mode, the user can choose from where he wants to move the robots to. 

•	Automatic- The graphic interface gives the player to choose wich level he would like to play,all the rest is automatically decided by the server. 

•	addRobotsManual-  this method enables the user to add Robots manually. 

•	getLevel- Returns an integer and allows the user to select a specific level from the 24 levels existing.

•	Manual- This  it enables the user to select a destination node to go to.

•	Automatic- This methods is used by the automaticGame function above, this function will start the game and every action is done automatically : how the robots move, how the fruits are set on the graph ,etc...

•	chooseNextEdge- This method calculates to which node each robot has to go to.

•	end- When the game ends, this method will show on the screen a "game end message" and how much points were gained during the game.

•	AutomaticRobot- This method adds Robots automatically to the graph. It is used in the automaticGame method 
above. Depending on the location of each fruit on the graph, the robot will be set on the graph in order to get the highest score.

•	run- If the selected mode was "manual", the threads in charge will be in action to run the game in manual mode. If the selected mode was automatic, the game will run through different threads.
