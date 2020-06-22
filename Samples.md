# Samples

## smart_city.py

### Description

A simple example with two road points (A, B) connected by two semaphores (Sem1, Sem2). A sensor updater is acting on the semaphore, setting them in 'standby' (yellow state) if there's no congestion in both of the crossroads.

The path cars follow is: A -> Sem1 -> Sem2 -> B

### Execution

First thing run the program using `python3 smart_city.py`. There are two procedures available to run the simulation:

___

`simulate_without_sensors(STATE_UPDATE_TIME_INTERVAL, SEM_STATE_CHANGE_TICKS, CAR_SPAWN_INTERVAL, CAR_SPAWN_PROBABILITY, SIMULATION_TIME)`:

STATE_UPDATE_TIME_INTERVAL: Time interval between each movement of the cars (float, in seconds).

SEM_STATE_CHANGE_TICKS: Number of state updates (see the previous parameter) between each semaphore's state change (integer)

CAR_SPAWN_INTERVAL: Time interval between each car spawn attempt (float, in seconds)

CAR_SPAWN_PROBABILITY: Probability that a car successfully spawns during each attempt (float, between 0 and 1)

SIMULATION_TIME: Duration of the whole simulation (float, in seconds)

___

`simulate_with_sensors(STATE_UPDATE_TIME_INTERVAL, SEM_STATE_CHANGE_TICKS, CAR_SPAWN_INTERVAL, CAR_SPAWN_PROBABILITY, SIMULATION_TIME, MIN_SENSORS_DETECT_TIME_INTERVAL, MAX_SENSORS_DETECT_TIME_INTERVAL, CONGESTION_LEVEL)`:


use simulate(CONGESTION_LEVEL), where CONGESTION_LEVEL is a floating point number in the interval [0, 1], indicating the probability that a sensor detects congestion on any of the crossroads. It's possible to stop the simulation while freezing the agents and their knowledge bases at their current state using stop(). The simulation stops automatically after 60 seconds.

By default, the road state is updated every 0.3 seconds. Semaphores change their state every 10 ticks (3 seconds).

Every 0.1 seconds, there's a 15% probability that a car spawns at A.

The congestion sensors activate on a interval between 2 and 5 seconds. The time interval is randomized each time. For safety reasons, when they're initialized, they always suppose that both semaphores are congested. 

### Experimental results
