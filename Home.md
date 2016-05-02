Welcome to the OpenSJ_Bluz wiki!

== OpenSJ Bluz ==

== Abstract ==
This section should be a couple lines to describe what your project does.

== Objectives & Introduction ==
Show list of your objectives.  This section includes the high level details of your project.  You can write about the various sensors or peripherals you used to get your project completed.

* Bluetooth Low Energy(BLE) is powerful technology and now it’s available for everyone because it is inexpensive and less complex than it’s older brother, Bluetooth classic.
* Bluetooth Low Energy is incredibly flexible; anyone can create a custom profile for specific applications and still adhere to the Bluetooth SIG.

=== Overview ===
[[File:S16_244_OSJBZ_IMG_4.png|600px|centre|thumb|Bluetooth Generic Block Diagram]]
Let’s first talk basic terminology and then go into details:

* '''Master''' (or '''“central“''') devices scan for other devices. Usually, the master is a smartphone/tablet/PC (Bluetooth Smart Device).
* '''Slave''' (or '''“peripheral“''') devices advertise and wait for connections. Usually, the slave is a small device like a fitness tracker or a smartwatch.
* '''Client''' devices access remote resources over a BLE link using the GATT protocol. Usually, the master is also the client but that is not required.
* '''Server''' devices have a local database and access control methods, and provide resources to the remote client. Usually, the slave is also the server (again, that is not required)
* A device can switch between a Master and Slave but it cannot be both at the same time.
* A device can be a Server and Client at the same time.
* You can use '''read, write, notify,''' or '''indicate''' operations to move data between the client and the server.
* '''Read''' and '''write''' operations are requested by the client and the server responds (or acknowledges).
* '''Notify''' and '''indicate''' operations are enabled by the client but initiated by the server, providing a way to push data to the client.
* '''Notifications''' are unacknowledged, while '''indications''' are acknowledged. Notifications are therefore faster, but less reliable.

==== Master vs Slave ====

* So what is the difference between a master and a slave? First let me remind you that a master and a slave is not interchangeable with client/server.
* A master (or Central) is the BLE device that initiates an outgoing connection request to an advertising peripheral device.
* A slave (or Peripheral) is the BLE device which accepts an incoming connection request after advertising.
* A slave can only be connected to one master, but a master can be connected to multiple slaves. In the smartwatch example, your iPhone can theoretically connect to multiple smartwatches at the same time. However, your smartwatch can only ever connect to one smartphone at a time.

* There is no limit in the Bluetooth SIG on the number of slaves a master can connect to. Generally this will be limited by the BLE technology or Bluetooth stack you use.

==== Client vs Server ====

Let’s move on to the differences between a GATT server and a GATT client

* A GATT client is a device which accesses data on the remote GATT server via read, write, notify, or indicate operations.
* A GATT server is a device which stores data locally and provides data access methods to a remote GATT client.

You can easily see that it is possible for a device to be a GATT server and a GATT client at the same time. While it is most common for the slave (peripheral) device to be the GATT server and the master (central) device to be the GATT client, this is not required. The GATT functionality of a device is logically separate from the master/slave role. The master/slave roles control how the BLE radio connection is managed, and the client/server roles are dictated by the storage and flow of data.

