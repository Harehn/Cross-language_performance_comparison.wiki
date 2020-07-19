# Introduction
The idea of the algorithm follows from natural selection. The fitness of a specimen defines how it will pass on its gene (Often represented by a binary string) to the next generation. A small proportion of the initial/previous population will breed to create a new population. Over the course of this breeding, there will be crossover (new gene by mixing 2 or more genes) and mutation (inversion of random N bits).

# Algorithm

1. ### Initial population
Start with a certain population. If this is the initial population, one of the ways of generating it can be either mutation of a default specimen. Another way would be breeding 2 standard specimens. Of course, we can also create a random population. We can also start with one default specimen for all the spots.

2. ### Selection (select 2 or N fittest from the population with highest fitness function)
This is quite straightforward. However, a change in the fitness function may lead to unexpected results. 
We could possibly train a population to lose at a certain activity if the fitness function is (purposefully or not) set that way.

3. ### Create New population with crossover and mutation
    1. Crossover
Refers to the breeding section to distribute genes.

    1. Mutation

Mutation rate and mutation amount can lead to different amount of fluctuations in the fitness of the population.
A larger mutation rate and amount can lead to better or worse convergence.

_One method of doing this would be having the mutation happening after the crossover. An alternate way would be applying mutation to the population after the crossover._

4. ### Next Generation
Go back to step one if you want to keep training the specimens. Sometimes, the trend will not immediately converge. Depending on the fitness function, the algorithm may favor specimens with more stable results or immediate winnings over long term goals.

# Variables
Here are the variables you can tweak to get different results
1. Fitness function
    1. Weights of different actions/results
    1. Number of repetitions to ascertain success percentage in a random environment
1. Population size
1. Mutation amount
1. Mutation probability
1. Breeding method
1. Crossover method

For example, [A game of blackjack](https://github.com/Harehn/Basics/wiki/A-game-of-blackjack)