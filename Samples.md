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

To be inserted

## smart_city_asynchronous_proportional.py

### Description
A modification of smart_city.py where semaphores sensors' congestion detection probabilities can be set different.

### Execution
Same as above, but the **CONGESTION_LEVEL** parameter is replaced by two independent parameters **P1SENS_CONGESTION_PROB** and **P2SENS_CONGESTION_PROB**

### Experimental results

To be inserted

## smart_city_asynchronous_thresholded.py

### Description
A modification of smart_city.py where semaphores sensors' congestion detection probabilities still depend on the parameter CONGESTION_LEVEL, but each of them varies during time in the interval [0, CONGESTION_LEVEL].

### Execution
Same as above, but the **CONGESTION_LEVEL** parameter represents a threshold for the probability that each sensor detects congestion.

### Experimental results

simulate_with_sensors(0.2, 100, 0.1, 1.0, 60, 2.0, 5.0, 0.1)

1) 291
2) 292
3) 284

simulate_with_sensors(0.2, 100, 0.1, 1.0, 60, 2.0, 5.0, 0.5)

1) 222
2) 194
3) 291

simulate_with_sensors(0.2, 100, 0.1, 1.0, 60, 2.0, 5.0, 0.9)

1) 228
2) 292
3) 256

simulate_without_sensors(0.2, 100, 0.1, 1.0, 60)

1) 192
2) 191
3) 195

---

simulate_with_sensors(0.2, 50, 0.1, 1.0, 60, 2.0, 5.0, 0.1)

1) 265
2) 259
3) 278

simulate_with_sensors(0.2, 50, 0.1, 1.0, 60, 2.0, 5.0, 0.5)

1) 287
2) 241
3) 232

simulate_with_sensors(0.2, 50, 0.1, 1.0, 60, 2.0, 5.0, 0.9)

1) 270
2) 276
3) 194

simulate_without_sensors(0.2, 50, 0.1, 1.0, 60)

1) 193
2) 196
3) 193

------

simulate_with_sensors(0.2, 20, 0.1, 1.0, 60, 2.0, 5.0, 0.1)

1) 281
2) 281
3) 251

simulate_with_sensors(0.2, 20, 0.1, 1.0, 60, 2.0, 5.0, 0.5)

1) 258
2) 249
3) 234

simulate_with_sensors(0.2, 20, 0.1, 1.0, 60, 2.0, 5.0, 0.9)

1) 195
2) 240
3) 234

simulate_without_sensors(0.2, 20, 0.1, 1.0, 60)

1) 194
2) 197
3) 195