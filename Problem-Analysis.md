# Challenges and analysis

In order to make better judgments, we should make sure we are aware of all the difficulties we are experiencing before we dig into a specific implementation of one method. In order to address these issues, we will first describe them in general for this project, then carefully analyse several solutions, and then discuss the strategies we have selected.

## Challenges
At the design phase of this project, we recognized several challenges listed as follows.
 
> * The approaches and information we can draw from the current game structure are few.
> * Each step of the player must be taken within 1 second.
> * Only fifteen seconds of initiation time before the game starts.
> * We need to find the most suitable action that get best score.
> * The action that can be taken each time depends on the current state of the opponent and your own state, so the action of each step is different and uncertain.
> * We need to complete in three weeks.

We need to follow the following criteria to design the technique.

> * We can't use the techniques that need much domain knowledge.
> * Calculating the next step shouldn't take too long.
> * Initial calculation time of offline planning should not be too long.
> * We had better to find optimal solutions.
> * We need to simulate each other's actions.
> * We need a technique to build prototypes quickly in limited time.

## Analysis of Techniques
In order to choose a suitable technique in this project, we critically evaluated several techniques.



| Method                              | Ease of Implementation | Computation Time     | Performance                        |
|-------------------------------------|:-----------------------|:---------------------|:-----------------------------------|
| Blind search algorithms             | Easy                   | Depends on algorithm | BrFS is optimal                    |
| Heuristic search algorithms         | Hard                   | Short                | Good if heuristic function is good |
| Classical planning                  | Hard                   | Short                | Not optimal                        |
| Value iteration or policy iteration | Easy                   | not computable       | Good if reward is good             |
| Monte Carlo Tree Search             | Easy                   | Medium               | Good                               |
| Reinforcement learning              | Easy                   | Short                | Good if feature selection is good  |
| Goal Recognition techniques         | Hard                   | Long                 | Good if logic is good              |
| Learning-based algorithms           | Hard                   | Long                 | Good if feature selection is good  |



> * Blind search algorithm is very easy to implement, and choosing an appropriate algorithm can get relatively good results.
> * Heuristic search algorithms is hard to define a suitable heuristic search algorithm in Reversi, since it must be in the cooperation of the opponent, otherwise it is difficult to define the piece of the flip.
> * Classical planning is less applicable to Reversi because it is difficult to abstract the situation, and secondly, the simulated action is not guaranteed to be optimal.
> * Value iteration or policy iteration is also not applicable to Reversi. Although Reversi can be seen as a probability model, the result of this model is based on the policy of all states, and the result of one time is at the 64th power of 3, which is totally unacceptable.
> * Monte Carlo Tree Search is easy to implement, and its limit is only time-limit, which can control the number of states, and its computation time is completely controllable.
> * Reinforcement learning is applicable to all situations.
> * Goal Recognition techniques need to recognize the operation of the opponent and prevent him from completing the operation, or to think based on the operation of the opponent and lead the opponent into the trap. This logic is very complex and requires a lot of data and knowledge that we do not have.
> * Learning-based algorithms needs to spend much time and many data, and the selection of features is very difficult.

## Design Decision

Based on the above analysis, we decide to choose three techniques that are suitable for Reversi: Blind search algorithm, Monte Carlo Tree Search and Reinforcement learning.

The Blind search algorithm selected is Breath First Search, as the cost in this scenario can be set as 1, the action it obtains could be optimal.

The approximation Q-learning is selected for Reinforcement learning, because all features are unrealistic and only some important ones can be selected from them.