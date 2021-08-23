# Table of Contents

1. [Project Description]()
2. [Project Work]()
3. [Future Work]()
5. [Project Status]()
4. [Work Timeline]()

# Project Description

Mentors: [Manos Kirtas](https://github.com/ManosMagnus), [Kostas Tsampazis](https://github.com/tsampazk)

## Introduction

Deepbots was originally developed as an easy interface between Reinforcement Learnign Algorithms as the simulator Webots. However, the current structure of Deepbots allows to easily extend the library to support evolutionary algorithms. The main aim of this project was to integrate the feature to support implementation of the Genetic Algorithm into Deepbots. 
In an evolutionary algorithm a population of agents are trained and mutated to solve a given task. At every episode the best agents are chosen to mutate in order to reach a good enough solution. We use [pygad](https://pygad.readthedocs.io/en/latest/) realise this integration into deepbots. The simulation of such an algorithm can be manifested in two forms:

* Single Robot Environtments - A single robot in webots can be used as proxy to play out the calculation of the fitness function of each gene present in the population. Thus, if the population size is 10, the fitness is calculated sequentially for each gene and for the calculation of the fitness function the agent interacts with the webots world which is played out in simulation  
* Multi Robot Environments - Multiple robots can be used to parellelize the calculation of the fitness for each gene, i.e. if the population size is 10, the environment has an equal number of robots arranged in any particular fashion, each one of which is used as an agent interacting with the Webots world to calculate the fitness of one of the 10 genes, thus speeding up the operation by a factor of 10. 

A `SupervisorEvolutionary` class is added to Deepbots to support evolutionary algorithms. A simple EmitterReceiver Scheme can be used for the communication between the supervisor and the robot in case of single robot environments. For multi-robot environments, we use an extended version of the EmitterReceiver Scheme wherein the supervisor communicates with each robot present in the world using separate channels and separate emitter-receiver pairs.

## PyGAD

PyGAD is a Genetic algorithms framework for python, which provides an array of different approaches made available through different levels of abstractions. A Genetic Algorithm can be instantiated as an instance of the pygad.GA class. The `pygad.GA` has different methods which handle the different stages of the genetic algorithm namely:

- Population Initialisation
- Calculation of fitness of each solution
- Parent Selection
- Crossover 
- Mutation

This class can further be supplied with the particular fitness function that the user wants to use and other parameters to specify crossover schemes, etc. This framework has been integrated into deepbots using a base class `SupervisorEvolutionary` which acts as a wrapper to the `pygad.GA` class.

## The CartPole problem
The [cartpole environment](https://github.com/aidudezzz/deepworlds/tree/dev/examples/cartpole) in [deepworlds]() is an extension of the classic [classic cartpole]() problem from [OpenAI]() gym to the Webots simulator. Most of the work done during the project was done by prototyping the code on the CartPole environment and later generalizing it. The example has been implemented in two forms:

- CartPole with discrete action space
- CartPole with continuous action space

The goal of the cartpole environment is to keep the pole on the cartpole upright. This is done by taking actions which move the cartpole to left or right and providing a reward of 1 for every time-step the pole is upright.

## Problems Faced

- The `pygad.GA.cal_pop_fitness()` function calculates the fitness for each solution in the population sequentially. This is not suitable for the multi robot implementation of the evolutionary algorithm since it doesn't allow parallelization of the calculation of the fitness function. To get around this, we plan to create a custom `GA_parallel` class which inherits from the `pygad.GA` class and parallelizes the calculation of the fitness of each gene present in the population using an extended version of the EmitterReceiver scheme of communication between the supervisor and the robots present in the Webots world
- The EmitterReceiver scheme by default used just one channel of communication between the supervisor and the robot present in the environment. This scheme has been developed keeping in mind a single robot case and breaks in case of multiple robots present in the environment since there's a problem of overlap of messages between last step and the current step as described [here](). We get around this by creating separate channels (i.e. separate emitter - receiver pairs for each robot). 


# Project Work

The following work was done during the course of Google Summer of Code (To Be Updated)

### Adding Changelog to Deepbots
- [PR #87 to deepbots - added changelog](https://github.com/aidudezzz/deepbots/pull/87)

###  Adding a multi-cartpole world to deepworld
- [PR #48 to deepworlds - Added multi-cartpole example](https://github.com/aidudezzz/deepworlds/pull/48)

### Adding SupervisorEvolutionary class to deepbots 
 - [PR #93 to deepbots - Added SupervisorEvolutinary class](https://github.com/aidudezzz/deepbots/pull/93)

### Deepworlds environment for evolutionary algorithm using single cartpole
- [PR #46 to deepworlds - Added Cartpole Evolutionary example](https://github.com/aidudezzz/deepworlds/pull/46)

### Deepworlds environment for evolutionary algorithm using multiple cartpoles
- [PR #49 to deepworlds - Added Multi Cartpole Evolutionary example]()

### Relevant Issues

- [Add Changelog in README]
- [Extend deepbots to support Evolutionary ALgorithms]

# Future Work

Future work can involve building other webots worlds supporting Evolutionary Algorithms

# Work Timeline

To Be Updated


