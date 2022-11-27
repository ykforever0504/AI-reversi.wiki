# Evolution of the approach

## Our First Agent - Breadth-First Search
----
After several experiments, we found that BrFS does not always find optimal solutions. The reason for that is the searching exceeded the time limitation (one second) and use the initialised random move due to timeout. Also, the agent would speed up in the later stage somewhere while there are less paths needed to be search. Therefore, we can basically verify the conjecture and state that the computation speed of BrFS is very slow, the model might not work well if we do not improve it. 

The demo below demonstrates the process of speeding up at the middle of the match between BrFs agent (Black) with random agent (White).

![BFS vs random](https://user-images.githubusercontent.com/70576896/197110469-7aaec4d4-9f3a-4584-b3b7-538ec50fd5fc.gif)



### Strategies

Due to the characteristics of BrFS, it cannot be pruned, so we try to use some strategies to help improve the performance of the model. Since for each step, we first initialised the move of agents with a random move before searching on the tree. To avoid using random move for most of time, we added some strategies to better initialise the move by prioritising some positions (corners) or disregarding other actions (squares around corners). In doing so, it might greatly reduce the thinking time. For more detail, if corners are in available actions, other positions are not considered; however, if we put on the squares around the corners, the opponent will have a high probability of occupying the corners, therefore it's better to remove those squares.

```python
        CORNER = [(0,0), (0,7), (7,0), (7,7)]
        X_SQUARE = [(1,1), (6,6), (1,6), (6,1)]

        # Keep the corners only if there is any
        corners = self.list_intersection(actions, CORNER)
        if len(corners) == 1:
            return corners[0]
        if len(corners) > 0:
            actions = corners

        # Check X-squares which are neighbor of self-taken corners
        # since if any corner is put on, neighboring squares would be good  
        x_squares = self.list_intersection(actions, X_SQUARE)
        x_neighbors = []

        temp_actions = copy.deepcopy(actions)
        if len(x_squares) > 0:
            for square in CORNER:
                x_co, y_co = square
                if gameState.board[x_co][y_co] == self.selfColor:
                    taken_corner_index = CORNER.index((x_co, y_co))
                    x_neighbors.append(X_SQUARE[taken_corner_index])

            # Remove non-neighbor X-squares of taken corners
            # and revert actions if none of action is left
            for x in x_squares:
                if x not in x_neighbors and x in actions:
                    actions.remove(x)

            # Revert actions back if all removed
            if len(actions) == 0:
                actions = temp_actions
```


From the demo below, the improved model is shown better at picking positions than the original BrFS, with less thinking time when encountering corner or subcorner positions, and a higher overall winning rate.

### Demo
![final BFS](https://user-images.githubusercontent.com/70576896/197115062-739c8c68-e6cb-44af-b178-fdd5c62a27f3.gif)


#### Competition results: Position - 51/88 | Percentile - 58% | ELO - 9577.12
![bfs](https://user-images.githubusercontent.com/70576896/197121578-d528db46-a043-4623-a041-32375de2509b.jpg)

#### Strategy summary

| Pros | Cons |
|-----------------|:-------------|
| Easy to implement | Time-consuming at the beginning stage |
| The ability to find the optimized solution | 'Blind' search |
----


## Priority Inspiration

With experiments, by observing the match between our basic agents with other teams' such as the demo below, we found that there seems to use certain strategies on the priority of the move, which starts at the center of the table and spread out. As we've already implemented several strategies to our basic agents including corners and squares around corner, by reasonable assumption, other squares would also weigh differently to the success. 

![Priority Inspiration](https://user-images.githubusercontent.com/70576896/197096703-9a472200-1f41-443a-8160-880e43b88ebc.gif)

----



## Our Second Agent - Approximate Q-Learning
----

At the beginning of implementing Approximate Q-Learning, 
we select six features to support the agent to make a good decision
such as the number of total pieces, the number of corner and the number of subCorner. However, from the following demo, we realize the importance of mobility, that is the number of the next available move. Specifically, the more number of the next available move leads to the higher possibility of avoiding selecting the worse action or letting opponent have a chance to choose the corners. For instance, in the demo below, the black side is forced to make a move in the subCorner because its mobility is only one. This enables the opponent to get the corner.

### Demo
![mobility at the end](https://user-images.githubusercontent.com/70576896/197096803-f2dd9ea7-37b4-446e-9e7b-25b56594c705.gif)

Thus, we decide to add four more features, including the number of opponent mobility count, the possibility of opponent moves towards edges, the possibility of opponent moves towards X squares and the possibility of opponent moves towards C squares, to attempt to improve the performance. Overall, the calculation time of Approximate Q-Learning is very short, which might solve the time limitation problem to some extent. Despite the benefit it brings, there are some drawbacks, that are it needs long time for training and the feature selection has significant impacts on the performance.

#### Competition results: Position - 47/88 | Percentile - 53% | ELO - 9839.38
![q learning](https://user-images.githubusercontent.com/70576896/197121490-37dc2131-ebd4-4722-b53d-bfbf1d7cfa6a.png)


#### Strategy summary

| Pros | Cons |
|-----------------|:-------------|
| The calculation time is very short | Uncertain feature selection |
| It's learning-based. | Long training time |
----



## Our third Agent - Monte Carlo tree search (Final Agent)
----

To improve our MCT agent, we first apply techniques that were used in other agents to reduce the size of available actions. Besides, we are simulating the next state to see whether the opponent will be able to put on corners, if so, we will also discard that action if possible. With these techniques, the searching can be efficiently pruned and help reduce the simulation time.
```python
    temp_actions = copy.deepcopy(actions)
    for action in actions:
        tempState = copy.deepcopy(gameState)
        tempNextState, _ = self.ExcuteSelfAction(tempState, action)
        corners_rival = self.list_intersection(list(self.GetRivalActions(tempNextState)), CORNER)
        if len(corners_rival) > 0:
            actions.remove(action)
     if len(actions) == 0:
        actions = temp_actions

```

Since the original MCT search uses a random sampling of the moves of two players, it will be definitely different with what is in the real match. As inspired with different level of priority of the squares, we are trying to make the MCT sampling process more intelligent. Instead of simulating with the random move, we refer to a table of priority move picks as found in "Analysis of Monte Carlo Methods in Othello" by Ryan Archer, called Roxanne Priority Table.
![Roxanne](https://user-images.githubusercontent.com/70576896/197131435-98a15fa1-aca9-4431-8411-df90b3b3eca4.jpg)

Therefore, by using Roxanne Priority Table we are implementing a randomization with higher possibility in the real match. Also, by shuffling the priority list each time, we are able to get a more general and successful simulation.
```python
    # Make a move by Roxanne priority
    def Move_Roxanne(self, actions):
        action = random.choice(actions)
        for move_list in ROXANNE_TABLE:
            random.shuffle(move_list)
            for move in move_list:
                if move in actions:
                    action = move
        return action

    # SIMULATION
    length = 0
    while not self.GameEnd(state):
        if time.time() - startTime >= TIME_LIMIT:
            return solution
        length += 1
        curr_action = self.Move_Roxanne(new_actions)

        next_state, next_score = self.ExcuteSelfAction(state, curr_action)
        rival_best_state, _ = rivalMove(next_state)
        new_actions = self.GetSelfActions(rival_best_state)
        state = rival_best_state
    
    reward = self.CalReward(state)
```

By competing between the new MCT agent with the old one, it significantly improves with the winning rate as around 80%. Demo below represents a match between the new MCT agent and itself.

### Demo
![MCT vs MCT](https://user-images.githubusercontent.com/70576896/197051019-b78593e2-c67f-4ba3-8064-0cce4add2ac7.gif)

#### Competition results: Position - 35/88 | Percentile - 40% | ELO - 10207.40
![MCT](https://user-images.githubusercontent.com/70576896/197124286-50916005-e246-4385-9345-8c3731d756e6.jpg)


#### Strategy summary

| Pros | Cons |
|-----------------|:-------------|
| Smaller size of expanded tree | Potentially time-consuming / too greedy|
| Better fixed policy for players simulation     |  Normal reward evaluation         |


