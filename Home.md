Welcome to the String-Genetic-Algorithm wiki!

# Introduction
This program uses a genetic algorithm to evolve a random string into "Hello world!". It was created in C++ for Visual Studio 2015.

# Code
### Classes
I created two classes, namely the Population class and Citizen class, for the purpose of the genetic algorithm. The Citizen class defines each citizen of a population through each of their solutions and fitness. It is stored in Citizen.h.

The Population class defines the population that holds every citizen of a generation, where the population is defined as 
    
    std::vector<Citizen> Population;

in Population.h.

All the functions used are declared in the Population class, and defined in Population.cpp.

# Future Improvements
For now, the solutions guessed by citizens all have the same lengths as the target string. I am planning to make it such that the solutions are of variable lengths.