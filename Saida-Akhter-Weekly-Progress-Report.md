Week ending 6/07/15
=============

###### **Completed Tasks:**
1. Completed power point presentation slides for presentation.
2. Reviewed final written report rough draft


###### **Tasks for Next Week:**
1. Prepare for the presentation in front of the sponsor
2. testing the system with the test code.



Week ending 5/31/15
=============

###### **Completed Tasks:**

1. Completed Test code and tested test code for the system.
2. Worked on Background and Concept sections for the Poster
3. Went lab to work with Chelsea and Phu for troubleshooting


###### **Tasks for Next Week:**

1. Testing the system with the test code
2. Work with Phu and Trevor for troubleshooting if they want


Week ending 5/25/15
=============

###### **Completed Tasks:**

1. Test if the entire system – worked correctly and recording happened as scheduled
2. Write a test code that will read the schedule that was used by TASCAM for recording. The code will run and cause a audio beep and at that point the recorded file will start play. By the time the next beep happens the audio file should end playing. One minute interval will be allowed to load the next recorded audio file and at the next beep from the test code the audio file should be played. It will continnue till all the recorded intervals are tested.

###### **Tasks for Next Week:**

1. Collect feedback from the group and if necessary add or change in the test plan.
2. Post on the Github.

Week ending 5/17/15
=============

###### **Completed Tasks:**

Sorry I could not get a chance to update my WPR on time. Because I had a plan to go to Bangladesh to bring my father for the treatment for that I had to prepare all the necessary paper works. But plan changed.

1. Sent test plan to Eric for feedback via email cc Dr. Siderius.
2. Reviewed all the sections of the test plan.

###### **Tasks for Next Week:**

1. Waiting for final Schematic
2. Waiting for final output
3. Finalize the Test plan
4. post on the github for everybody





Week ending 5/10/15
=============

###### **Completed Tasks:**

1. Added more stuff to the test plan.
2. Revised and corrected some part.



###### **Tasks for Next Week:**

1. How many bits are coming from the Tascam for MUX find out this info from group.
2. Find Tascam datasheet and related more info.
3. Finalize the Test plan.



Week ending 5/03/15
=============

###### **Completed Tasks:**

1. Explained Phu how I2C worked and why I2C needed ( because Phu suggested me to do RTC MCU code without I2C). How to add multiple files in the Atmel Studio. How to add I2C.h in the main.c file.
2. Explained Phu how rtc control register work and needed, how alarm register work and set, How to initialize RTC. Global Interrupt set, sleep function and also why BCD conversion needed for RTC Registers.
3. Created 3 different way RTC code(every minute interrupt for wake up and sleep, user provided minute interrupt for wake up and for sleep) and provided to Phu.
4. Explained all version of code to PHU and also explain how while loop is working inside the code and why it is used so that he can use this code for integration and move around.
5. All version of RTC MCU code tested and passed. Phu saw that.
6. Tried to work with Phu for integration but he did not give me a chance to work with him.
7. Rough draft finish for Test Plan


###### **Tasks for Next Week:**

1. Continuous work on Test Plan.


Week ending 4/26/15
===========

###### **Completed Tasks:**


1. Find out if we moved the wire connecting interrupt pin between RTC and MCU and the LED flickers  (which was supposed to lit only when an interrupt occurs) – I thought about it and it seemed obvious that it should disturb the LED that would indicate interrupt. Because MCU gets an interrupt only when RTC drives that pin to low causing a falling edge in that pin through this wire. By moving the wire manually we are causing disturbance in that interrupt input pin to mcu – and our movement of the wire may make it loose/tighten and cause the mcu see a rise-to-fall in its interrupt input signal and react as if it was an interrupt and turn ON/OFF the LED.   So, this is not a sign of anything being wrong. 

2. Phu gave me his board for testing the code for RTC and MCU again but he dropped the board after removing all the connections from Arduino board. He did not give me the working board. I am trying to get all the connections back but so far failed.

3. I asked Phu to make the connections and run the code and get it to the point as it was behaving before and then address other issues he was raising.


###### **Tasks for Next Week:**

1. Continue work with PHU.
2. will test the code work at different corners and address all issues the Phu was raising. 


Week ending 4/19/15
===========
###### **Completed Tasks:**

1. Borrowed circuit board from Phu because my SPI bus damaged and I had no external crystal clock for testing RTC and MCU code.
2. Generated a code for interrupt every minute and tested on the board and worked perfectly fine. 
3. Demoed in front of PHU tonight. RTC and MCU is working perfectly fine.


###### **Tasks for Next Week:**

1. Work with PHU for RTC and MCU part for integration.



Week ending 4/12/15
===========
###### **Completed Tasks:**

1. Checked wiring for RTC and MCU interrupt and corrected wire for interrupt INT0.
2. Tested only with Alarm by using timer in the MCU. 
3. Generated highly simplify code and reviewed several times. Compiled very nicely.
4. File calculation, loop everything mentioned in the code now Phu can take whatever part needed for full integration.

 
###### **Tasks for Next Week:**

1. Need to check RTC chip before testing.
2. Phu need to test again before integration.


Week ending 4/05/15
===========
###### **Completed Tasks:**

1. Finished and revised RTC_MCU code, MUX code And basic button service code.
2. Uploaded current version of RTC_MCU code.
3. Uploaded Sample test file by using PERL script.
4. Wrote a code for reading a file and tested.
5. Hand over all the code to PHU. From now on PHU will take care.
6. Explained Chelsea RTC_MCU code
7. Showed PHU where he will add his code. But now he will integrate the whole code.


