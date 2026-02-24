# The Brain: Microcontrollers
By: Lindsay Hall and Logan Dick  
Date Submitted: 2/23/2026

## Introduction
The goal of this lab was to learn how to use microcontrollers, in this case Arduino IDE, to control the specific activation of an LED. We altered and wrote code, constructed circuits, and analyzed data to better understand the uses of microcontrollers. At the end, we accomplished the tasks of making the LED blink, controlling the delay between blinks using a potentiometer, controlling its activation when subject to different light levels with a photoresistor, and dimming the LED using PWM.

## Methods/Tests
Test Equipment:
- 330 ohm resistor
- 10 kOhm resistor
- LED
- 10 kOhm potentiometer
- RedBoard
- Arduino IDE running on a computer
- Oscilloscope

Procedure:

### Part 1: Blinking LED
First, we started Arduino IDE on the computer. Then we decided to build the circuit on our board before connecting it to the computer. We chose the appropriate port for the board. After running the Blink code, we observed the expected 1 second period of the LED blinking and turning off. To investigate the amount of time for the delay that would cause the LED to appear constantly illuminated, we decreased the delay value from 1000 ms to 500 ms. This did not result in constant illumination, so we tested 200 ms, then 50 ms, then finally 10 ms. 10 ms was the correct threshold value where the LED appears constantly illuminated for our circuit while running the Blink code.  

<img alt="BlinkCode10ms" src="https://github.com/user-attachments/assets/049939f1-ab22-416e-8cd9-54c89e546166" />

*Figure 1. Blink Code for LED to Appear Constantly On*

### Part 2: Controlling LED with a Potentiometer
We added the potentiometer to our circuit, connecting it to 5V, pin A0, and ground. After verifying the Baud rate to be correct using the serial monitor tool, we ran the AnalogReadSerial code. As we adjusted the potentiometer, we observed the number output printed on ArduinoIDE to be changing as well. That verified that the code worked with our board. We then inserted the Blink code into the AnalogReadSerial code. This was done by copying and pasting the code under the void loop and void setup in Blink into their respective sections in the new AnalogReadSerial code. Then for the delay value used by the Blink portion of the code, we replaced the integer value with the variable sensorValue. Running this code, we observed that as we turned the potentiometer the delay between blinks of the LED was lengthened or shortened, depending on the direction the potentiometer was rotated.

<img alt="AnalogFig2" src="https://github.com/user-attachments/assets/af5f71c9-3fc9-468b-ae6c-5a7990190fbb" />

