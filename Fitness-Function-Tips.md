# Fitness Function Tips #

Some ideas regarding how to optimize fitness functions, or how to obtain specific behaviours, are listed here :

## Efficiency ##

* Check if the fitness of individuals isn't already available in order not to have to compute it again (only works for a fixed and deterministic fitness function, i.e. no co-evolution, whether cooperative or competitive, no random sampling of fitness cases, etc).
* Age-Layered mechanism (cf. *Estimating the Advantage of Age-Layering in Evolutionary Algorithms*) by which individuals are evaluated on a small subset of fitness cases, and only those that perform well are evaluated on more fitness cases.

## Multi-Objectives ##

* Combined objectives in the fitness function, organized in a lexicographic order (i.e. whatever the fitness value for one objective, its relative importance to other objectives is fixed, cf. first occurence of the Sorting Networks problem in *Genetic Programming III*).
* Combined objectives in the fitness function, with secondary objectives turned on only after a threshold has been reached for the primary objective (cf. *Genetic Programming I*, page 468).