=== Team Members & Responsibilities ===
*  [http://www.linkedin.com/in/dhruvkakadiya Dhruv Kakadiya]
*  Surojit Sengupta

== Schedule ==
Show a simple table or figures that show your scheduled as planned before you started working on the project.  Then in another table column, write down the actual schedule so that readers can see the planned vs. actual goals.  The point of the schedule is for readers to assess how to pace themselves if they are doing a similar project.

'''Team Schedule'''
{| class="wikitable"
|-
! scope="col"| SI No.
! scope="col"| Start Date 
! scope="col"| End Date
! scope="col"| Task 
! scope="col"| Team Member
! scope="col"| Status
! scope="col"| Actual Completion Date
|-
! scope="row"| 1
| 03/12/2016
| 03/22/2016
| 
*Understanding the requirements and having initial team discussions on approach to be followed to carry out project
*Forming sub-teams and assigning individual modules to each sub-team
| -
| Completed
| 03/21/2016
|-
! scope="row"| 2
| 03/22/2016
| 03/27/2016
| Following up on hardware components procurement through team discussions, PCB design
| Dhruv
| Completed
| 03/26/2016
|-
! scope="row"| 3
| 03/27/2016
| 03/29/2016
| Finding out a way to program Bluefruit Module using SW(serial wire) interface.
| Dhruv
| Completed
| 03/30/2016
|-
! scope="row"| 4
| 03/29/2016
| 04/1/2016
| Implement HRS(Heart Rate Sensor) Profile on BlueFruit Module
| Dhruv, Surojit
| Completed
| 04/1/2016
|-
! scope="row"| 5
| 04/1/2016
| 04/4/2016
| Implement Nordic UART Service to send and receive data from UART ( Wireless UART ) and check communication using Nordic Master Control Panel Application
| Dhruv, Surojit
| Completed
| 04/4/2016
|-
! scope="row"| 6
| 04/4/2016
| 04/10/2016
| Create individual BLE profile for each sensor (Accelerometer, Temperature, Light etc.)
| Dhruv, Surojit
| Completed
| 04/12/2016
|-
! scope="row"| 7
| 04/10/2016
| 04/25/2016
| Create simple BLE Android application to receive sensor data in appropriate BLE service
| Dhruv, Surojit
| Incomplete
| -
|-
! scope="row"| 8
| 04/25/2016
| 04/30/2016
| Create user defined GATT services and broadcast individual sensor data in individual services and plot real time graphs on Android
| Surojit
| Incomplete
| - 
|-
! scope="row"| 9
| 04/30/2016
| 05/10/2016
| PCB and Firmware testing and debugging, Pushing all data to the cloud
| Dhruv, Surojit
| Incomplete
| -
|-
|}

== Parts List & Cost ==
Give a simple list of the cost of your project broken down by components.  Do not write long stories here.
{| class="wikitable"
|-
! scope="col"| Item#
! scope="col"| Part Desciption
! scope="col"| Vendor
! scope="col"| Qty
! scope="col"| Cost
|-
! scope="row"| 1
| Bluefruit UART BLE Module
| [https://www.adafruit.com/product/2479 Adafruit]
| 1
| $23.75
|-
! scope="row"| 2
| SJOne board
| CmpE Department
| 1
| $80
|-
! scope="row"| 3
| nRF51DK
| [http://www.mouser.com/ProductDetail/Nordic-Semiconductor/nRF51-DK/?qs=4PbAv7ewtYzcFV5T1iMmMg%3D%3D Mouser]
| 1
| $39
|-
! scope="row"| 
| Total Cost
|  
|
| $150
|-
|}

== Design & Implementation ==
The design section can go over your hardware and software design.  Organize this section using sub-sections that go over your design and implementation.

=== Hardware Design ===
Discuss your hardware design here.  Show detailed schematics, and the interface here.
==== Technical Specifications for Bluefruit BLE module ====
* Nordic nRF51822 - ARM Cortex M0 core running at 16MHz
* 256KB flash memory
* 32KB SRAM
* Peak current draw <20mA (radio actively transmitting/receiving)
* Transport: UART typically @ 9600 baud with HW flow control (Configurable)
* 5V-safe inputs
* On-board 3.3V voltage regulation
* Bootloader with support for safe OTA firmware updates
* Supports Central and Peripheral mode
* Supports Bluetooth Smart protocol stacks 
* On air compatible with nRF24L series

==== Front side breakouts ====
[[File:S16_244_OSJBZ_IMG_1.jpg|600px|centre|thumb|Bluefruit module front pin outs]]

==== Power pins ====

* '''VIN''' - This is the power supply for the module, supply with 3.3-16V power supply input. This will be regulated down to 3.3V to run the chip
* '''GND''' - The common/GND pin for power and logic

==== UART pins ====

* '''TXO''' - This is the UART Transmit pin out of the breakout (Bluefruit LE --> SJOne), it's at 3.3V logic level.
* '''RXI''' - This is the UART Receive pin into the breakout (SJOne--> Bluefruit LE). This has a logic level shifter on it, you can use 3-5V logic.
* '''CTS''' - Clear to Send hardware flow control pin into the the breakou (SJOne--> Bluefruit LE). Use this pin to tell the Bluefruit that it can send data back to the SJOne over the TXO pin. This pin is pulled high by default and must be set to ground in order to enable data transfer out! If you do not need hardware flow control, tie this pin to ground it is a level shifted pin, you can use 3-5V logic
* '''RTS''' - Read to Send flow control pin out of the module (Bluefruit LE --> SJOne). This pin will be low when its fine to send data to the Bluefruit. In general, at 9600 baud we haven't seen a need for this pin, but you can watch it for full flow control! This pin is 3.3V out

==== Other pins ====

* '''MOD''' - Mode Selection. The Bluefruit has two modes, Command and Data. You can keep this pin disconnected, and use the slide switch to select the mode. Or, you can control the mode by setting this pin voltage, it will override the switch setting!  High = Command Mode, Low = UART/DATA mode. This pin is level shifted, you can use 3-5V logic
* '''DFU''' - Setting this pin low when you power the device up will force the Bluefruit LE module to enter a special firmware update mode to update the firmware over the air.  Once the device is powered up, this pin can also be used to perform a factory reset.  Wire the pin to GND for >5s until the two LEDs start to blink, then release the pin (set it to 5V or logic high) and a factory reset will be performed.

==== Reverse side breakouts ====
* Reverse side pin outs for Bluefruit module is as per below.
[[File:S16_244_OSJBZ_IMG_2.jpg|600px|centre|thumb|Bluefruit module back pin outs]]

* '''Opt VBat''' - One can solder on a JST 2-PH connector, this will let us easily plug in a Lithium Ion or other battery pack. This connector pad is diode protected so we can use both Vin and VBat and the regulator will automatically switch to the higher voltage

* '''Opt. 32 KHz''' - It is for some funky low power work, in that case one can solder 32khz oscillator.

* '''SWC''' - This is the SWD clock pin, 3v logic.

* '''SWD''' - This is the SWD data pin, 3v logic.

* '''3Vo''' - This is the output from the 3V regulator, for testing and also if one really need regulated 3V, up to 250mA available

* '''FCR''' - This is the factory reset pin.  Tie this pad to ground while powering up the module and it will factory reset.

=== Hardware Interface ===
In this section, you can describe how your hardware communicates, such as which BUSes used.  You can discuss your driver implementation here, such that the '''Software Design''' section is isolated to talk about high level workings rather than inner working of your project.

=== Software Design ===
Show your software design.  For example, if you are designing an MP3 Player, show the tasks that you are using, and what they are doing at a high level.  Do not show the details of the code.  For example, do not show exact code, but you may show psuedocode and fragments of code.  Keep in mind that you are showing DESIGN of your software, not the inner workings of it.

==== Needed Software tools to program nRF51822 Bluefruit module ====
* nRFgo Studio
* nRF51 Software Development Kit (SDKv8.0.0)
* Keil IDE
* S110 nRF51822 SoftDevice
* S110 SoftDevice programming tools
* Nordic Master Control Panel Android/iOS application
* Segger J-Link Programmer

=== Implementation ===
This section includes implementation, but again, not the details, just the high level.  For example, you can list the steps it takes to communicate over a sensor, or the steps needed to write a page of memory onto SPI Flash.  You can include sub-sections for each of your component implementation.

==== Software UART Configuration ====
{| class="wikitable"
|+ Bluefruit Pin Connection Table
|-
! scope="col"| '''Description'''
! scope="col"| '''Interface'''
! scope="col"| '''Bluefruit Port'''
! scope="col"| '''SJOne Board Port'''
|-
| Supply Voltage
| N/A
| Vcc
| 3.3 V
|-
| Ground
| N/A
| GND
| GND
|-
| Bluefruit Module
| UART3
|
 P0.10 -> Rx
 P0.9  -> Tx 
|
 Channel 1 -> TxD3
 Channel 2 -> RxD3
|-
| MODE
| Data/Command mode selection
| MOD
| P2.0
|-
| DFU select
| Device Firmware Update
| DFU
| P2.1
|-
|}

==== Keil Projects Configuration for the SEGGER Debugger ====
1. Double click on the uvision project file to open the Keil uVision IDE.<br>
2. Click "Target Options" on the toolbar or click "Project" menu and select "Options for Target".
[[File:S16_244_OSJBZ_IMG_3.png|600px|center|thumb|Keil Target Configuration]]

3. Under the Debug tab in the Use list, select J-LINK / J-Trace Cortex option as shown in Figure below.<br>
4. Click Settings as shown in Figure 36. Both the SEGGER Control Panel and the Keil Target Driver Setup will open.<br>
[[File:S16_244_OSJBZ_IMG_JLinkDebuggerSetting.png|600px|center|thumb|Selecting JLink debugger in Keil]]

5. Click the Debug tab. Set Port to SW and Max Clock to 1 MHz. Make sure that SN and IDCODE are populated as seen in Figure below and click OK. <br>
[[File:S16_244_OSJBZ_IMG_DebugSettings.png|600px|center|thumb|Debug settings]]

6. Select the J-Link device for target programming and provide the appropriate code memory algorithm. <br>
[[File:S16_244_OSJBZ_IMG_FlashSettings.png|600px|center|thumb|Flash settings]]

7. If the J-Link serial number appears in the SN field, the device is properly installed. The default settings can be accepted by clicking OK, closing both the SEGGER Control Panel and Keil target Driver Setup. <br>

==== Building Android Application ====

== Testing & Technical Challenges ==
Describe the challenges of your project.  What advise would you give yourself or someone else if your project can be started from scratch again?
Make a smooth transition to testing section and described what it took to test your project.

Include sub-sections that list out a problem and solution, such as:

=== UART Communication Challenge ===
* '''Problem''' - Tried to communicate between SJOne and Bluefruit module over UART interface with built-in firmware, but not able to receive data correctly as HW flow control was enabled in Nordic firmware.
* '''Solution''' - Flashed new firmware in Bluefruit module with turning off HW flow control for UART interface.

=== nRF51822 Firmware Update Challenge===
* '''Problem''' - Updated inbuilt firmware which comes with Bluefruit module using Device Firmware Update service to turn off hardware flow control in UART interface, it updates successfully but then that firmware was not working as expected because of crystal settings which are being used for Bluetooth Softdevice drivers.
* '''Solution''' - DFU service was not available to use as we have updated firmware with wrong settings so need to upload now new firmware using Serial Wire Debug(SWD) Programmer. Then we have updated new firmware with crystal settings '''"NRF_CLOCK_LFCLKSRC_RC_250_PPM_250MS_CALIBRATION"''' (On chip Low Frquency Crystal) using nRFGoStudio Software. Then each time we have used SWD programmer to flash any new version of firmware.

== Conclusion ==
Conclude your project here.  You can recap your testing and problems.  You should address the "so what" part here to indicate what you ultimately learnt from this project.  How has this project increased your knowledge?

=== Project Video ===
Upload a video of your project and post the link here.

=== Project Source Code ===
*  [https://github.com/dhruvkakadiya/OpenSJ_Bluz GitHub Source Code]

== References ==
=== Acknowledgement ===
Any acknowledgement that you may wish to provide can be included here.

=== References Used ===
List any references used in project.
* [https://learn.adafruit.com/downloads/pdf/introducing-the-adafruit-bluefruit-le-uart-friend.pdf Adafruit Bluefruit LE UART Friend module datasheet]
* [https://www.nordicsemi.com/eng/Products/Bluetooth-Smart-Bluetooth-low-energy/nRF51822 nRF51822 Documentation]
* [https://developer.nordicsemi.com/nRF5_SDK/nRF51_SDK_v10.x.x nRF51_SDK_v10 - Software Development Kit for Nordic BLE development]
* [https://devzone.nordicsemi.com/tutorials/ Nordic Development Tutorials and forum]
* [https://www.youtube.com/playlist?list=PLx_tBuQ_KSqEEWe_L8VlOS1wfuYdNRAkx Nordic Training Videos]
* [https://www.adafruit.com/products/2209 Segger J Link Debugger tool]
* [https://www.adafruit.com/product/2269 Bluefruit LE Sniffer]
* [https://github.com/adafruit/Adafruit_BLESniffer_Python Python api for BLE sniffer]
* [https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend/dfu-updates DFU Updates]
* [https://github.com/adafruit/Adafruit_BluefruitLE_Firmware Sample firmware images for Bluefruit module]
* [https://github.com/adafruit/Adafruit_BluefruitLE_nRF51 Bluefruit Arduino example codes]

=== Appendix ===
You can list the references you used.

=== Scratch pad ===
1. Collect sensor data from all the sensors <br>
a. IMU<br>
b. Temp<br>
c. Light<br>

Collect values and transmit over individual BLE service nrf51822 -> no OS. <br>
Put OS on top of that and replace NORDIC BLE UART , with own ble service and use specific UUID<br>

Profiles -> <br>

Light Sensor (Notify/Indicate/Raw read)<br>

Reading for BLE overview -<br>
http://mbientlab.com/blog/bluetooth-low-energy-introduction/<br>

BLE Part<br>
https://www.adafruit.com/product/2479<br>

Try and implement FreeRTOS / RTX on the AdaFruit BLE nordic Part<br>

Surojit - Start with the Android side of things [04/23/2016]<br>
==> Balance a ball based on mobile app based on IMU reading from board.<br>
==> Real time graph for each of the Sensor Readings.<br>
==> Push data on to cloud<br>

* Dhruv- 1 sensor and BLE nordic and tune it , Make BLE profile (Temperature) [04/23/2016]
* Dhruv- 1 more sensor and BLE nordic , Make BLE profile (Light) [04/23/2016]
* Surojit - 1 more sensor and BLE nordic , Make BLE profile (IMU) [04/17/2016]
* Dhruv   - FreeRTOS [04/23/2016]

Extra Credit<br>
Over the Air Update (OTA)

