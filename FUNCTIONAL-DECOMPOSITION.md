# **BLACK BOX** 
 A **black box** is a device, system or object which can be viewed in terms of its inputs and outputs, without any knowledge of its internal workings.Normally, inputs and outputs are given in the form of Energy, Material and Data.
![BLACK BOX](https://user-images.githubusercontent.com/54302910/64765784-69cc0380-d562-11e9-9abd-ce4c8624a499.png)

|**SL.NO**|**INPUT**|**OUTPUT**|
|--|--|--|
|1.|Electrical Energy|Sound Energy|
|2.||Light Energy|
|3.||Kinetic Energy|  
|4.|Setting Time|Display of Seconds|
|5.||Display of Minutes|
|6.||Display of Hours| 
# **Functional decomposition of digital clock** 

* Input of electrical energy.
* Receiving program command from Arduino 
* Oscillation of pendulum
* Display of minutes 
* Display of seconds
* Display of hours
* Indicate time after every hour
* Stability of base
* Receiving electrical energy  

# **FUNCTIONAL TREE**
* **Time Setting**
1. Display of minutes.
2. Display of seconds.
3. Display of hours

* **Energy**
1. Input of electrical energy
2. Receiving electrical energy
3. Sound energy
4. Light energy

* **Others**
1. Stability of base
2. Oscillation of pendulum
3. Indicate time after every hour

![FUNCTIONAL TREE](https://user-images.githubusercontent.com/54302910/64886668-59ac4500-d684-11e9-9ff6-dea0117f4d86.png)

# **GLASS BOX**
 
 **Glass box** is a style of testing that considers the inputs, the outputs, and the relationships specified between them, together with knowledge of the internal structure or processing.
![GLASS BOX](https://user-images.githubusercontent.com/54302910/64883128-4a28fe00-d67c-11e9-9e11-b4a535ae45ac.png)

# **USER MACHINE INTERACTION**

|**SI.NO**|**USER ACTION**|**MACHINE BEHAVIOUR**|
|--|--|--|
|1|Switch on|program runs|
|||Motor runs|
|||Sensor senses|
|||Digits start changing|
|2|Switch off|Run time in background and show the exact time at start|
