# AI Method 2 - Q learning

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  

Q-learning is a model-free reinforcement learning algorithm to learn the value of an action in a particular state that can handle problems with stochastic transitions and rewards without requiring adaptations. Its code is in RLtraining.py, RLrunning.py and weight.json under agents folder.


### Motivation  

In order to address the problem of timeout, we tried an alternative technique-reinforcement learning, which is offline planning and not time-consuming. 

The reason we choose to implement Q-learning in our project is that it is a simple reinforcement learning method, and it is based on how our agents learn from the surroundings and game state to choose the optimal course of action from one state that is appropriate for this Reversi game. Given the complexity of the environment, numerous contributing elements must be taken into account; Qlearning can include these factors as features.

We choose for approximate Q-learning because maintaining a table size of |A|*|C|—where |A| denotes the number of lawful acts and |S| denotes the number of candidate states—which is incredibly enormous for gaming—is required by classical Q-learning, which stores Q-functions through a Q-table. Additionally, employing a Q-table necessitates that we repeatedly visit each attainable state and perform each operation in order to obtain an accurate assessment of the Q-value. We cannot estimate a state's Qvalue if we have never visited it, even if we have visited states that are extremely similar to it. Approximation Q-learning is therefore more appropriate for this purpose.

[Back to top](#table-of-contents)

### Application  

* Import the weight file:

```python

    self.weight = [0,0,0,0,0,0,0] # format in the file
    with open("agents/t_068/weight.json", 'r', encoding='utf-8') as weight:
        self.weight = json.load(weight)['weight']


```

* Feature selections

Selecting the suitable features for the model to sense the environment will make a huge difference on the performance of the model, since not all features are significant and can bring us closer to the goal. Thus, we try to consider as much as possible features for the model to sense. For example, 
* Feature Selection

The most important thing in the implementation of Approximation Q-learning is that we have to select good features to support the agent to make a good decision. We defined the following features.
> * The number of self-color pieces
> * The number of opponent's pieces 
> * The number of self-corner 
> * The number of subCorner
> * The number of permanent edges count 
> * The possibility of opponent moves towards corners
> * The number of opponent mobility count
> * The possibility of opponent moves towards edges
> * The possibility of opponent moves towards X squares
> * The possibility of opponent moves towards C squares

``` python
    features = []
    nextState = self.ExcuteSelfAction(state, action)
    oppoActions = self.GetRivalActions(nextState)

    # Feature1 - Self score
    f1 = self.gameRule.calScore(nextState, self.id)
    # Feature2 - Opponent score
    f2 = self.gameRule.calScore(nextState, self.rival_id)
    # Feature6 - Opponent possible moves towards corners
    f6 = len(set(oppoActions).intersection(set(CORNER)))
    # Feature7 - Opponent mobility count
    f7 = len(set(oppoActions))
    # Feature8 - Opponent possible moves towards edges
    f8 = len(set(oppoActions).intersection(set(EDGE)))
    # Feature9 - Opponent possible moves towards X squares
    f9 = len(set(oppoActions).intersection(set(X_SQUARE)))
    # Feature10 - Opponent possible moves towards C squares
    f10 = len(set(oppoActions).intersection(set(C_SQUARE)))
     visited = set()
    def BrfsFindEdge(pos):
        temp = 0
        if pos[0] < 0 or pos[0] > GRID_SIZE - 1 or pos[1] < 0 or pos[1] > GRID_SIZE - 1:
            return 0
        if pos in visited:
            return 0
            if nextState.board[pos[0]][pos[1]] == self.selfColor:
                visited.add(pos)
                temp += 1
                temp += BrfsFindEdge((pos[0] + 1, pos[1]))
                temp += BrfsFindEdge((pos[0] - 1, pos[1]))
                temp += BrfsFindEdge((pos[0], pos[1] + 1))
                temp += BrfsFindEdge((pos[0], pos[1] - 1))
            return temp

    # Feature3 - Self corner count, initialised first
    # Feature4 - Self subcorner count, initialised first
    # Feature5 - Self permanent edges count, initialised first
    f3, f4, f5 = 0, 0, 0 
    for i in range(len(CORNER)):
        if nextState.board[CORNER[i][0]][CORNER[i][1]] == self.selfColor:
            f3 += 1
            f5 += BrfsFindEdge(CORNER[i])
        if nextState.board[CORNER[i][0]][CORNER[i][1]] == Cell.EMPTY \
            and nextState.board[X_SQUARE[i][0]][X_SQUARE[i][1]] == self.selfColor:
            f4 += 1

```

* Normalise the features 

To convert the values to a similar scale while preserving the disparities in the ranges of the values.

``` python 

    # Normalise the features count
    features.append(f1 / (GRID_SIZE*GRID_SIZE))
    features.append(f2 / (GRID_SIZE*GRID_SIZE))
    features.append(f3 / len(CORNER))
    features.append(f4 / len(X_SQUARE))
    features.append(f5 / (len(CORNER)*GRID_SIZE - len(CORNER)))
    features.append(f6 / len(CORNER))
    features.append(f7 / (GRID_SIZE*GRID_SIZE))
    features.append(f8 / len(EDGE))
    features.append(f9 / len(X_SQUARE))
    features.append(f10 / len(C_SQUARE))

```

* Calculate the Q value

By using features count calculated above, the Q value for each action calculated to find the optimal Q value with corresponding best action at the current state.

``` python
    def CalQ(self, state, action):
        features = self.CalFeature(state,action)
        if len(self.weight) != len(features):
            return -float('inf')
        else:
            q_value = 0
            for i in range(len(features)):
                q_value += self.weight[i] * features[i]
            return q_value
```

* Reward

Reward if the action performed by the model is bringing us closer to the goal/is leading to the goal. 
A negative reward if it performs an action that will not lead to the goal to prevent it from learning in the wrong direction.
Since the corner is very important, so we define the reward as Our number in the corner plus the difference between the number of pieces on one side and the other.

``` python
def CalReward(self, state, features, end=False):
        corner_reward = 0
        if end:
            corner_diff = features[3]*len(CORNER) - (len(CORNER) - features[3]*len(CORNER))
            corner_reward = corner_diff * 5

        score_reward = self.gameRule.calScore(state,self.id) - self.gameRule.calScore(state, self.rival_id)
        
        return corner_reward + score_reward

```
* RL Training
In order to get a reasonable weight, the model needs to be trained in advance, and the q-value is updated using e-greedy. After training, the weight is stored in a json file.
```python
# E-greedy, update best Q value
    if random.uniform(0,1) < 1 - EPSILON:
        for action in actions:
            if time.time() - startTime > TIME_LIMIT:
                print("time out")
                break
            q_value = self.CalQ(gameState, action)
            if q_value > best_q:
                best_q = q_value
                solution = action
    else:
        q_value = self.CalQ(gameState, solution)
        best_q = q_value

    # Simulate opponent's action
    nextState = self.ExcuteSelfAction(gameState, solution)
    oppoActions = self.GetRivalActions(nextState)
    oppoBestScore = 0
    oppoBestState = nextState
    for oppoAction in oppoActions:
        oppoNextState = self.ExcuteRivalAction(nextState,oppoAction)
        oppoNextScore = self.gameRule.calScore(nextState, self.rival_id)
        if oppoNextScore > oppoBestScore:
            oppoBestScore = oppoNextScore
            oppoBestState = oppoNextState
    nextState = oppoBestState

    # update best Q value in next state
    nextActions = self.GetSelfActions(nextState)
    best_next_q = -float('inf')
    for nextAction in nextActions:
        if time.time() - startTime > TIME_LIMIT:
            print("time out")
            break
        q_value = self.CalQ(nextState, nextAction)
        best_next_q = max(best_next_q, q_value)

    features = self.CalFeature(gameState, solution)

    if self.GameEnd(nextState):
        reward = self.CalReward(nextState, features, end=True)
    else:
        reward = self.CalReward(nextState, features)

    delta = reward + GAMMA * best_next_q - best_q
    for i in range(len(features)):
        self.weight[i] += ALPHA * delta * features[i]
#store the weight to json file
    with open('agents/t_068/weight.json', 'w', encoding='utf-8') as write:
        json.dump({"weight": self.weight}, write, indent=4, ensure_ascii=False)
```

* RL Running
Update the q-table according to the weight in the json file to obtain the solution.
```python
def SelectAction(self, actions, gameState):
    # init:change to the current state
    self.gameRule.agent_colors = gameState.agent_colors
    
    # Cut the tree options
    actions = self.CutTree(actions, gameState)

    # If the tree is cut to only one corner
    if actions in CORNER:
        return actions
    
    solution = random.choice(actions)

    best_q = -float('inf')
    startTime = time.time()
    
    for action in actions:
        if time.time() - startTime > TIME_LIMIT:
            print("time out")
            break
        q_value = self.CalQ(gameState, action)
        if q_value > best_q:
            best_q = q_value
            solution = action
            
    return solution
```

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  
> * It's learning-based. This means that it obtains the chess strategy from the reward result obtained from each chess game, rather than by our input rules or knowledge. It is easy to implement for the programmer who is not skilled in chess, and can save the implementation time.
> * It's offline planning. Therefore, when playing the game, the calculation time is very short and will not worry about the overtime problem.

#### *Disadvantages*

> * Uncertain feature selection
>
> Even though our features are selected after careful analysis of the game rule, there is no precise judgment on which is more important and which has a greater or lesser impact on the final victory, but it is all the result of human imagination. If the features are not chosen well, the chances of winning under the method are very low.
> * Long training time
>
> The model needs a lengthy training time before getting the right weight. Moreover, there is no criterion for judging whether the result of training meets convergence.
> * Feature independence
> 
> We assume that the selected features are independent of each other so that the model is accurate, but in fact they are not, and some features are interrelated and affect each other. For example, if the number of your own pieces is relatively high, then the number of your opponent's pieces will be relatively low.



[Back to top](#table-of-contents)

### Future improvements  

Based on the above shortcomings, we can improve the following measures. 
> * In the future, our feature selection needs to be more diverse, informative, and meaningful, and the quality of the feature should be judged based on the win-loss ratio of the experiment.
> * In addition, for feature independence, we can remove correlation features, or replace them with more complex models without independence assumptions.

[Back to top](#table-of-contents)
