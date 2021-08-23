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
* Multi Robot Environments - Multiple robots can be used to parellelize the calculation of the fitness for each gene, i.e. if the population size is 10, th environment has an equal number of robots arranged in any particular fashion, each one of which is used as an agent interacting with the webots world to calculate the fitness of one of the 10 genes, thus speeding up the operation by a factor of approximately 10. 

A `SupervisorEvolutionary` class is added to Deepbots to support evolutionary algorithms. A simple EmitterReceiver Scheme can be used for the communication between the supervisor and the robot in case of single robot environments. For multi-robot environments, we use an extended version of the EmitterReceiver Scheme wherein the supervisor communicates with each robot present in the world using separate channels and separate emitter-receiver pairs.

## PyGAD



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


