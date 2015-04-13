Week ending 04/12/2015
========
###### **Completed Tasks:**
- Completed code for button services and successfully tested on breadboard with LED circuit (using CMOS as switches) 
- Figured out the solution for switches : not using physical switches but the tri-state properties of MCU GPIO, developed the code for this solution and successfully tested on breadboard with LED circuit. 
- Worked with Chelsea to test the button services code with Tascam (not using physical switched): passed with good result.
- Worked on the final circuit integration diagram : not completed yet, pending for clarification.
- Worked on the code to read the data specified by user and pass the parameters to the conditional loop for selecting the sample rate, tested on the circuit with LED: passed.
- Worked on the data format and information needed from pre-mission software (the sample file named data_format.txt posted on GitHub under Software folder )
- Rewired the circuit of RTC and MCU interface and passed to Saida for testing.

#####** Tasks for next week:**

- Complete the final integrated circuit diagram upon receipt the feedback on clarification, pass to Trevor for generating the PCB. 
- Work on code for the option to get the data from pre-mission to MCU through USB-serial interface.
- work  on software integration : the RTC interrupt and MUX control need to be tested before integrating.  

######** Need confirmation on : **
- interface for passing user's specified schedule and sample rate to MCU
- power supply
    
========
Week ending 04/05/2015
========
###### **Completed Tasks:**
- Worked on the button service and Mux switching code, completed the code but not tested yet.
- Worked with Saida on how to keep track the current time, record interval.
- Updated new revision of integrated circuit, passed to Trevor for further implementation. 
- Started working on input the text file to MCU block.

=======
###### ** Tasks for next week:**
- Test the button service and mux code with LED circuit and TASCAM
- Work on the text file input code
- work on system integration (software)
- Keep working on transferring the post-mission from Matlab to Python 

Week ending 03/29/2015
========
###### **Completed Tasks:**
- Completed the  schematic for   MCU, RTC and Button Service integrated circuit.
- Worked on the updated version of post mission software (Matlab), added some features such as: window type and window duration selection, dual channel
- Began working on the button service code
- Started translating the GUI from Matlab  to Python environment. 


###### **Task for next week:**
- Continue working on button service code
- Continue working on environment translation 
- Looking for possibility to test the button service code 

========
Week ending 03/22/2015
========
###### **Completed Tasks:**
- Worked on the switch application for button service by using BJT and MOSFET devices. All of them have their own advantages and disadvantages such as : additional resistors for bias => power consumption & space, risk of implement bias mode...
- Worked on the post mission software. 

###### **Tasks for next week:**
- Discuss and finalize the switch application for button service with the team.
- Start working on the button service code: need main code and button service sequence to develop the detail algorithm for service button code.
- post mission code continue. 
- Discuss on the possibility to have one user's interface for both of the pre-mission and post mission software 

========

Week ending 03/15/2015
========
###### **Completed Tasks:**
-Stand-by : stayed focus on the final exams, worked out the plan for next week. 

###### **Tasks for next week:**
- Finalize the circuit for MCU and RTC : confirm the output pins for button service and add transitors (BJT or MOSFET?) as a on-off swtch  to the circuit.
- Start working on the button service code.
- post mission code continue

========
Week ending 03/08/2015
========
###### **Completed Tasks:**

- worked on the post mission software : the filter and window selection through GUI and spectrogram plots.
- Studied the AT328 interrupt detection and GPIO trigger procedure : get ready for Button trigger code.
  
###### **Tasks for next week:**

- work on revision of RTC-MCU interface circuit upon receiving the information about how output pin will be 
  defined. 
- Keep working on post-mission software
- Maybe, start working on the button trigger code.



========
Week ending 03/01/2015
========
###### **Completed Tasks:**

- created the preliminary circuit diagram for MCU and RTC interface
- worked on the post mission software
- Posted the MCU & RTC diagram and first draft of post-mission on GH.

###### **Tasks for next week:**

- work on revision of RTC-MCU interface circuit. 
- Keep working on post-mission software

###### **note:**
- please give a comment on post-mission and circuit diagram
  
=======

Week ending 02/22/15
=======
###### **Completed Tasks:**

- Created the software execution diagram for pre mission and in-mission parts
- Completed the High level algorithm revision R 1.1 for pre-mission and in-mission parts.
- Kept working on the post mission software.

###### **Tasks for next week:**
- Get inputs from team to finalize the software diagram and detailed algorithm
- Determine which part of in-mission software need to develop and start coding ( detailed algorithm first)
- Post-mission : work on play back the file from storage in Matlab.
- Keep studying Python

###### **Request:**
- Need feedback on algorithm and software diagram

========
Week ending 02/15/15
========

###### **Completed Tasks:**
- Studied the Matlab and Python examples for signal processing.
- Worked on the algorithm
- Built preliminary GUI in Matlab
 
###### **Tasks for next week:**

- Keep working on Matlab GUI and studying the Python.
- Complete the algorithm

========
Week ending 02/08/15
========
###### **Completed Tasks:**

- Studied different software written in Matlab for acoustic signal processing
-  Began studying the signal processing algorithm in Python
- Developed the detailed requirements for post-mission software module

###### **Tasks for Next Week:**

- Develop the detailed algorithm for post-mission
- Start write the code for individual blocks (functions) of post-mission module
- Keep studying  the app written in Matlab and the programming algorithm in Python for : GUI and signal processing.



=========

Week ending 2/01/15
========
###### **Completed Tasks:**
- Completed the presentation to sponsor
- PIC microcontroller datasheet study : in progress
- Have Python installed, started studying the Python syntax and algorithm. 
- Worked on the interface detailed algorithm. 

###### **Tasks for Next Week:**

-  Finalize the detail algorithm for user's interface need input from hardware design to confirm the interface's functionalities: existing input algorithm, how the buttons and input mechanism works?  
-  Research and  make a decision on what programming language to use to interface: pro and con.
-  Create the  modules for user's interface and test. Write the first script for programming schedule 
  

###### ** Issues**



==============

Week ending 1/25/15
========
###### **Completed Tasks:**
- Completed the draft of high level algorithm for software
- Completed the Software presentation slides
- Researched on the possibility to convert the Matlab code and Matlab GUI to stand alone executable file.
- Worked with the team to complete the proposal
  
 
###### **Tasks for Next Week:**

- Present the proposal to sponsor 
- Work on the feedback from sponsor
- Work on detail algorithm for user's interface (need input from hardware design)
- Start studying the MCU datasheet.

=======

Week ending 1/18/15
========
###### **Completed Tasks:**
- Studied the TASCAM specification and manual
- Researched the possible program languages used for application:
   + For ATMEL microcontroller, the C or C++ can be used.
   + For user interface, C is good enough if using command line for interface, for GUI, C++ is better choice. 
- The program languages can be varied depending on the MCU selected for application

- Started working on the algorithm 
 
###### **Tasks for Next Week:**

- Complete high level algorithm.