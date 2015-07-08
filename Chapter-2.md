Under Construction!
## fix description and memory map

* A screen shot of Chapter 2
![](https://raw.githubusercontent.com/wiki/orionempire/blue-fire-os/images/section_00.00.02/bluefire_00.00.02.png)

### Boot
Bios initialized the system and copied the first sector on the first floppy it finds ending in AA55 in to memory at 0x7C00. It then sets the program counter to 0x7C00. 

### Stage 1
- Prints a welcome message as before. 
- Loads stage 2 in to memory.
    * Needs to convert a fixed number of sectors to a variable place on disk. 
    * Uses LBA mapping.  
* A Memory map of the boot loader at the end of Chapter 2
![](https://raw.githubusercontent.com/wiki/orionempire/blue-fire-os/images/section_00.00.02/memory_00.00.02.png)