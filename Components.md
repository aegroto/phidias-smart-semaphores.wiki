# Components

## Agents

### Road point
A road point is able to 'receive' cars and move them to another roadpoint.

### Goal road point
A road point that's able to receive cars, but doesn't move them anywhere. It has to be considered a 'container' of cars who've reached their destination.

### Semaphore
A road point which has a state (red, yellow, green). If it's red, it's not moving any of the cars it contains, otherwise it is.

## Sensors

### Car spawner
Randomly spawns cars in a given location. It's used to generate a car flow.

### Road state updater
Sends a signal to every roadpoint, telling to run its update loop. Signals semaphores to change their state as well.

### Congestion sensors updater
Periodically sends a signal to the main agent, at randomly varying intervals of time, with detection of low traffic or congestion on a given roadpoint. It's useful only if used on semaphores to change their behaviour.