###### **Tasks for Next Week:**
1. Will test RTC_MCU code.
2. Work with Chelsea for button service part
3. Work with phu.
  



Week ending 3/29/15
===========
###### **Completed Tasks:**

1. Uploaded code after reviewing and many more changes.
2. Defined Gpio pin for button and mentioned in my code where Phu has to attached his code or from where he can call so that he can add his button coding.

###### **Tasks for Next Week:**

1. Without button code it is not possible to test my code. I just added LED in the button part for testing code.
2. In my code I clearly mentioned when Tascam will start recording, stop and some other works.
3. I also clearly mentioned where mux code will be placed. I wrote that code and added that code in the MUX section.




Week ending 3/22/15
===========
###### **Completed Tasks:**

1. Uploaded code but still need to do lots of review.
2. Started working on Button Service code.
3. Waiting for algorithm from Trevor to do the MUX code 

###### **Tasks for Next Week:**

1. Review the RTC code
2. After receiving algorithm from Trevor will start to work on coding
3. upload the MCU_BUTTON code for PHU
4. Need help to test RTC code on the Bread Board


Week ending 3/15/15
===========
###### **Completed Tasks:**

1. Attended meeting.
2. Finished the initialization of MCU Button Service Code.
2. Organized for studying final exam.

###### **Tasks for Next Week:**

1. Will upload the MCU_RTC code in the GITHUB so that everybody can see the code.
2. Upload the MCU BUTTON service .h file and Main.c file for PHU so that PHU can connect those button  with the MOSFET Switch and can write code for that.
3. Need some kind of document from Trevor to write down code for Multiplexers.
4. Beginning of April I have to work with PHU for testing the Code.

Week ending 3/08/15
===========
###### **Completed Tasks:**

1. Defined 11 pin as a output for Button
2. Finished RTC_MCU coding


###### **Tasks for Next Week:**

1. Work with Phu for finishing Button Service
2. Test RTC_MCU code
3. Need information from Trevor to work coding for MUX 



Week ending 3/01/15
===========
###### **Completed Tasks:**

1. Completed File size calculation and uploaded in the Github.
2. Completed MCU_RTC High Level algorithm and uploaded in the Github.
3. Finished Button Controller.h will upload end of this week.


###### **Tasks for Next Week:**

1. Complete full code RTC_MCU
2. Complete most part of BUTTON Code then rest will work PHu with Chelsea.
3. Learn and finish how to RTC put on the Breakout Board with the help of Trevor





Week ending 2/22/15
===========
###### **Completed Tasks:**

1. Reviewed Software block diagram and Algorithm. Raised question on total working time.
2. Prepared another email for pre-mission and in-mission.
3. Uploaded TWI_Master.c and Twi_Master.h in the Github.
4. Created formula for Schedule in Excel.


###### **Tasks for Next Week:**
1. Work on RTC code after receiving schedule
2. Work on code for MCU button service 





Week ending 2/15/15
===========
###### **Completed Tasks:**

1. Completed basic schematic for RTC.
2. Completed the initialization of the RTC registers (Time, Date registers, setting up the registers for creating alarm/ interrupt all modes- second, minute, hour, day, week day interrupts and watchdog timer interrupts.)
3. Completed basic code for button service.


###### **Tasks for Next Week:**

1. Continue work on RTC
2. Continue work on MCU
3. Need help to work on rest of the RTC part code.


Week ending 2/8/15
===========
###### **Completed Tasks:**

1. Determined pull-up resistors for SDA and SCL
2. Continued work on RTC


###### **Tasks for Next Week:**


1. Continue work on RTC coding
2. Work on Bread Board
3. Work on MCU



Week ending 2/1/15
===========
###### **Completed Tasks:**


1. Studied RTC datasheet. 
2. Studied Atmega 328p datasheet.
4. Started programming for RTC and MCU communication.
3. Completed presentation


###### **Tasks for Next Week:**


1. More working with RTC
2. Need to understand what I have to do for Button Drivers
3. Need more explanation for visualize full picture on Button Drivers 






Week ending 1/25/15
===========
###### **Completed Tasks:**


1. Did research on RTC chip.
2. Selected PCF2127. ISL 12802 and DS3231. Among them PCF2127 has:

   a. Feasibility of communicating with the MCU

   b. Power Consumption

   c. Accuracy

   d. Temperature compensated

   e. Operating range

   f. User friendly


###### **Tasks for Next Week:**

1. work on RTC interrupt
2. work on proposal powerpoint.







Week ending 1/18/15
===========
###### **Completed Tasks:**

1. Attended meeting.
2. Did research on MCU. Selected 8 bit PIC MCU and Atmega328p.

PIC Microcontroller features:

    a. Extreme Low Power

    b. Lowest power sleep modes 

    c. with flexible wake-up sources

    d. Active currents down to 35 uA/MHz

    e. Sleep current as low 
       as 20nA

    f. Battery lifetime ≥ 20 years

    g. Operation down to 
       1.8V

    h. Single cell operation

    i. Special low power 
       BOR, WDT, RTC

Atmega328p features:

   a. Pico power

###### **Tasks for Next Week:**

1. Work on RTC
2. Begin work on proposal powerpoint for Sponsor meeting.





Week ending 1/11/15
========
###### **Completed Tasks:**


1. Attended group meeting on Friday 01/09/2015
2. Researched on low power microcontroller and proposed Atmega328p during group meeting 


###### **Tasks for Next Week:**


1. Research on TASCAM
2. Prepare for next group meeting on Wednesday
3. Research on RTC chip
4. Work on proposal