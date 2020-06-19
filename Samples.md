# Samples

## smart_city.py

A simple example with two road points (A, B) connected by two semaphores (Sem1, Sem2). A sensor updater is acting on the semaphore, setting them in 'standby' (yellow state) if there's no congestion in both of the crossroads.

To execute the simulation, use simulate(). It's possible to stop the simulation while freezing the agents and their knowledge bases at their current state using stop(). The simulation stops automatically after 60 seconds.

 