# Description
A* method is an algorithm that can be used to find the best path depending on its heuristic distance. The equation of A* is
```math
f(x) = g(x) + h(x)
```
In this project, we simply use **```PriorityQueue```** to represent the exploring sequence of every location point, and the cost in the queue is **$`f(x)`$**.<br>

A* method is in the file called [myTeam.py] (https://gitlab.eng.unimelb.edu.au/junfanh/comp90054-pacman/blob/master/pacman-contest/myTeam.py).<br>
## Offensive Pacman
For Pacman, it generally contains two modes of moving:
* finding the nearest dot
* taking the dot back to home<br> 

When ```finding the nearest dot```, it considers **$`g(x)`$** as the distance between itself and the nearest dot, **$`h(x)`$** as the distance between itself and the nearest opponent ghost, which means it can always find a safe path to the dot and will not be eaten by opponents. In addition, every time before the Pacman moves, it always explores the map and stops exploring when finding the nearest dot. The code is shown in the code below.
```python
## when finding the needed point ##
if currentPos ==  goalPoint or (currentPos in food_list and not self.isChased):
    done    =   True
    return beforeAction[0]
```
In this part, for ***currentPos in food_list and not self.isChased***, which means the Pacman now explores a dot position in food_list, then ***return*** the first step in this path. ***currentPos == goalPoint*** part is used in backing home, which will be illustrated later.  

For ```taking the dot back to home``` part, this situation would happen when our Pacman is being chased. According to the game rules, the opponent ghost can detect Pacman's position when they get closer, and start chasing our Pacman until it cannot "see" out Pacman. Hence, we create a flag named ***self.isChased***, which means whether our Pacman is chased or not. When ***self.isChased == True***, we just let our Pacman ignore all dots near to it and start to find an available path to start position. However, if the distance from Pacman to the opponent's ghost is bigger than 5, the Pacman can easily disappear from the ghost's view, so at this time set ***self.isChased = False***, and the Pacman will start finding dots again. The code about this part is shown below.
```python
if len(ghosts) > 0:
    distance        =   min([self.getMazeDistance(pos,ghost.getPosition()) for ghost in ghosts ])
    if distance <= 5 and successor.getAgentState(self.index).isPacman:
        self.isChased   =   True
    else:
        self.isChased   =   False
else:
    self.isChased   =   False
```
Also, in the previous part of the code, ***goalPoint*** is set as the position of start point when Pacman is being chased, exploration will finish when it finds the start point and create a safe path from this-time position to start position.  
## Defensive Ghost
For the defensive ghost, it has three modes of movement:
* randomly walking except turning back to the previous position
* go to food position if one food is missing
* go to opponent's Pacman position if "feel" the opponent<br>

```random walk``` is the normal mode when nothing happens, it controls the ghost to walk in the map with the rules that it cannot go back to the previous position, which may lead to that ghost is stuck at 'home'.<br>
```For 'food missing' mode```, it will be triggered when food is missing. Every time after the ghost moves, it will check whether there is a food missing. According to that, in the next few rounds, it will go straight to that point until the mode 3 happens or new food is missing. When it succeeds in reaching that food point, it will return to mode 1.<br>
```For 'seeing opponent' part```, it starts chasing until kills the Pacman or loses its visual contact with the Pacman.
```python
## if food missed and not find invaders, go to that point ##
findInvader       =   self.checkOpponentPacman(gameState)
self.checkFoodMissing(gameState)
    if self.findFoodMissing and not findInvader:
        action          =   self.findPath(gameState,self.foodMissingPos)
        return action
```
The above code shows how the ghost works when finding food missing.
### Advantages 
A* method is a suitable algorithm in route finding problems. If the heuristic distance is decided correctly, it's performance is higher than other algorithms because of its low complexity. Also, when the Pacman is being chased, it can avoid finding the path which may go through the opponent ghost.
### Shortages
 However, these agents cannot detect the ghost when it enters into a deep corner, which means it may find no way to leave after going deeply. Additionally, our agents work individually, the Pacman agent cannot deliver important messages to our ghost, such as when our Pacman sees the opponent Pacman. The Pacman is only used for eating dots, even if it can kill the opponent's Pacman when it is a ghost, it just ignores that and keeps going to the nearest dot.