The mode of debugging the OS depends on which part of the OS and what state the CPU is in. 
The OS version will be the earliest that method works. (Ex stage 1-> bluefire-00.00.01)

* Stage 1 and real mode  
 `cd /media/sf_blue_fire_os/bluefire-00.00/bluefire-00.00.01/build/; ./launch_bochs.sh 16`
  - Breakpoints are set with the actual address.  
  - So 0x7c00   
   `GDB-> bp *0x7c00`   

* Stage 2 and real and unreal mode  
 `cd /media/sf_blue_fire_os/bluefire-00.00/bluefire-00.00.02/build/; ./launch_bochs.sh 16`
  - Breakpoints are set for the instruction pointer with the code segment removed.  
  - So 0x8120   
   `GDB-> bp *0x0120`
  - All other code instances will trigger. 

* Stage 2 and protect mode.  
  `cd /media/sf_blue_fire_os/bluefire-00.00/bluefire-00.00.03/build/; ./launch_bochs.sh 32`
  - Initiated by   
  `jmp	0x8:protect_mode_start`   
 
  