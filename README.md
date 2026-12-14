#Elevator Sim

## Usage 

```
make
./elevator_sim <number of floors> <number of elevators>
```

## Scheduling with Rotating Bitsets

The simulation advances in discrete **ticks**. On each tick, every elevator moves one step or services its current floor.

Most elevator schedulers keep a sorted queue of floors to visit. We use **three bitsets per elevator** instead, with one bit per floor. Setting, clearing and testing a bit are O(1). Finding the next stop is a call to `find_first`. That call scans the set one machine word at a time, so for a building with a fixed number of floors it is effectively constant time.

## The three sets

Each elevator keeps its pending stops split across three sets:

| Set          | Contains                                                                  | Served                  |
|--------------|---------------------------------------------------------------------------|-------------------------|
| **Ahead**    | Stops in the current direction of travel, still in front of the elevator  | On this sweep           |
| **Opposite** | Stops requested in the opposite direction                                 | On the return sweep     |
| **Behind**   | Stops in the current direction, but already passed                        | On the sweep after that |

## Rotation

The elevator always heads for the nearest set bit in **Ahead**. When **Ahead** is empty, the current sweep is finished, so the elevator reverses and the sets rotate:

- **Opposite** becomes the new **Ahead**
- **Behind** becomes the new **Opposite**
- the empty **Ahead** becomes the new **Behind**

The rotation only swaps three indices (or pointers), so no bits are copied.

## Adding stops

Adding a stop is just setting one bit in the right set. Requests have to be placed carefully, though: when a passenger is picked up, the pickup floor goes into the set that makes the elevator reach it **before** the drop-off floor. Otherwise it could arrive at the destination before collecting the passenger.

## Memory

This design also keeps memory use low and predictable. All elevators live in one contiguous array, and each one's stops fit in fixed-size bitsets. Unlike a `std::vector` or `std::deque`, nothing grows, reallocates or touches the heap during the simulation.

!(./Ev1.png)[""]

!(./Ev2.png)[""]

!(./Ev3.png)[""]
