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
 
**DESIGN (DIFFERENTIATOR):**

Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF
 
**INTEGRATOR,DIFFERENTIATOR:**
**CIRCUIT DIAGRAM:**

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/acd4419c-cff2-42f2-9c31-23edd346011a" />  **MODEL GRAPH:**
**INTEGRATOR,DIFFERENTIATOR:**
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/ac8a6447-dac3-4e97-9071-28d90d740d8e" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/3f42dcb4-3b67-4a90-b841-5ea41df83dd3" />

**TABULATION:**
**INTEGRATOR,DIFFERENTIATOR:**
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/dbb1caf2-3fa1-40f3-91b3-ec3a68136be2" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/ed62d3bd-f589-4327-a624-020c90ddaabe" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/0c5149a4-fda7-4334-93ea-9de2cfaa1c0e" />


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
  **INTEGRATOR:**
  
  <img width="440" height="412" alt="image" src="https://github.com/user-attachments/assets/d072e285-7cd5-46f6-8a8d-d34b2b06e269" />
  <img width="347" height="332" alt="image" src="https://github.com/user-attachments/assets/2312d5a2-cd7e-4d07-93ad-9af8554c1646" />
  <img width="350" height="491" alt="image" src="https://github.com/user-attachments/assets/7c2875de-8935-45c1-87b5-d82eb09f7348" />
  <img width="365" height="472" alt="image" src="https://github.com/user-attachments/assets/ae35ca7c-489d-4fab-966b-f5652fe5a0cc" />


  **DIFFERENTIATOR:**
  
  <img width="335" height="355" alt="image" src="https://github.com/user-attachments/assets/ee1fee1f-58b6-407c-a1fb-a5036697760b" />
  <img width="453" height="357" alt="Screenshot 2026-12-07 135105" src="https://github.com/user-attachments/assets/e0a04162-b08e-4b4d-9b72-a37c741346f1" />
  <img width="350" height="507" alt="image" src="https://github.com/user-attachments/assets/c883b0b7-1a82-45db-9d0e-51bfead105ae" />
  <img width="362" height="502" alt="image" src="https://github.com/user-attachments/assets/d8f2af41-f0f0-40b5-a255-69cb22ed3064" />
  

**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
