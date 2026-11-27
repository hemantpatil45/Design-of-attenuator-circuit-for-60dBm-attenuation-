# Design-of-attenuator-circuit-for-60dBm-attenuation-
1) To designing attenuator of 60 dBm it is more challenging because of output signl level. In our case input will be 2.8V and output should be 3mV so here the main issue was there are very few amplifiers which can operate on this frequency range with such low noise. Universal amplifier 4 is the one who can provide the required output. Input is connected to the inverting terminal of the op amp as non inverting terminal will always provide gain grater than one. To reduce the gain of the amplifier feed back resistor is very very less than input resistance. So gain of the amplifier becomes Rf/Ri. Simulation of the system has been tested using LT-Spice simulation software and desired output is obtained
 

<img width="378" height="390" alt="image" src="https://github.com/user-attachments/assets/577f0a16-c3d1-4179-a6d0-81c2ecf5d73a" />


2)Pie Attenuator Circuit. There is another option for making attenuator of 60DBm using resistors with cheap cost and minimum components. Pie Attenuator is the circuit where 1 series resistance is present. In this case it is around 25 K ohm because we require 60DBm attenuation and two 50 ohm resistors connected in parallel. Simulation of the circuit has been done by using LT-Spice  simulator and also circuit is tested with  Spectrum analyzer and DSO.  
<img width="489" height="406" alt="image" src="https://github.com/user-attachments/assets/a95d2560-eecd-4732-97ec-4c8a03c84faa" />
