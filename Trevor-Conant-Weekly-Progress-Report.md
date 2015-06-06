Progress from 5/24/15 to 6/5/2015
========
###### **Completed Tasks:** 

Digi-key parts recieved.  
OSH Park boards recieved. 
Assisted Chelsea with board population.  
Troubleshooting OSH Park boards and discovered unrouted trace for GND traces to MCU, which also afflicted GND for some other components on board(mainly decoupling caps for MCU and CMOS).  
Soldered jumper wires to solve ground issues and replaced decoupling caps.  
 
###### **Remaining tasks:**

Testing of final boards.  
Work on final project report.  
Work on final project presentation. 
Design and build mounting system for tascam and final board within science bay of glider.  


Week ending 5/24/15
========
###### **Completed Tasks:** 

Order parts for final board.  
Finished board layout, sent to OSH Park--expected to ship by friday, hopefully have monday.  
Put final board gerber files on github for Chelsea and Phu to route on monday.  

###### **Tasks for Next Week:**

Touch up boards, make solder mask and populate.  
Possibly test if everyone else is ready.  


Week ending 5/17/15
========
###### **Completed Tasks:** 

Worked with Phu and Chelsea to integrate tascam with mux and MCU.  
Entire setup can now operate autonomously, tested.  
Finished final schematic.  
Started board layout -- possible issues doing this with free version of eagle due to limited board size(80mm x 100mm). I think I can get all the components to fit on this board with traces, but if not will need to purchase upgraded version of eagle, or find a computer that already has this to finish.  

###### **Tasks for Next Week:**

Order parts for final board(mostly passive SMD components and mux).  
Finish board layout.  
Fabricate final board.  


Week ending 5/10/15
========
###### **Completed Tasks:** 

Troubleshooting MUX.  
Updated MUX breakout board(reconnected thermal pad to ground) and produced one in EPL. 
Got MUX to pass signals but discovered issues with VDDC1/2 and CLK.  
Assembled new uSD/MUX board and connected to tascam(on 5/11), had issues at first then discovered VDDC1 and VDDC2 were intended as inputs for referencing the supply voltage of the memory device connected to Tascam. Connected these to VDD since both host and slave devices operate at 3V.  MUX now works perfectly fine.  
Tested /OE and S functions of MUX, both work.  

###### **Tasks for Next Week:**

Integration testing of MUX with MCU and Tascam.  
Develop final board layout and produce.  

Week ending 5/3/15
========
###### **Completed Tasks:** 

Testing MUX, still not working.  

Discovered issue with something pulling VDD to uSD card too low, possibly issue with board construction.  

MUX very weakly passes waveforms from input to output, but wave form lacks sufficient amplitude and also doesn't go fully 'LOW'. May require pull-up resistors on bus between MUX and uSD card.  

Found in schematic that pull-up resistors would pull up to VDD input, when datasheet specifies them pull up to VDDi output for specific output. Eric also mentioned this is important if they are used.  

Discussed issues with Eric and gave one MUX to possibly test on his own.  

Created updated MUX breakout board layout with uSD cards, pullup resistors and decoupling caps all on same breakout board--wasn't able to find time to fabricate when EPL was open over the weekend.  

###### **Tasks for Next Week:**

Build new MUX/uSD board and test.  

Make it work.  

Week ending 4/26/15
========
###### **Completed Tasks:** 

Found connection issue when setting up mux to test, repaired them and began testing mux.  
Tascam still will not communicate with uSD card through mux.  Checked connections, then added caps between Vdd and GND, added pull-up resistors on CMD and DAT lines, with no effect on results. Tascam loads screen for a few seconds before saying 'Invalid Card'.  
Followed up on parts order to find it had gotten lost in junkmail, parts should be here by Wednesday or Thursday.  
Briefly reviewed Saida's code and test fixture, lack of debugging ability in Atmel Studio seems to be a serious issue.  

###### **Tasks for Next Week:**

Testing MUX.  
Work on final schematic and board layout.  



Week ending 4/19/15
========
###### **Completed Tasks:** 

Finalized parts order and submitted for ordering Monday afternoon(4/20).  
Finished uSD breakout board but only able to get 1 assembled(waiting on parts for rest).  
Troubleshooting connectivity problems between tascam and mux/usd cards--Chelsea helped figure this out and got uSD breakout of tascam functional.  

###### **Tasks for Next Week:**

Test mux with tascam(waiting on parts).  
Attempt to disassemble old board to salvage uSD sockets to use while waiting for parts.  


Week ending 4/12/15
========
###### **Completed Tasks:** 

Testing MUX--didn't work and fried MUX while troubleshooting.  
Designed new MUX breakout board and uSD breakoutboard, identified and corrected issue in schematic, slightly changed pin connections between MUX and socket to make prototyping easier.  
Built MUX breakout board.  

###### **Tasks for Next Week:**

Finish uSD breakout boards(already started on).  
Assemble components on breadboard and test.  
If test successful, move on to other tasks.  



Update for period of 3/8/15 to 4/5/15
========  

