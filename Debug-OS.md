The mode of debugging the OS depends on which part of the OS and what state the CPU is in. 
The OS version will be the earliest that method works. (Ex stage 1-> bluefire-00.00.01)

* Stage 1 and real mode  
 `cd /media/sf_blue_fire_os/bluefire-00.00/bluefire-00.00.01/build/; ./launch_bochs.sh 16`
  - breakpoints are set with the actual address.  
   `GDB-> bp *0x7c00`