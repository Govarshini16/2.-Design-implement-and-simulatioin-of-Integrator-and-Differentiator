# 2.-Design-implement-and-simulatioin-of-Integrator-and-Differentiator
**AIM:**
To design , implement and simulate  an integrator and differentiator circuits

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Signal Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K,100K,	2
7.	Capacitors	0.1µF,0.01µF	1
8.	Connecting wires and probes	As required	
9.  LT SPICE software

**THEORY:**

**INTEGRATOR**
A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. Such a circuit is obtained by using a basic inverting amplifier configuration if the feedback resistor Rf is replaced by a capacitor Cf . The expression for the output voltage is given as,
Vo = - (1/Rf C1 ) ∫ Vi dt

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. Normally between fa and fb the circuit acts as an integrator. Generally, the value of fa < fb . The input signal will be integrated properly if the Time period T of the signal is larger than or equal to Rf Cf . That is,
T ≥ Rf Cf

The integrator is most commonly used in analog computers and ADC and signal-wave shaping circuits.

**DESIGN:**
 
To obtain the output of an Integrator circuit with component values R1Cf = 0.1ms , Rf = 10 R1 and Cf = 0.01 µF and also if 1 V peak square wave at 1000Hz is applied as input.
We know the frequency at which the gain is 0 dB, fb = 1 / (2π R1 Cf) Therefore fb = 	 Since fb = 10 fa , and also the gain limiting frequency fa = 1 / (2π Rf Cf)
We get , R1 =	and hence Rf = 	

**DIFFEERENTIATOR:**

The differentiator circuit performs the mathematical operation of differentiation; that is, the output waveform is the derivative of the input waveform. The differentiator may be constructed from a basic inverting amplifier if an input resistor R1 is replaced by a capacitor C1 . The expression for the output voltage is given as,
Vo = - Rf C1 ( dVi /dt )

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. A resistor Rcomp = Rf is normally connected to the non-inverting input terminal of the op-amp to compensate for the input bias current. A workable differentiator can be designed by implementing the following steps:
1.	Select fa equal to the highest frequency of the input signal to be differentiated. Then, assuming a value of C1 < 1 µF, calculate the value of Rf.
2.	Choose fb = 20 fa and calculate the values of R1 and Cf so that R1C1 = Rf Cf.

The differentiator is most commonly used in wave shaping circuits to detect high frequency components in an input signal and also as a rate–of–change detector in FM modulators.
 
**DESIGN (DIFFERENTIATOR):**

Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF


**PROCEDURE:**
1.	Connections are given as per the circuit diagram
2. + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
3.	By adjusting the amplitude and frequency knobs of the function generator, appropriate input voltage is applied to the inverting input terminal of the Op- Amp.
4.	The output voltage is obtained in the CRO and the input and output voltage waveforms are plotted in a graph sheet.

 
**INTEGRATOR:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="715" alt="WhatsApp Image 2026-12-15 at 23 20 23" src="https://github.com/user-attachments/assets/815f97c1-ef5f-4b50-87c9-2dd34843013f" />


  **MODEL GRAPH:**
<img width="899" height="1599" alt="WhatsApp Image 2026-12-15 at 23 24 08" src="https://github.com/user-attachments/assets/a3f9e380-cbf6-4246-8628-4384d10a7c80" />


  **TABULATION:**
 <img width="581" height="252" alt="image" src="https://github.com/user-attachments/assets/9ae32963-de9a-43e4-a3e8-24113070295d" />


**GRAPH:**

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-15 at 23 20 25" src="https://github.com/user-attachments/assets/1d5b01e8-dea8-4af5-9451-b8b422b82739" />


**DIFFERENTIATOR:**
  **CIRCUIT DIAGRAM**

<img width="621" height="406" alt="image" src="https://github.com/user-attachments/assets/56e5fecf-b0d6-4860-9552-214c705565c7" />

  **MODEL GRAPH:**
<img width="516" height="621" alt="image" src="https://github.com/user-attachments/assets/c360400b-329b-416f-9dcb-36f7897b026f" />


  **TABULATION:**

 <img width="1600" height="1200" alt="WhatsApp Image 2026-12-15 at 23 20 26" src="https://github.com/user-attachments/assets/3bd356db-ad42-4b03-a488-b6371db1067e" />

**GRAPH:**

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-15 at 23 20 25" src="https://github.com/user-attachments/assets/b2257ff0-7f68-4edf-bf3c-88dec2a0a533" />



**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  
  
  
  <img width="956" height="501" alt="image" src="https://github.com/user-attachments/assets/03cbcd94-90cf-4812-ad0b-4366d6595904" />


<img width="947" height="506" alt="image" src="https://github.com/user-attachments/assets/569ecfff-4336-4e90-92da-7c68961a6c3b" />


<img width="942" height="502" alt="image" src="https://github.com/user-attachments/assets/6305fe58-00e6-4d4b-b41d-525e8837c4e3" />


<img width="942" height="497" alt="image" src="https://github.com/user-attachments/assets/f7813be2-4ab1-47d0-bfb9-2cb835e4563b" />


**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
