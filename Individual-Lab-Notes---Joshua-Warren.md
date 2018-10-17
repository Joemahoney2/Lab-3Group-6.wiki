# Joshua Warren #
## Organized Chronologically: ##
* [[September|https://github.com/Joemahoney2/Lab-3Group-6/wiki/Individual-Lab-Notes---Joshua-Warren#september]]  
    * Week 1 (12 - 18)  
    * Week 2 (19 - 25)  
    * Week 3 (26 - 2)  
* October  
    * Week Interim (3 - 9)  

### September ###
#### Week 1: Sept. 12 - 18 ####
> I assume the usual initialization of a project in project lab (fear, confusion, planning, research, the usu). However, since I'm a numpty and didn't read the fine print, I am writing this entry much farther in the future.  

#### Week 2: Sept. 19 - 25 ####
> I began researching OpenCV and its applications in regards to this project. I, along with Joseph Mahoney, decided to begin the project by using the Texas Instruments CC3220SF as the MCU for this project. We believe it will make prototyping and determining system requirements easier, so we can decide on a fitting microcontroller later. I suggested that we use the Dagu Rover 5 chassis to build our rover on, because it can be checked out from the stock room and used for prototyping quickly. I also created the rovers internal software diagram (**LINK NEEDED**) that we will base the rovers command software off of.  

#### Week 3: Sept. 26 - Oct. 2 ####
> Joe and I continued attempting to control the CC3220 over a Wi-Fi network. The group began using a Magendara IP camera as the camera to be mounted on the rover and give us video feed. Adam and I have so far been successful in streaming its video over a Wi-Fi network, so I am beginning to look into integrating an IP camera into OpenCV code.  

***

### October ###
#### Interim Week: Oct. 3 - 9 ####
> Oct. 5:  
During the week 3 presentation (Oct. 3rd), the group was informed that the network that was available in the first floor lab had since been turned off, removed, or otherwise rendered unusable. This meant that we had to re-evaluate the project specifications. We decided to use 2 raspberry pi zeroes with camera modules mounted on them for the IP cameras since those would be easier to connect directly to. We also decided to switch to Bluetooth communication for sending commands to the rovers. So today, I created a new project to write code for the MSP430G2553 and started writing code for basic movement.  

> Oct. 6:  
**START WRITING HERE**

> Oct. 7 - 9:  
I began trying to use UART to communicate with the MSP430G2553 through the software serial line built in to the MSP430G2 launchpad that it was mounted in. While working on this, I ran into an issue where Code Composer Studio(CCS) would crash every time it tried to send a command to the launchpad over the USB UART connection. Texas Instruments suggestion was to re-install CCS. I won't explain all the problems I ran into in doing this. In the end, I ended up spending 18 hours over 3 days trying to get CCS to install, boot, and connect to the launchpad through UART. I ended up back where I started, since CCS still crashed when trying to send commands. I feel that the lesson to be learned here is that sometimes you should just find a different tool for the job.