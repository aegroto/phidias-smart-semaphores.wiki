# Samples

## smart_city.py

### Description

A simple example with two road points (A, B) connected by two semaphores (Sem1, Sem2). A sensor updater is acting on the semaphore, setting them in 'standby' (yellow state) if there's no congestion in both of the crossroads.

The path cars follow is: A -> Sem1 -> Sem2 -> B

To execute the simulation, use simulate(CONGESTION_LEVEL), where CONGESTION_LEVEL is a floating point number in the interval [0, 1], indicating the probability that a sensor detects congestion on any of the crossroads. It's possible to stop the simulation while freezing the agents and their knowledge bases at their current state using stop(). The simulation stops automatically after 60 seconds.

By default, the road state is updated every 0.3 seconds. Semaphores change their state every 10 ticks (3 seconds).

Every 0.1 seconds, there's a 15% probability that a car spawns at A.

The congestion sensors activate on a interval between 2 and 5 seconds. The time interval is randomized each time. For safety reasons, when they're initialized, they always suppose that both semaphores are congested. 

### Experimental results

#### Congestion: 0.0 ####
1) Cars extracted from B: 115
2) Cars extracted from B: 80
3) Cars extracted from B: 118

#### Congestion: 0.2 ####
1) Cars extracted from B: 95
2) Cars extracted from B: 84
3) Cars extracted from B: 82

#### Congestion: 0.4 ####
1) Cars extracted from B: 80
2) Cars extracted from B: 85
3) Cars extracted from B: 92

#### Congestion: 0.5 ####
1) Cars extracted from B: 91
2) Cars extracted from B: 78
3) Cars extracted from B: 97

#### Congestion: 0.6 ####
1) Cars extracted from B: 100
2) Cars extracted from B: 91
3) Cars extracted from B: 79

#### Congestion: 0.8 ####
1) Cars extracted from B: 78
2) Cars extracted from B: 89
3) Cars extracted from B: 97

#### Congestion: 1.0 ####
1) Cars extracted from B: 95
2) Cars extracted from B: 83
3) Cars extracted from B: 90

#### Congestion sensors disabled ####
1) Cars extracted from B: 89
2) Cars extracted from B: 87
3) Cars extracted from B: 87