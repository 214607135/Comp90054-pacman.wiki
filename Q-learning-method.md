# Description
Classical Q learning method is an algorithm based on the multi-armed bandit algorithm. At each step it simply chooses the biggest **Q(s,a)**, then use the reward to update the Q(s,a) with the equation:
```math
Q(s,a) = Q(s,a) + \alpha * [reward + \gamma * max_{a^`} * Q(s^`,a^' ) - Q(s,a)]
```
**alpha** : learning rate, which means that the later reward and information will behave more important than the previous information.<br>
**gamma** : discount factor, which decides the importance of future rewards.<br>
**explore - exploit**: the value of \epsilon decides whether the agent should explore new possibilities or exploit given possibilities.<br>

The Q-learning method is in [Q-learningTeam.py] (https://gitlab.eng.unimelb.edu.au/junfanh/comp90054-pacman/blob/master/pacman-contest/Q-learningTeam.py).
## Offensive Pacman
For Pacman, it has two modes of movement:
* find dots
* go back home<br>

When ```Pacman is not detected by the opponent's ghost```, it keeps updating the Q table and choosing the biggest value action. When Pacman eats one dot, we delete the previous Q table and generate a new one since the reward changes.<br>
However, when ```Pacman is being chased by opponent```, it should ignore the dots and start to find a way back home. At this time, we change the evaluation of Q(s, a), where we neglect the importance the dots, enlarge the importance of distance to ghosts and add a new feature of distance to start position. Consequently, the Pacman will start to go back home and always stay away from the ghost.

## Defensive Ghost
The ghost will simply follow the given code, which contains a random walk without going back to the previous position, but when it detects a missing food or "feels" the opponent Pacman, it will create the path to that point and follow the path until arriving at that point and losing the sight of the opponent.

### Advantages
The Pacman Q-learning controls will not retreat if it is still a ghost, which means it will not feel scared of an opponent's ghost when it is in our own zone. However, the A* agent will start to go back to start position even if it is a ghost.
### Shortages
The Q-learning method uses more time than A* to generate the Q table, and a situation may happen that if two ghosts are chasing our Pacman, it cannot find the path to home and will easily be stuck into a dead point.