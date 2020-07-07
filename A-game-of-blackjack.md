# The Game
Blackjack is a simple card game where you have to draw cards and get a higher score than your opponent without going bust(going over 21). Usually the dealer has a slightly different rule applied but we will ignore him. So each card has its respective value; the face card has a value of 10; the ace has either the value of 1 or 11 where the value assigned will try to be higher without going bust.

# The Agents
## Human
Control is handed over to the user. Two options: hit or hold. Once you hold, you cannot hit again
## Random Agent
This is a simple agent(for fear of ambiguity, we won't call it an AI). At any given turn, it will choose at random(50-50 chance) to either hit or hold. Of course, once the hold action is taken, no further decisions is required.
### Superfluous precaution
Once the game detects that a player has held, their turn is automatically passed. However, for extra measure, any agent when making a decision is forced to hold if the hold action has been taken the turn before. This is reset at the start of a new game.
### Improvement
The aim of this project is not to create a good random agent but one can easily make it better by setting the chance of hit-vs-hold as the variable to be changed.
## The Actual AI
### The idea
By keeping track of the values of the cards in the deck, the expected value of the cards can be determined. Then, we can calculate if the expected value will make us go bust or not. From that we decide to hit or hold. 

_Confidence_ : We might want to draw cards even if the expected value is 1 or 2 points extra or maybe we don't want to go bust and decide to hold even if the expected value is 2 points less than the value need to bust. This is the **variable to be changed**.
### Implementation
The implementation for this AI is through the genetic algorithm. One of the problems during implementation was the lack of convergence, while using `random.random()` to get floats. Using `random.randInt(a,b)` and then scaling it accordingly solved this issue.
### The variables
There are a lot of variables that when changed had an impact
1. **Values of draws**
> We can assign values to draws(and even losses) to change the perceived fitness. However, it is difficult to aim for draws in such a random game. This is especially true when we are not perceiving our opponents hand.
2. **Population Size**
> This mostly affects generations needed for convergence
3. **Number of games played per specimen**
> This is a trade off of the accuracy of the fitness function against the time taken. Too few games lead to similar results for different confidence values. This can also lead to fit specimens to die too quickly.
4. **Mutation amount**
5. **Mutation chance**
6. **Crossover function**
7. **Default population**

# Improvements
1. Not drawing when you already won.
2. Let the margin of victory or the final hand value affect the fitness function
3. Implement a tournament style playoff to determine the fittest.
3. Make the AI train against different types of players.

For more on Genetic Mutation go [here](https://github.com/Harehn/Basics/wiki/Genetic-algorithm)