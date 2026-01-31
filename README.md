# Genetic Algorithm Engine

A pure Python implementation of a Genetic Algorithm designed to solve string-matching problems through simulated evolution.

## Project Components

* **logic.py**: Defines the core evolutionary mechanics. This module handles the population state, fitness scoring, and the recombination of genetic material.
* **run_genetics.py**: The entry point for the application. It handles user input, initializes the search space, and manages the iterative loop until the target sequence is resolved.

## Algorithmic Workflow

The engine follows a standard evolutionary heuristic:

* **Evaluation**: Calculates the fitness of each individual in a 100-member population.
* **Selection**: Filters the population to identify the top-tier candidates for reproduction.
* **Crossover**: Performs single-point crossover to combine the attributes of two parent strings into a new offspring.
* **Mutation**: Applies a stochastic 2% mutation rate to maintain genetic diversity and ensure the algorithm can escape local optima.

## Usage

Ensure you have a Python 3.x environment configured. Run the engine via the terminal:

python run_genetics.py