*Figure 2. AnalogReadSerial Code with Blink Code Integrated*

 
![SchematicPotentiometer](https://github.com/user-attachments/assets/f929cf6a-9a3c-4e7e-87bb-b35c4dff733e)

*Figure 3. Schematic of Potentiometer Circuit*

### Part 3: Controlling the LED with a Photoresistor
 After replacing the potentiometer from the previous part with a photoresistor in series with a 10 kOhm resistor, we reassigned the power, ground and pin to the appropriate places on the new addition. To test the photoresistor’s capabilities, we ran the code from the previous part. It displayed values corresponding to the light levels that the photoresistor was detecting. To maximize the value, we used a flashlight from a phone and placed it right against the top of the photoresistor. This yielded a maximum value of 1020. To minimize the value, we covered the photoresistor with two fingers from one hand, then cupped another hand around those fingers. This yielded a minimum value of 205. After testing that, we inserted an if-else statement into the code. We needed the LED to turn on when the light level being detected was low. Based on our maximum, minimum, and observed relative average values printed, we decided that above a value of 700 being printed was when the LED should turn on. In the lab, the effectiveness of this process was tested by turning the lights out and observing that the LED lit up as expected. It also turned off after the lights came back on. 


<img alt="Screenshot 2026-02-11 152203" src="https://github.com/user-attachments/assets/363f9181-5e34-4736-9cb0-b0dfce6d835f" />

*Figure 4. AnalogReadSerial Code Adjusted to Activate LED at Certain Photoresistor Value* 


![SchematicPhotoresistor](https://github.com/user-attachments/assets/d48b668f-3631-404c-b0f7-42a38ccf18d9)

*Figure 5. Schematic of Photoresistor Circuit*

### Part 4: LED Dimmer Using PWM
After reverting the circuit to the version with the potentiometer and ensuring that the pin it is connected to is PWM compatible, we needed to add code that remaps voltage values read from the potentiometer from the range 0-1023 into the range 0-255. To do this, we created an integer variable that uses the map function and inputted our ranges, along with the sensorValue variable. We also used the analogWrite function to print the remapped value as read from pin 11. We observed the results of this part on the oscilloscope. After connecting the oscilloscope to the pin, we adjusted the horizontal range until the graph was fit to be analyzed.


<img alt="AnalogPart4withmapval" src="https://github.com/user-attachments/assets/8a51607f-9972-4d46-bdf4-76e7ca7ddb53" />

*Figure 6. AnalogReadSerial Code for Remapping Voltage Values* 


## Results


![PotentiometerCircuitLab4](https://github.com/user-attachments/assets/f8dcd803-8aca-4ba8-9d58-fc391c98a7ae)

*Figure 7. Potentiometer Circuit*


![LEDTurningoninDarkLab4](https://github.com/user-attachments/assets/d12ac5a6-f012-4c86-a5c1-e0099495a786)

*Figure 8. LED Turning on in Low Light Level*



![OscopewithPotLeft](https://github.com/user-attachments/assets/a56d035e-3540-4b9a-a0d8-851632a8f265)

*Figure 9. Oscilloscope Showing Short Period Due to Left-Turned Potentiometer*


![OscopewithPotRight](https://github.com/user-attachments/assets/f8fe6d79-eb23-4814-9d07-b7dd76c392dc)

*Figure 10. Oscilloscope Showing Long Period Due to Right-Turned Potentiometer*


## Discussion
Part 1:  
Q: Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated. What is the value of your delay now?  
A: 10 ms

Q: What field may this “persistence of vision” play a greater role in? Discuss this further in your lab report.  
A: This persistence of vision plays a great role in every industry. Almost every type of light uses this technology. The delay that is built into many lights is too small for our eye to notice, but it is there, just as demonstrated in our LED. An example that we use every day is the screens we look at throughout the day.

Part 2:  
Q: What is the difference between an analog and a digital signal?  
A: An analog signal is continuous and represents a large range of values. A digital signal is discontinuous and represents a signal being either on or off.

Q: In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?  
A: Some real-world analog signals include light intensity, sound waves, temperature readings, and pressure gages. The two states for digital signals are ON and OFF.

Q: What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?  
A: As the potentiometer is moved to the left, it decreases the delay. This causes the LED to blink more rapidly. As it is moved to the right, it increases the delay. This causes the LED to blink more slowly.

Part 3:  
Q: Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?  
A: It does not turn on instantly, but it does turn on very fast. This is because the LED turning on and off is not directly determined by the photoresistor. There is a step in between. This step is the photoresistor value being read and printed, then from that value the code determines if it is an adequate value for the LED to turn on. This process happens very quickly, so from a real-world perspective the LED turns on immediately. The same logic applies to when the object blocking the light is removed. In the time determined by the delay between each reading of the photoresistor, there is no change. But in real life, it is observed that as soon as the object is removed and the value from the photoresistor is printed again, the LED immediately turns off.

Part 4:  
Q: Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.  
A: As the knob of the potentiometer was turned, we observed that the length of the period for the LED was increasing and decreasing. Turning it to the right increased the period and turning it to the left decreased the period.

## Conclusion
In this lab, we learned how LEDs can appear as on due to rapidly turning on and off due to a short delay. We also learned more about the differences between analog and digital signals. We learned how to adjust the delay of an LED blinking using code and a potentiometer. Another thing we learned was how to turn an LED on when the light level gets low. Various methods of coding were also learned for these different situations. We also learned how to read the oscilloscope when observing the period of LEDs. Overall, we became better at dealing with LEDs controlled by code and circuit components from Arduino IDE.