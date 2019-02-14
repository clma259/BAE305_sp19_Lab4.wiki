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
* (1)  8 pin DIP Operating Amplifier Chip
* Multiple Jumper Wires

# Assembly Procedures
## 1. Circuit 1  
 We were given the following diagram displaying the pinouts for the 8 pin DIP Operating Amplifier Chip (right) we would use to guide us while building Circuit 1.  

<a href="url"><img
src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/Dip%20chip%20rot.JPG" align="center" height="200"  ></a>  

For Circuit 1 (below), we needed to build a unity gain inverting op amp circuit using (2) 68 kΩ resistors, a 10 kΩ potentiometer, and our 8 pin DIP Operating Amplifier Chip.  

<a href="url"><img
src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/C1photo.JPG" align="center" height="250"  ></a>

Note: the voltage divider (Vc) needs to be connected to the positive voltage supply on the Model 1301A Power Supply for the tests to run correctly. 

Then we collected Vo and Vi data for data points from 0 volts to the saturation point (around 12.7 V). To do this, we connected two Fluke Multimeters to our circuit by connecting one to the input voltage and the ground as the other was connected to the output voltage and grounded. 

<a href="url"><img
src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/dcpowerlab4.JPG" align="center" height="250"  ></a>


Note: as pictured, the alligator clamps on the Fluke Multimeter probes are much easier to collect data with then just the probes themselves. 
We then used a small screwdriver to turn the potentiometer dial to change the resistance to affect the input and output voltages. Eventually the voltages on one of the multimeters will stop increasing due to reaching the saturation point. 
Note: Although one multimeter reflects the saturation point, the other multimeter will continue to increase. This can lead to incorrect data collection. 
We then did the same procedure to collect another set of data points, but switched the supply on the trim pot to the negative voltage supply to make our input voltage negative and output positive.   

## 2. Circuit 2  
For Circuit 2, we needed to reconstruct our first circuit to build a moderate gain inverting op amp circuit using (1) 150 kΩ resistor, (1) 8.2 kΩ resistor, (1) 330 kΩ resistor, while still using the 10 kΩ potentiometer and the 8 pin DIP Op Amp Chip to perform similar testing procedures. 

<a href="url"><img
src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/C2photo.JPG" align="center" height="250"  ></a>  

We repeated the process detailed above and obtained more data points with a positive input voltage and those with a negative input voltage. 

## 3. Circuit 3  
For Circuit 3, we needed to rebuild our circuit once more to construct a high gain inverting op amp circuit using (1) 270 kΩ resistor, (1) 1 kΩ resistor, (1) 1.5 MΩ resistor, and a 1 kΩ potentiometer. 

<a href="url"><img
src="https://github.com/clma259/BAE305_sp19_Lab4/blob/master/C3photo.JPG" align="center" height="250"  ></a>\

We repeated the process detailed for Circuit 1 and obtained more data points with a positive input voltage and those with a negative input voltage. 


## 4.-6. Voltage Follower, Integrating Op Amp, Differentiating Op Amp
Due to the amount of time consumed by Circuits 1-3, the professor and the TA constructed the circuits for parts 4,5, and 6 of this lab. 
* For the Voltage Follower, the input and output voltage need to be the same at various DC inputs. During the demonstration, the professor also found the frequency limits for the 741 op amp by connecting the circuit to the frequency generator and producing a square wave. 
* For the Integrating Op Amp, the professor used a 0.1 micro-F capacitor and a 4.7 kΩ resistor as we observed the input and output waves for sine, square, and triangle waves at 100 Hz. 
* For the Differentiating Op Amp, the professor used the same configuration of steps as the Integrating Op Amp to find the output waves for sine, square, and triangle waves at 100 Hz.

# Test Equipment
1. Breadboard
2. Fluke Multimeter (#87)
3. DC Power Supply Model 1301A 
4. Tektronix TDS 2012 

# Test Procedures
We measured the voltage input by placing the two wires connected to the multimeter in parallel with the resistor. Another multimeter was placed parallel in the circuit to measure the voltage output.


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