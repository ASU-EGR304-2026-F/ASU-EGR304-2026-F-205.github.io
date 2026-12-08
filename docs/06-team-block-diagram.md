---
title: Team Block Diagram
---

![Needs and Features 1](image/NewBlockDiagramFinal.drawio.png){style="width:768px;"}

Our Block Diagram was formatted in a cascading manner to illustrate the flow of communication between board, from the sensing to the display and actuation.

This diagram clearly shows a temperature sensor. The sensor measurement communicates with the display board (2nd rightmost) to display the readings, and then the data is transmitted to the actuation board (rightmost) to move a motor with a fan blade attached in accordance with the measurements specifically to cool the plant.

Decision about Message Structure:
When it came to the message structure of our 2 boards, we simply just decided to use GPIO signals from Troy's board to Herman's board. Troy's board sends an High or Low signal based on the output of the sensor on his board to Herman's board with a pin configured as input that drives the motor on his board. 

Numbered List of Software Changes:

1. The biggest change to our software design since the inception of the team was eliminating Jacob and Carlo's contributions after they left the team. We had to change the software connections to a much more simple chain with just one sensor and one driven motor. Carlos used to be responsible for a PWM signal. Jacob used to be responsible for a UART signal. These were meant to go on Herman's other motor and solenoid connections that are no longer required.
   
2. The next biggest change was that Troy was the only one with software that outputted a signal now. Before, he relied on Jacob's input. But he no longer had to utilize it at all. Jacob's relied on output from Carlo's. This is no longer required. This obviously changed the signal chain reliance a lot for our team.
   
3. Another significant software changes was that live changes within the system were no longer required for any of us. Before Herman's board was designed so that the motor and solenoid movements could be monitored and generate feedback. This would go into a loop that would change the inputs of Jacob's and Carlo's board and then change mine again. This would repeat so that it would be monitoring and adjusting based on the live feedback.
 
4. Another significant change in the software was that we no longer needed to use an analog signal. Because we only had one sensor controlling one motor, it simply just had to output a high or low signal. This was a major reduction in the amount of necessary software that was required for the subsytems.
  
5. The last significant change to the software was that Herman needed to simplify his software so that only one motor spins in both directions. As opposed to having software that needed to make the other motor and other solenoid go into both directions. This was just about the last major change that was needed in this subsytem. 

**draw.io source files:**
* [draw.io Diagram](https://drive.google.com/file/d/14Qg16k7RUVWKLrXOj7ekTo9vkqB_G_GC/view?usp=sharing)
