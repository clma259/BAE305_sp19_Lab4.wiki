# Lab 4 - Op Amps

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
Lab four was dedicated to learning how to use Op Amps and signal conditioning circuits. We were to physically construct three unique Op Amps: unity gain, moderate gain, and high gain inverting op amps, and discover the performance limitations of each. After each circuit was construction, we were to collect voltage "out" and voltage "in" data for a positive and negative voltage supply. This data was then compiled and graphed to visually see inflection points and saturation points as compared to the circuit functioning with the ideal resistors. 

Both the unity gain and moderate gain Op Amps functioned as expected. The saturation points were around a Vout of -12.75V for the positive voltage supply, and around a Vout of 14.1V for the negative voltage supply. The high gain Op Amp functioned much differently than the theoretical values likely due to a very low saturation point in the built circuit.

The professor and TA constructed a voltage follower, integrating op amp and differentiating op amp for the class to observe. These circuits performed as we expected. 

# Materials  
* Resistors:  
  * (2) 68 kΩ     
  * (1) 150 kΩ    
  * (1) 8.2 kΩ  
  * (1) 330 kΩ  
  * (1) 270 kΩ  
  * (1) 1 kΩ  
  * (1) 1.5 MΩ   
* Potentiometers:  
  * (1) 10 kΩ      
  * (1) 1 kΩ    


# Assembly Procedures
Provide basic summary of steps performed in lab (Do not copy and paste from lab assignment.) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.
1. This is step 1.
2. This is step 2.
3. This is step 3.
I am now including an image as an example: 
![](https://github.com/joedvorak/BAE305-Sp19-Lab1/blob/master/Repository%20Creation.png)

# Test Equipment
1. Breadboard
2. Fluke Multimeter (#87)
3. DC Power Supply Model 1301A 
4. Tektronix TDS 2012 

# Test Procedures
How did you test the system to get your results

# Test Results
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/Screen%20Shot%202019-02-13%20at%206.23.20%20PM.png" align="center" height="450"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/Screen%20Shot%202019-02-13%20at%206.23.37%20PM.png" align="center" height="350"  ></a>
  
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/Screen%20Shot%202019-02-13%20at%206.23.55%20PM.png" align="center" height="450"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/part2graph.PNG" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/Screen%20Shot%202019-02-13%20at%206.24.23%20PM.png" align="center" height="450"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/Screen%20Shot%202019-02-13%20at%206.24.31%20PM.png" align="center" height="350"  ></a>     
  

# Discussion
This lab taught us the importance of wiring to the correct pins on the inverter and potentiometers. Before our wiring was correct, our inverter was not inverting nor was the voltage changing when we changed the potentiometer. 

**Q1.  Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.**
Both the unity and moderate gain Op Amps performed as expected when compared to their theoretical values. The only difference being in that the actual circuits reached a saturation point which is depicted as either a red or blue highlighted cell in the results. The high gain Op Amp did not perform as expected based on its theoretical graph. This is likely due to the smaller resistance potentiometer, and the circuit reaching saturation very quickly. 

**Q2.  Comment on the limits of op amp circuits with respect to maximum constructable closed loop gain.** 
The limit of Op Amp circuits with respect to maximum constructable closed loop gain is called the saturation point. In our findings, our voltage source was set to +/-15V, but the max output voltage(saturation) achieved was around 14.1V using a negative voltage supply. The positive voltage only produced a saturation of approximately -12.8V. 

**Q3.  Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?**
Based on the graphs for circuit one and circuit two, the Op Amps are symmetric while negated. Our data lies consistently along the theoretical linear line for both circuits. As for the third circuit, our data is symmetric and negated to itself, but not consistent along the theoretical voltage line. 

**Q4.  Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.**
Based on what we observed as a class, the integrating and differentiating circuits performed as expected. The most unique instance being when the differentiating circuit waves changed from having two sine waves, to the bottom wave becoming triangular. 