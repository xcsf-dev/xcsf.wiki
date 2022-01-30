Welcome to the XCSF wiki! Please feel free to help improve these pages.

*******************************************************************************

## Overview

XCSF is [rule-based](https://en.wikipedia.org/wiki/Rule-based_machine_learning) and maintains a population of classifiers where each classifier *cl* consists of:

- a condition component *cl.C* that determines whether the rule matches input ***x***
- an action component *cl.A* that selects an action *a* to be performed for a given ***x***
- a prediction component *cl.P* that computes the expected payoff for performing *a* upon receipt of ***x***

XCSF thus generates rules of the general form:

IF *matches &larr; cl.C(****x****)* THEN perform action *a &larr; cl.A(****x****)* and EXPECT payoff ***p*** *&larr; cl.P(****x****)*.

For each step within a learning trial, XCSF constructs a match set [M] composed of classifiers in the population set [P] whose *cl.C* matches ***x***. If [M] contains fewer than *&theta;*<sub>mna</sub> actions, a covering mechanism generates classifiers with matching *cl.C* and random *cl.A*.

For each possible action *a<sub>k</sub>* in [M], XCSF estimates the expected payoff by computing the fitness-weighted average prediction *P*(*a<sub>k</sub>*). That is, for each action *a<sub>k</sub>* and classifier prediction *p<sub>j</sub>* in [M], the system prediction *P<sub>k</sub> = &sum;<sub>j</sub> F<sub>j</sub>p<sub>j</sub> / &sum;<sub>j</sub>F<sub>j</sub>*.

A system action is then randomly or probabilistically selected during exploration, and the highest payoff action *P<sub>k</sub>* used during exploitation. Classifiers in [M] advocating the chosen action are subsequently used to construct an action set [A]. The action is then performed and a scalar reward *r* &isin; &real; received, along with the next sensory input.

Upon reaching a terminal state within the environment (as is always the case in single-step problems), each classifier *cl<sub>j</sub>* &isin; [A] has its experience incremented and fitness, error, and set size *as* updated using the Widrow-Hoff [delta rule](https://en.wikipedia.org/wiki/Delta_rule) with learning rate *&beta;* &isin; [0,1] as follows.

- Error: *&epsilon;<sub>j</sub> &larr; &epsilon;<sub>j</sub> + &beta;* (| *r* &minus; *p<sub>j</sub>* | &minus; *&epsilon;<sub>j</sub>*)
- Accuracy: *&kappa;<sub>j</sub>* =
    * 1 if *&epsilon;<sub>j</sub> < &epsilon;<sub>0</sub>*
    * *&alpha;* ( *&epsilon;<sub>j</sub> / &epsilon;<sub>0</sub>* )<sup>&minus;*&nu;*</sup> otherwise.
<br>With target error threshold *&epsilon;<sub>0</sub>* and accuracy offset *&alpha;* &isin; [0,1], and slope *&nu;*.
- Relative accuracy: *&kappa;<sub>j</sub>'* = (*&kappa;<sub>j</sub> &middot; num<sub>j</sub>*) / *&sum;<sub>j</sub> &kappa;<sub>j</sub> &middot; num<sub>j</sub>*
<br>Where classifiers are initialised with numerosity *num* = 1.
- Fitness: *F<sub>j</sub> &larr; F<sub>j</sub> + &beta;*(*&kappa;<sub>j</sub>' &minus; F<sub>j</sub>*)
- Set size estimate: *as<sub>j</sub> &larr; as<sub>j</sub> + &beta;*(|[A]| &minus; *as<sub>j</sub>*)

Thereafter, *cl.C*, *cl.A*, and *cl.P* are updated according to the representation adopted.

The [evolutionary algorithm](https://en.wikipedia.org/wiki/Evolutionary_algorithm) (EA) is applied to classifiers within [A] if the average time since its previous execution exceeds *&theta;*<sub>EA</sub>. Upon invocation, the time stamp *ts* of each classifier is updated. Two parents are chosen based on their fitness via [roulette wheel selection](https://en.wikipedia.org/wiki/Fitness_proportionate_selection) (or [tournament](https://en.wikipedia.org/wiki/Tournament_selection)) and *&lambda;* number of offspring are created via [crossover](https://en.wikipedia.org/wiki/Crossover_(genetic_algorithm)) with probability *&chi;* and [mutation](https://en.wikipedia.org/wiki/Mutation_(genetic_algorithm)) with probability *&mu;*.

Offspring parameters are initialised by setting the error and fitness to the parental average, and discounted by reduction parameters for error *&epsilon;<sub>R</sub>* and fitness *F<sub>R</sub>*. Offspring *exp* and *num* are set to one. If subsumption is enabled and the offspring are subsumed by either parent with sufficient accuracy (*&epsilon;<sub>j</sub>* &lt; *&epsilon;<sub>0</sub>*) and experience (*exp<sub>j</sub> &gt; &theta;*<sub>sub</sub>) it is not included in [P]; instead the parents' *num* is incremented.

The resulting offspring are added to [P] and the maximum (micro-classifier) population size *N* is enforced by removing classifiers selected via roulette with the deletion vote.

The deletion vote is set proportionally to the set size estimate *as*. However, the vote is increased by a factor *F̅ / F<sub>j</sub>* for classifiers that are sufficiently experienced (*exp<sub>j</sub> &gt; &theta;*<sub>del</sub>) and with small fitness (*F<sub>j</sub> &lt; &delta;F̅*) where *F̅* is the [P] mean fitness, and typically *&delta;* = 0.1. Classifiers selected for deletion have their (micro-classifier) *num* decremented, and in the event that *num* < 1, are removed from [P].

In multi-step problems, the previous action set [A]<sub>-1</sub> is updated after each step using a *&gamma;* &isin; [0,1] discounted reward (similar to [*Q*-learning](https://en.wikipedia.org/wiki/Q-learning)) and the EA may be run therein.

![Schematic](https://github.com/rpreen/xcsf/blob/master/doc/schematic.png)

A schematic illustration of XCSF is shown above. For supervised learning, a single (dummy) action can be used such that [A] = [M] and the system prediction made directly accessible to the environment.
                                                                                                 
A number of interacting pressures have been identified. A set pressure provides more frequent reproduction opportunities for more general rules. In opposition is a fitness pressure which represses the reproduction of inaccurate and over-general rules. Many forms of *cl.C*, *cl.A*, and *cl.P* have been used for classifier knowledge representation since the original ternary conditions, integer actions, and scalar predictions. Some of these are implemented here.

*Related Literature:*

* S. W. Wilson (1995) [Classifier fitness based on accuracy](https://doi.org/10.1162/evco.1995.3.2.149)
* S. W. Wilson (2001) Function approximation with a classifier system
* S. W. Wilson (2002) [Classifiers that approximate functions](https://doi.org/10.1023/A:1016535925043)
* M. V. Butz (2006) [Rule-based evolutionary online learning systems](https://doi.org/10.1007/b104669)
* R. J. Urbanowicz and J. H. Moore (2009) [Learning classifier systems: A complete introduction, review, and roadmap](https://doi.org/10.1155/2009/736398)
* L. Bull (2015) [A brief history of learning classifier systems: From CS-1 to XCS and its variants](https://doi.org/10.1007/s12065-015-0125-y)
* R. J. Urbanowicz and W. N. Browne (2017) [Introduction to learning classifier systems](https://doi.org/10.1007/978-3-662-55007-6)

*******************************************************************************

## Features

This project implements both [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning) via the updating of match set predictions directly and [reinforcement learning](https://en.wikipedia.org/wiki/Reinforcement_learning) via the updating of action set predictions with an environment reward. All mutation rates self-adapted.

### Python Library

See example [notebooks](../tree/master/python/notebooks) and [Python Library API](wiki/Python-Library-Usage).

### Conditions

* Always matching dummy conditions
* Hyperrectangles
* Hyperellipsoids
* Neural networks
* GP trees
* Dynamical GP graphs
* Ternary bitstrings (binarises inputs)
* Both conditions and actions in single dynamical GP graphs
* Both conditions and actions in single neural networks

### Actions

* Integers
* Neural networks

### Predictions

* Piece-wise constant
* Linear least squares
* Quadratic least squares
* Linear recursive least squares
* Quadratic recursive least squares
* Stochastic gradient descent neural networks