# AI Method 1 - Breadth First Search (BrFS)

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  

BFS is a blind search algorithm which starts traversing from the root and traverse the tree layerwise. Its code is in BrFS.py under agents folder.

### Motivation  

In this game, Reversi, all costs are identical, thus theoretically BFS can help to find the optimized solution, namely it will traverse all possible paths and return the action that is probably the best choice. The reason why we choose to implement BFS in the project is that it is very easy to implement, and it can theoretically get relatively good results given the assumption that is fulfilled by this game. Furthermore, the action of the opponent can also be simulated using the same algorithm. Accordingly, BFS is very suitable for Reversi.

[Back to top](#table-of-contents)

### Application  

* Start BFS

To start BFS, push the initial state into the queue and initialized with a random action. Subsequently, to set a time limit, if the current runtime does not exceed the limited time and the queue is not empty, the algorithm can be continued.

```python
    # start BFS
        myQueue = collections.deque([(game_state, [])])

        count = 0 
        max_score = 0

        # Initialised with a random move
        final_action = random.choice(actions) 

        # State is not continuing and time limit is not exceeded yet
        while len(myQueue) and (time.perf_counter() - start_time)*1000 < TIME_LIMIT:
            count += 1
            state, moves = myQueue.popleft()
            next_actions = list(set(self.gameRule.getLegalActions(state, self.id)))
            flag = None
```

* Select and Expand

Collect all available actions for the current state and expand them to obtain all possible next state and the corresponding score one by one. When reaching the final step, check whether the current score is higher than the current maximum score. If yes, record this score and assign this action to solution.

```python

    # SELECT AND EXPAND
            for action in next_actions:

                if (time.perf_counter() - start_time)*1000 > TIME_LIMIT:
                    print("timeout")
                    break

                next_state = self.gameRule.generateSuccessor(state, action, self.id)
                next_score = self.gameRule.calScore(next_state, self.id)
                next_moves = moves + [action]

                if self.GameEnds(next_state):
                    if next_score > max_score:
                        max_score = next_score
                        final_action = next_moves[0]
                        continue
```

* Simulation for the opponent

Simulate that the opponent is playing this game, and select randomly an action for him.

```python

        opponent_actions = list(set(self.gameRule.getLegalActions(next_state, self.opponent_id)))

        opponent_action = random.choice(opponent_actions)
        next_state = self.gameRule.generateSuccessor(next_state,opponent_action, self.opponent_id)

        myQueue.append((next_state, next_moves))

```

[Back to top](#table-of-contents)

### Solved Challenges

BFS is a blind search algorithm that will traverse all possible paths, namely it might be time-consuming. To avoid the operating time exceeding the time limitation, at each step of the loop, it needs to determine whether the difference between the current time and the start time is greater than 0.98 seconds. If the time expires, the current solution is returned.

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  

> * Its logic is very clear, and it's easy to implement.
> * In this senerio, it can help finding the optimized solution theoretically.

#### *Disadvantages*

> * At the beginning stage, it is time-consuming because it will traverse all possible paths.
> * BrFS can only concern self action, the opponent's simulation is random deterministic, it is possible that the opponent's final move is inconsistent with the simulation, so the final solution may not be optimal.

[Back to top](#table-of-contents)

### Future improvements
> * For the first problem, time-consuming solutions, we can either replace BrFS with less time-consuming algorithms, or we can use BrFS in the last steps of these methods to iterate over the locations that are most likely to score high.
> * The second problem can be solved by using high score or min max to predict where the opponent is most likely to play.

[Back to top](#table-of-contents)
