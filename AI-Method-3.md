# AI Method 3 - Monte Carlo Tree Search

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

Monte Carlo Tree Search (MCTS) is an algorithm that can find suitable actions to get the most score. Then for Reversi, We set the reward, and return the probabilities of positions of the next piece to help the machine determine the next step, where the greater the reward, the greater the possibility. Its code is in MCT.py under agents folder.

### Motivation  

The reason why we choose MCTS in the project is that the position of our next chess piece and the position of the opponent have certain probability, and the score of each action has certain probability, which is consistent with the characteristics of Monte Carlo Tree Search (MCTS). In addition, the score depends on the action of the opponent, which can be simulated using simulation in MCTS. Finally, Reversi wants to pursue the result that the higher the number of self pieces, the better, which is consistent with the maximum reward pursued by MCTS. Therefore, MCTS is very suitable for Reversi. 

[Back to top](#table-of-contents)

### Application  
* Define Reward

MCTS pursues the highest reward, so we set the difference between the number of our own pieces and the number of the opponent's pieces at the end of the game as reward. The more pieces larger than his is the goal we pursue.
```python
  def CalReward(self,state):
      return self.gameRule.calScore(state,self.id) - self.gameRule.calScore(state,1-self.id)
```
* Start MCT one step

Start the MCT to confirm a step cycle once, set a time limit, if the current runtime does not exceed 1 second, the cycle can be executed.
```python
    # start MCT
    while time.time() - startTime < TIMELIMIT:
        state = copy.deepcopy(gameState)
        new_actions = actions
        curr_state = root_state
        dequeue = collections.deque([]) # in order to back
        count += 1
```
* Select

Set an array that holds the expanded actions of each node, subtract the expanded nodes from the existing actions, and select the available actions, i.e., not fully expanded nodes. And simulate that the opponent is playing the pieces that are best for him. Use the simplest possible strategy, e-greedy, as the select action.

```python
    # check if the state has fully expanded
    def availableActions(state,actions):
        if state in expanded_actions:
            expanded_action = expanded_actions[state]
            return list_difference(actions,expanded_action)
        else:
            return actions
    # SELECT
    while len(availableActions(curr_state,new_actions)) == 0 and not self.GameEnd(state):
        if time.time() - startTime >= TIMELIMIT:
            return solution
        if(random.uniform(0,1) < (1-e)) and (curr_state in best_action):
            curr_action = best_action[curr_state]
        else:
            curr_action = random.choice(new_actions)
        next_state,next_score = self.ExcuteSelfAction(state,curr_action)
        dequeue.append((curr_state,curr_action))
        #rival move
        rival_best_state,rival_best_action = rivalMove(next_state)
        #Iteration
        curr_state = curr_state+str(curr_action[0])+str(curr_action[1])+str(rival_best_action[0])+str(rival_best_action[1])
        new_actions = self.GetSelfActions((rival_best_state))
        state = rival_best_state
```
* Expand
```python
    # EXPAND
    left_actions = availableActions(curr_state,new_actions)
    #fully expanded
    if len(left_actions) == 0:
        action = random.choice(new_actions)
    else:
        action = random.choice(left_actions)
    # if in the expanded list
    if curr_state in expanded_actions:
        expanded_actions[curr_state].append(action)
    else:
        expanded_actions[curr_state] = [action]
    dequeue.append((curr_state,action))
    next_state,next_score = self.ExcuteSelfAction(state,action)
    rival_best_state,rival_best_action = rivalMove(next_state)
    curr_state = curr_state + str(action[0]) + str(action[1]) + str(rival_best_action[0]) + str(rival_best_action[1])
    new_actions = self.GetSelfActions(rival_best_state)
    state = rival_best_state
```
* Simulation

The simulation process uses the random method, and at most 60 steps will definitely find a solution. The further you go, the less random the simulation is and the more accurate the model is.
```python
    # SIMULATION
    length = 0
    while not self.GameEnd(state):
        if time.time() - startTime >= TIMELIMIT:
            return solution
        length += 1
        curr_action = random.choice(new_actions)
        next_state,next_score = self.ExcuteSelfAction(state,curr_action)
        rival_best_state,_ = rivalMove(next_state)
        new_actions = self.GetSelfActions(rival_best_state)
        state = rival_best_state
    reward = self.CalReward(state)
```           
* Backpropagation

Use Gamma to control the impact of a distant reward on the current node, and update the value and action in the array if the calculated value is greater than the original one.
```python
      # BACKPROPAGATE
      curr_value = reward * (Gamma ** length)
      while len(dequeue) and time.time()-startTime <TIMELIMIT:
          curr_state, curr_action = dequeue.pop()
          if curr_state in value_state:
              if curr_value > value_state[curr_state]:
                  best_action[curr_state] = curr_action
                  value_state[curr_state] = curr_value
              number_state[curr_state] += 1
          else:
              value_state[curr_state] = curr_value
              number_state[curr_state] = 1
              best_action[curr_state] = curr_action
          curr_value *= Gamma
      if root_state in best_action:
          solution = best_action[root_state]
``` 
[Back to top](#table-of-contents)

### Solved Challenges
* How to select a single node to be expanded?

The simplest possible e-greedy is used to simulate the action selected from the root state, giving the action with the highest score a fixed selection rate (greater than 0.5) and splitting the rest. Select node from not fully expanded ones.
* How to define a state?

Using a concatenated string of chess positions with the state of the current board, such states can be put into an array as keys to record other values about the state, or the order of play can be preserved so that each state is unique. 
* How to use time limit?

At each step of the loop, it determines whether the difference between the current time and the original time is greater than 0.97 seconds. If the time expires, the current solution is returned.

* How to implement the process of backpropagation?

Use deepcopy function to copy original array to store the structure of the tree, find the parent node for backtracking.

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  
> * Perfect for simulating reversi situations. 
> * * We backtrack from the case where the higher the reward obtained from the final result (more pieces for yourself in the end) to guide the 
>
> * * present action, and it is obvious that there is a positive effect.
In line with the actual situation where both the opponent's action simulation and oneself getting a high score are probabilities.
> * It is simple to implement and has extremely obvious logic.
#### *Disadvantages*
> * It belongs to online planning, and the selection time of action is too long, so random selection is easy to occur.
> * Using random to simulate the opponent's strategy, it is easy to get the "wrong" maximum value.

[Back to top](#table-of-contents)

### Future improvements  
> * We need to prune the tree and select important parts to save computing time.
>
> * We can use different Multi-armed Bandit Algorithms, besides e-greedy, such as e-decreasing to reduce the risk of choosing the wrong action, or upper confidence trees to deepen the depth and broaden the breadth to prevent choosing the wrong direction at the beginning when we don't have a clue.
>
> * In addition, we can use more suitable methods to simulate the opponent's moves, such as roxanna and min max methods, which can be more realistic than random.

[Back to top](#table-of-contents)
