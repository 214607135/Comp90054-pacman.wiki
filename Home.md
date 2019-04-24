# UoM COMP90054 Contest Project
This is the Wiki Page of Project 2 in COMP90054. The following information is about our presentation link, team and the project detail.
# Youtube Link
https://www.youtube.com/watch?v=sJrU7ljuamk&feature=youtu.be

# Team Name
#### Chicken Tonight

# Team Member:
*  Qiran Wang - qiranw1@student.unimelb.edu.au - 876571<br>
*  Junfan Huang - junfanh@student.unimelb.edu.au - 876624<br>
*  Changhui Qian - changhuiq@student.unimelb.edu.au - 957320

# Project details
This project is about Pacman & ghost, two teams compete with each other in order to get more dots and "kill" opponent's Pacman. The team who gets 18 dots first or get more dots at the end of the game is the winner of this game. Hence, what we did is trying to achieve one or two algorithms and methods that help my team succeed in beating the opponent team.

# Project techniques
In this project, there are two methods that we are using to "control" the team: A* method(Heuristic Search Algorithm) and Q-learning method(Model-Free MDP).<br>

### [A* method](https://github.com/214607135/Comp90054-pacman/wiki/A*-method) <br>

### [Q learning method](https://github.com/214607135/Comp90054-pacman/wiki/Q-learning-method)<br>
# Comparison
In order to find the performance of our different agents, we decide to let them compete with each other for 10 times. The result is shown below, the value in the box is the score they get.

|Method    |round 1|round 2|round 3|round 4|round 5|round 6|round 7|round 8|round 9|round 10|
|:---------|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|
|A*        |0      |+4     |+10    |0      |+18    |+8     |+18    |-5     |-1     |+10     |
|Qlearning |0      |-4     |-10    |0      |-18    |-8     |-18    |+5     |+1     |-10     |

According to the table, it can be seen that A* performs better than Q-learning and its win rate is 60%. Because of the easy implementation of A* method and some detailed code part, it can easily avoid being detected by opponents and keep eating food and taking them back home. Importantly, it can find the path even when two ghosts are chasing it, which Q learning cannot do.

# Future Work
Although A* method behaves better than Q-learning, it still has some ideas that can be added.<br>
* **The Pacman may go into a zone which only has one entrance**<br>
It is very dangerous that if the opponent ghost comes at this time, Pacman cannot run away because its algorithm enforces it to find a path to home. What we can update is making use of approximate distance of ghosts and not allowing Pacman go into that kind of zone when the distance is smaller.
* **The Pacman cannot deliver any information to our ghost**<br>
It will always happen that when our Pacman is on the way to the opponent zone, it sees the opponent Pacman. However, it can only play the role of Pacman instead of a ghost, and it cannot tell our ghost that opponent Pacman is at this place. Our Pacman and ghost plays their own role individually and cannot help each other to catch Pacman or eating dots. We can try disseminating information between our team if we have more time.
* **Ghost should always patrol in dots-intensive places**<br>
Our ghost keeps random walking when nothing happens, which is not good for catching opponents. For example, if the ghost walks to some places with no dots, although it will go back to the food missing place, the opponent Pacman has already taken a lot of dots. Consequently, we should use getting food function and then keep moving in these places.