Sorry for the lack of recent WPRs, was inundated with projects and work outside of school during finals and spring break.  

###### **Completed Tasks:** 

Attempted 2nd uSD MUX board build using reflow oven, vs hot air method.  Result is much cleaner and all connections soldered correctly without damaging components.  
Assembled MUX board with tascam for testing next week.  

###### **Ongoing tasks for next week and beyond:**

Test uSD mux with tascam and manual switching for card select.  
Integrated system schematics and begin final PCB layout.  
Determine if additional parts will be needed for testing.  
Compile list of parts needed for final PCB.  
Probably some other stuff I'm forgetting at the moment. 

Week ending 3/8/15
========
###### **Completed Tasks:** 

Assembled RTC breakout board for Saida/Phu.  
Worked on uSD board.  
Received mux board from OSH Park.  

###### **Tasks for Next Week:**

Build MUX board and test.  
Order more uSD sockets.  

Week ending 3/1/15
========
###### **Completed Tasks:** 

Sent MUX board off to OSH Park to be fabbed, expected shipping date 3/11 or sooner.  
Made uSD socket breakout board in EPL, to be finished following week.  

###### **Tasks for Next Week:**

Assemble RTC breakout board 1pm 3/4 so Saida can begin testing.  
Finish uSD socket breakout board for Chelsea.  

Week ending 2/22/15
========
###### I apologize for the delay a second week in a row getting this up, was on the road all weekend and just got back 2am Monday.  Will update WPR for 2/22/15 later Monday evening. Thanks.

###### **Completed Tasks:** 

Updated uSD schematic/board file with pull-up resistors.  Board layout was kind of a pain, should be ready for oshpark but going to seek input from Eric before sending off, really don't want to get anything wrong on this.  

###### **Tasks for Next Week:**
  
Attempt cutting out mux board in EPL while waiting on oshpark.  
Thinking about getting started on overall schematic/board layout in EagleCAD for all components in project.  
Fab breakout boards for RTC and single uSD socket.  

Week ending 2/15/15
========
###### **Completed Tasks:** 

Received MUX and uSD sockets.  
Discovered prototype mux board can't be built in EPL, need to send to oshpark.  
Mostly finished schematic and board files.  

###### **Tasks for Next Week:**
  
Want to get someone else to look over MUX schematic and board layout for any suggestions/additions before sending out.  
Find something else to work on while waiting on MUX board to be made and come back.  

Week ending 2/8/15
========
###### **Completed Tasks:** 

Worked on MUX schematic and associated component libraries.  
Ordered uSD sockets, but may need to revise pending current order status(original selected component has very poorly detailed datasheet, making EagleCAD library difficult to write and there are no pre-existing libraries for it that I am able to find).  

###### **Tasks for Next Week:**
  
Finish MUX schematic and either cut out in EPL or send to oshpark.  
More TBD, will update by Tuesday night.  


Week ending 2/1/15
========
###### **Completed Tasks:** 

Sent partial list of parts needed to be ordered.  
Completed EagleCAD component library for FSSD06, MLP-24 package.  
Power budget(for PIC processor based board only)--may need updating as project progresses.  

###### **Tasks for Next Week:**
  
Order uSD SMD sockets(forgot it last week), anything else?
Select and order debugger for PIC MCU, need input from Saida and Phu(will send email).  
Layout MUX circuit schematic in EagleCAD.  
CNC breakout board in EPL for MUX to begin testing(pending parts order status).   
Possibly other tasks, will update in next couple days.  

Week ending 1/25/15
========
###### **Completed Tasks:** 

Selected Fairchild FSSD06 for SD card multiplexer.  
Determined appropriate MUX circuit layout.  
MUX power point slide.  

###### **Tasks for Next Week:**

Present proposal(1/26).  
Assemble parts order for team and send to Dr. Siderius.  
Create component library for FSSD06 in EagleCAD.  
Layout MUX circuit schematic in EagleCAD.  
CNC breakout board in EPL for MUX to begin testing(pending parts order status).  
Power budget?  

Week ending 1/18/15
========
###### **Completed Tasks:** 

Researching multiplexers for controlling multiple SDIO interfaces(in progress).

  

###### **Tasks for Next Week:**

Determine SD host controller used by TASCAM:
* Tascam DSP has onboard removable storage interface(RSI) that:
* Support for a single MMC, SD memory, SDIO card or CEATA
hard disk drive
* Support for 1-bit and 4-bit SD modes(need to determine which mode is used on TASCAM)
* Support for 1-bit, 4-bit and 8-bit MMC modes
* Support for 4-bit and 8-bit CE-ATA hard disk drives  

Select appropriate IC for switching between SD cards(due by 11/21 meeting)
* Most SD card MUXs I've found so far only support 2 additional cards, may be necessary to use a combination of devices. 


Week ending 1/11/15
========
###### **Completed Tasks:** 

Communicated with group.  
Getting familiar with github, testing via WPR post.  

###### **Tasks for Next Week:**

TBD