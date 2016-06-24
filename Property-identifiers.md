Property identifier is a case insensitive string, identical to the display name of the property in the in-game property tuning window.

It is used as an argument to slider, toggle and key functions.

```python
steering_hinge = Besiege.GetBlock("STEERING HINGE 1")
steering_hinge.SetSliderValue("ROTATION SPEED", 0.5)
```

Incomplete table of blocks and their properties:

| Block               | Toggle                                         | Slider                                          | Action               |
|---------------------|------------------------------------------------|-------------------------------------------------|----------------------|
| WHEEL<br> LARGE WHEEL<br> POWERED COG | AUTOMATIC<br> TOGGLE MODE<br> AUTO-BRAKE       | SPEED                                           | FORWARDS<br> REVERSE |
| PISTON              | TOGGLE MODE                                    | SPEED                                           | EXTEND               |
| STEERING            |                                                | ROTATION SPEED                                  | LEFT<br> RIGHT       |
| STEERING HINGE      | LIMIT ANGLE                                    | ROTATION SPEED                                  | LEFT<br> RIGHT       |
| CONTRACTABLE SPRING | TOGGLE MODE                                    | STRENGHT                                        | CONTRACT             |
| EXPLOSIVE DECOUPLER |                                                |                                                 | EXPLODE              |
| SUSPENSION          |                                                | SPRING                                          |                      |
| SPINNING            |                                                | SPEED                                           |                      |
| GRABBER             | GRAB STATIC<br> GRAB STATIC ONLY<br> AUTO-GRAB |                                                 | DETACH               |
| SIMPLE ROPE + WINCH | START UNWOUND                                  | SPEED                                           | WIND<br>  UNWIND     |
| CIRCULAR SAW        |                                                | SPEED                                           |                      |
| DRILL               | AUTOMATIC<br> TOGGLE MODE<br> AUTO-BRAKE       | SPEED                                           |                      |
| CANNON              |                                                | POWER                                           | SHOOT                |
| SHRAPNEL CANNON     |                                                |                                                 | SHOOT                |
| FLAMETHROWER        | HOLD TO FIRE                                   | RANGE                                           | IGNITE               |
| WATER CANNON        | HOLD TO SHOOT                                  | POWER                                           | SHOOT                |
| ROCKET              |                                                | FLIGHT DURATION<br> THRUST<br> EXPLOSIVE CHARGE | LAUNCH               |
| FLYING SPIRAL       | AUTOMATIC<br> TOGGLE MODE<br> REVERSE          | FLYING SPEED                                    | SPIN                 |
| BALLOON             |                                                | BUOYANCY<br> STRING LENGTH                      |                      |
| BALLAST             |                                                | MASS                                            |                      |