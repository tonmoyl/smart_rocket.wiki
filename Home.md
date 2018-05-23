# Sample JS Project

## Background
The concept of this project is to create a smart rocket that is guided by AI intelligence. The concept of the smart rocket is simple: to reach its target. However, impeding the rocket's path are barriers that will prevent from reaching its goal. The rocket must "learn" from its predecessors that have failed from reaching its target to find which direction the rocket is supposed to go.


## Functionality & MVP

Users will be able to create barriers that prevent the rockets from reaching its target value

### User Interaction:
Reset the game board
Create barriers before Attack mode is started
Count the amount of terms the rocket takes to reach its target

### Rocket Setup
Cannon is setup from the bottom middle
Several rockets are fired with a random variable
Furthest rockets will be recorded and the velocity vector
More rockets will be sent, with the same trajectory
Right before the collision point of the previous rocket, the current rocket will send out more rockets in each direction
Process is repeated until rocket finds the target

## Wireframes
![Rocket Wireframe](https://github.com/tonmoyl/smart_rocket/blob/master/wireframe/setup.png)

## Architecture and Technologies
The following tools will be used for the project
* Javascript for game logic
* Canvas for rendering
* Webpack to bundle js files

## Implementation Timeline
Day 1: Setup webpack and canvas so that the rockets are rendering. Have the initial rocket to move forward.

Day 2: Allow the user to be able to create the maze. Maze should be flexible enough for the rockets to go through. Have to allow users the flexibility to create barriers. 

Day 3: Create the mechanics for the rocket:
* Single rocket "explodes" into smaller rockets 
* Determine both the rockets that's the closest to reaching the end of the maze and closest to the target
* Once all the rocket explodes, new rocket inherits the properties of the furthest rocket
* Once the rocket reaches its goal, next rocket can reach the target through inheriting.
* Records the amount of levels it took for the rocket to reach its goal

Day 4: Clean up the interface. Allow improved physics to include speed control.

