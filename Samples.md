# Samples

## smart_city.py

### Description

A simple example with two road points (A, B) connected by two semaphores (Sem1, Sem2). A sensor updater is acting on the semaphore, setting them in 'standby' (yellow state) if there's no congestion in both of the crossroads.

The path cars follow is: A -> Sem1 -> Sem2 -> B

### Execution

First thing run the program using `python3 smart_city.py`. There are two procedures available to run the simulation:

___

`simulate_without_sensors(STATE_UPDATE_TIME_INTERVAL, SEM_STATE_CHANGE_TICKS, CAR_SPAWN_INTERVAL, CAR_SPAWN_PROBABILITY, SIMULATION_TIME)`:

**STATE_UPDATE_TIME_INTERVAL:** Time interval between each movement of the cars (float, in seconds).

**SEM_STATE_CHANGE_TICKS:** Number of state updates (see the previous parameter) between each semaphore's state change (integer)

**CAR_SPAWN_INTERVAL:** Time interval between each car spawn attempt (float, in seconds)

**CAR_SPAWN_PROBABILITY:** Probability that a car successfully spawns during each attempt (float, between 0 and 1)

**SIMULATION_TIME:** Duration of the whole simulation (float, in seconds)

___

`simulate_with_sensors(STATE_UPDATE_TIME_INTERVAL, SEM_STATE_CHANGE_TICKS, CAR_SPAWN_INTERVAL, CAR_SPAWN_PROBABILITY, SIMULATION_TIME, MIN_SENSORS_DETECT_TIME_INTERVAL, MAX_SENSORS_DETECT_TIME_INTERVAL, CONGESTION_LEVEL)`:

**STATE_UPDATE_TIME_INTERVAL:** as above

**SEM_STATE_CHANGE_TICKS:** Same as above

**CAR_SPAWN_INTERVAL:** Same as above

**CAR_SPAWN_PROBABILITY:** Same as above

**SIMULATION_TIME:** Same as above

**MIN_SENSORS_DETECT_TIME_INTERVAL:** Minimum time between each congestion detection (float, in seconds)

**MAX_SENSORS_DETECT_TIME_INTERVAL:** Maximum time between each congestion detection (float, in seconds)

**CONGESTION_LEVEL:** Probability that a crossroad results congested (float, between 0 and 1)

For safety reasons, when they're initialized, congestion sensors always suppose that both crossroads are congested. After every detection, the next one will  

### Experimental results

simulate_with_sensors(0.2, 50, 0.1, 0.2, 60, 2.0, 5.0, 0.2)

1) Cars extracted from B: 116
2) Cars extracted from B: 99
3) Cars extracted from B: 128
4) Cars extracted from B: 125

simulate_with_sensors(0.2, 50, 0.1, 0.2, 60, 2.0, 5.0, 0.5)

1) Cars extracted from B: 95
2) Cars extracted from B: 124
3) Cars extracted from B: 108
4) Cars extracted from B: 132

simulate_with_sensors(0.2, 50, 0.1, 0.2, 60, 2.0, 5.0, 0.8)

1) Cars extracted from B: 91
2) Cars extracted from B: 88
3) Cars extracted from B: 114
4) Cars extracted from B: 116

simulate_without_sensors(0.2, 50, 0.1, 0.2, 60)

1) Cars extracted from B: 106
2) Cars extracted from B: 107
3) Cars extracted from B: 97
4) Cars extracted from B: 116
