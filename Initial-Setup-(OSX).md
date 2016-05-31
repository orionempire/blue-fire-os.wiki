# Setup IDE
- Download http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/mars2
- Unzip into Applications
- (?Install Java)
- File -> Import... -> Git -> Project from Git -> Clone URI -> (https://github.com/orionempire/blue-fire-os) -> (select location(/Users/\<name>/git/blue-fire-os)) -> Import as a general project

# Setup Build Server
- Download and Install Ubuntu 14.04 LTS in virtualbox. (Later versions wont work as bochs does not have GDB stubs enabled)
- sudo apt-get install bochs bochs-sdl nasm gcc-multilib
- share location(/Users/\<name>/git/blue-fire-os/blue_fire_os) with virtualbox
- sudo vi /etc/group
- change entry to `vboxsf:x:999:<user>`

# Build and run
- In Ubuntu build OS  
`#cd /media/sf_blue_fire_os/blue-fire-os/bluefire-00.00/bluefire-00.00.01/`  
`#sudo ./master_build.sh`  
- Launch the OS in bochs  
`#cd /media/sf_blue_fire_os/blue-fire-os/bluefire-00.00/bluefire-00.00.01/build/`  
`#./launch_bochs.sh`

Under construction

- Download eclipse (cpp x64) to /opt/eclipse.
- chown \<user>.\<group> /opt/eclipse
- sudo apt-get install openjdk-7-jre-headless bochs bochs-sdl nasm
- Enable 32 bit compliation in gcc -> sudo apt-get install gcc-multilib
- \<TBD> Import git project or use virtual box (change /etc/groups to `vboxsf:x:999:<user>` )
