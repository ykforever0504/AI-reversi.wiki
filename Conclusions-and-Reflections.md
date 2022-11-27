# Challenges

> * Limit time for computing the next step and it’s hard to find the best action using online planning, although the cut tree strategies are used.
>
> * The final simulation of the opponent's position using the method although improved, but is still a random method, with strong uncertainty, resulting in the algorithm to get the best solution does not match the reality.
>
> * Feature selection is very arbitrary and weight is not certain. We need to experiment more, but we don’t have time.
>
> * We have limited knowledge and skills of Reversi and therefore lack sufficient hard code.

# Conclusions

In conclusion, our team tried three basic  methodologies to work out the Reversi game - BrFS, Approximate Q-learning and MCTS.

We use random strategy to simulate the opponent's moves, and use BrFS to traverse all possible states to find the action that gives us the highest score. Theoretically, the solution found is optimal, but in reality, because of the large number of states traversed in the first stage, it is difficult to find the optimal solution within the time limit, and we end up using random action instead, making the model useless. So we added some auxiliary strategies to reduce some thinking time, such as tricks to occupy the best positions like corner and discard the worst positions like subCorner.  Another point is that even if the computation time is sufficient, using random strategy to simulate the opponent's moves is very likely to be inconsistent with the opponent's brilliant policy. The solution calculated in this way is not optimal.

In the case of poor improvement, we decided to use Q-learning, which is suitable for all scenarios, because the computational complexity cannot be too high, and we can only choose approximate Q-learning as the strategy. We selected relatively representative features, but the test results were not very desirable, and added some very important features, such as mobility, but despite this, the winning rate did not improve significantly. This should be due to the fact that feature selection is very arbitrary and there are no criteria for evaluating the strengths and weaknesses of features, nor is there a standard for the weight of each feature, leading us to wonder how to improve it to achieve good results.

We selected relatively representative features, but the test results were not very desirable. Thus, we try to add some very important features, such as mobility. However, even though making such improvement, we appear not to increase the winning rate significantly. This should be due to the fact that feature selection is very arbitrary and there are no criteria for evaluating the strengths and weaknesses of features, nor is there a standard for the weight of each feature, leading us to wonder how to improve it to achieve good results.

So we switch to the MCTS strategy, which is very suitable for this problem. We found that MCTS is a MDP model, which is very suitable for the current scenario where the opponent's transition is uncertain, and can achieve a higher number of pieces by pursuing a higher score. After testing, we found that the performance of MCTS is indeed higher than the other two, but there is still a timeout phenomenon, so we pruned the select part again and achieved a less significant improvement. Finally, we used the Roxanne table to simulate the moves of both sides more realistically and reduce the uncertainty caused by the common random strategy.

In the process of exploring this project, we implemented the AI algorithms we learned in class step by step, and understood the principles of these algorithms more thoroughly, as well as the applicability of each algorithm, its advantages and disadvantages, and ways to improve them.  In the future, we will improve the reward method and pruning technique in MCTS. In addition, we learned the importance of effective communication in the team, and how to cooperate more efficiently in the future.