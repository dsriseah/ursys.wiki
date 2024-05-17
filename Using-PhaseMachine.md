PhaseMachine is an URSYS class that implements a sequence of operations using hooks. It's similar conceptually to a simple state machine, an "action hook" system, or "run levels" in unix-like systems. Originally, it was used for **application lifecycle management**, as seen below: 

![image](https://github.com/dsriseah/ursys/assets/11952933/65850712-79b7-4828-a081-dfcc77d31534)

PhaseMachine can also be used for managing any kind of **application loop** that involves code stages to be run in a very particular order.
