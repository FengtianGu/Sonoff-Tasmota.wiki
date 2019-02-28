

* Itead Product Page: http://sonoff.itead.cc/en/products/appliances/sonoff-rf-bridge-433
* Itead Shop: https://www.itead.cc/sonoff-rf-bridge-433.html
* Itead Wiki: https://www.itead.cc/wiki/Sonoff_RF_Bridge_433
* Flash Guide: [How to Flash the RF Bridge](https://github.com/arendst/Sonoff-Tasmota/wiki/How-to-Flash-the-RF-Bridge)   
* RF Bridge 433 R2 Information: https://github.com/arendst/Sonoff-Tasmota/issues/1916

## Overview

The bridge has the *ESP chip*, similar to all other Sonoff boards. This chip can be flashed with the Sonoff-Tasmota software. In addition the bridge has an *RF chip* (433MHz) for which there is a custom firmware commonly referred to as 'Portisch'. The original Sonoff RF firmware is limited. By updating the firmware of the RF chip (EFM8BB1 MCU), new features and types of devices become usable. Tasmota supports the Original Sonoff RF firmware and [Portisch firmware](https://github.com/Portisch/RF-Bridge-EFM8BB1).

The RF upgrade requires wiring the bridge and then flashing the firmware via Sonoff-Tasmota Web UI.


The preparation process outline is as follows:

1. Make sure you read the [Prerequisite](https://github.com/arendst/Sonoff-Tasmota/wiki/Prerequisite) wiki.
2. Connect to the bridge via the four flashing pins. Do not plug anything in the micro USB port.
3. Flash the ESP with Sonoff-Tasmota software
4. Make sure the bridge connects to your wifi.
5. (Optional) Flash the RF firmware with Portisch via the Web UI.
6. You're ready. Now go figure out how to communicate with your 433MHz devices.

## Serial Connection

<img src="https://github.com/arendst/arendst.github.io/blob/master/media/sonoff_bridge_2.jpg" width="250" align="right" />

Please see the [Hardware Preparation](https://github.com/arendst/Sonoff-Tasmota/wiki/Hardware-Preparation) page for general instructions.

As always, you need to access the serial interface. The **four serial pins** (3V3, Rx, Tx, GND) connected to the ESP8285 are available on the 5-pin header just next to the switch as can be seen in the image to the right.

Move the switch towards the 5-pin header, keep the button on the edge pressed and connect the serial programmer.

After programming make sure to move the switch away from the 5-pin header to restore connection to the RF microcontroller. Select device Sonoff Bridge in configuration page!!!

### Video tutorial by alsolh
[![](http://img.youtube.com/vi/XixXbg2T4Ns/0.jpg)](http://www.youtube.com/watch?v=XixXbg2T4Ns "")


## Operation

During normal operation the serial interface is used at 19200 baud to communicate with the RF microcontroller. It is therefore wise to disable serial logging (``seriallog 0``).

The bridge is able to learn up to 16 different remote control commands of fixed code 433 MHz frequency as provided by PT2260, PT2262, PT2264 and EV1527 Transmitters. I was not able to recognize the latest Klik Aan Klik Uit (KaKu) remote control signals but some people managed to use the fixed code KaKu devices like PAR-1000 receiver and PAT-103 transmitter.

Tasmota provides default remote control commands to all 16 keys so you can start using the bridge with a Sonoff 4CH Pro or Sonoff RF device without having the bridge to learn remote control commands.

See [Supported Commands](https://github.com/arendst/Sonoff-Tasmota/wiki/Commands#sonoff-rf-bridge-433) for available specific Sonoff RF Bridge 433 commands.

**IMPORTANT:** In the Module configuration GPIO4 and GPIO5 must be left as **00 None**

## RF Firmware Upgrade
**Attention ⚠️️⚠️️⚠️️ There are 2 versions of the `Sonoff RF Bridge 433`: the `R1` and the `R2 V1.0`. Wiring for `R2 V1.0` RF firmware flashing shown on the right.


<img src="https://github.com/arendst/arendst.github.io/raw/master/media/sonoff_bridge_rffw_upgrade.png" width="300" align="right">

1. This first step will be different depending on your version of the `Sonoff RF Bridge 433`. You will have to connect two wires:
   1. For `R1`: Connect `GPIO4 to C2Ck` and `GPIO5 to C2D`. This wiring will look DIFFERENT than the picture to the right.
   2. For `R2`: Connect `GPIO4 to C2D` and `GPIO5 to C2Ck`. This wiring will look IDENTICAL to the picture on the right.
2. Switch the ON/OFF switch on the board to 'OFF' to switch off the RF.
3. Hold the pairing button while powering up the bridge via the 3.3V & GND pins. (See below if you need the USB power)
4. Go to the Web UI **Firmware Upgrade** > **Upgrade by File Upload**
    * Available since Tasmota v6.0.0a
5. Select the .hex firmware file of your choosing.
    1. In Sonoff-Tasmota package under [tools/fw_efm8bb1](https://github.com/arendst/Sonoff-Tasmota/tree/master/tools/fw_efm8bb1) folder.
        * These are also Portisch firmware but may not be the latest.
    2. Latest [Portisch firmware](https://github.com/Portisch/RF-Bridge-EFM8BB1)
        * Download it by pressing the green 'Download ZIP' button** on the main page. If you download the hex file only, it will be corrupted (error "Magic byte is not 0xE9").
6. Hit **Start Upgrade**. The flashing should complete within 60 seconds.
7. Put the ON/OFF switch on the board back to 'ON' to enable the RF again.

### Optional: USB power while flashing the RF firmware (Hardware R2 only)
_This chapter applies only for R2 and only if you want to use USB for powering the device during EFM flash process._  

Hardware preparation is needed (only for R2!) if you want to use USB for powering the device during EFM flash process.
Shown picture is the Bridge R2 version where two not used copper traces need to be cut if you want to use USB power during updating. These changes can be permanent as they do not interfere with the normal Bridge functionality.

## Portisch Firmware Specific Usage
These chapters only apply to the custom Portisch firmware.

### Learning of Commands with custom Firmware
In order to learn Buttons from your remote, go to the Console of your RFBridge.
There, enter rfraw 177 and push the buttons on your remote. Repeat each button 2-3 times, as the signal may be different for each try.
This will give you a so called B1 code of your button, which needs to be converted to a B0 code (see below).

### Sending of Commands with custom Firmware
The commands learned with the hacked (Portisch-)Firmware **cannot ** be stored in the webinterface. Instead, they must be sent via MQTT:  
`mqtt=">[broker:cmnd/sonoff-8E8329/Backlog:command:ON:RfRaw AAB0210314016703F924180101011001100110010101100110011001010110010101100255; RfRaw 0],`   
Refer to [this](https://github.com/arendst/Sonoff-Tasmota/issues/3973) issue for further information


### Interactive B1 to B0 tool
Here ([link](https://github.com/henfri/bitbuckedconverter/blob/master/BitBucketConverter)) an interactive tool was developed to learn Commands/Codes.  
Process:  
-Run rfraw 177 in your SonOff console -Push all your remote (each Button 2-3 times)  
-Save everything from the console that happened after rfraw 177 to a file, e.g. console.txt  
  
a) Run bitbuckedconverter.py -f console.txt  
b) Run bitbuckedconverter.py -f console.txt -e  
  
In case of a) each line of console.txt will be converted into a B0 string and displayed  
In case of b) each line of console.txt will be converted into a B0 string and send to the Bridge.  
Then:  
* if the device reacted as expeced, you can enter a name of the button (e.g. "light")  
* else enter nothing to try the next  
* repeat this until all lines have been tried  
* The tool will create a list of buttons -and their B0 codes- that have worked (i.e. for which you have specified a name)  
* In the end you can test all of these codes  


### B1 to B0 helping tool
(if you prefer the non interactive version)
After learning how bit bucket works from here [#23](https://github.com/Portisch/RF-Bridge-EFM8BB1/issues/23) this is a python script to help calculate the right 'B0' message to send using 'RfRaw' command in Tasmota from the received 'B1' sniffing message (rename file from 'BitBucketConverter.txt' to 'BitBucketConverter.py'.

[Python Script](https://github.com/Portisch/RF-Bridge-EFM8BB1/files/2374903/BitBucketConverter.txt)

In the command line give the 'B1' message string and the retries value (in decimal):
i.e. BitBucketConverter.py "AA B1 04 07EB 0157 00FD 3EBC 010101010101101001010101101010100103 55" 20

Command Line : "AA B1 04 07EB 0157 00FD 3EBC 010101010101101001010101101010100103 55" 20
Result: 'RfRaw AAB01C041407EB015700FD3EBC01010101010110100101010110101010010355'

### 'Raw sniffing' procedure.
With Portisch suggestions I did the following:
In Tasmota console I sent
***
22:58:44 CMD: **RfRaw AAB155**
***
I then received two consecutive messages.

The first one tells you that you are using one of the new firmware commands
***
22:58:44 MQT: gvf/cega/bridge1/stat/RESULT = **{"RfRaw":"ON"}**
***
The second one tells that the EFM8BB1 RF chip new firmware accepts the command and enters raw sniffing mode ('A0' means 'ACK')
***
22:58:44 MQT: gvf/cega/bridge1/tele/RESULT = **{"RfRaw":{"Data":"AAA055"}}**
***

After that I kept pushing one of the buttons in the remote.
***
22:58:44 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AAA055"}}

22:58:49 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 04 07F0 0128 00F2 3822 010101010101101001010101101010100103 55"}}

22:58:49 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F9 0124 37DC 010101010101101001010101101010100102 55"}}

22:58:50 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F9 0124 37DC 010101010101101001010101101010100102 55"}}

22:58:50 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F4 0126 37D2 010101010101101001010101101010100102 55"}}

22:58:51 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F5 0127 37D2 010101010101101001010101101010100102 55"}}

22:58:52 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F7 0125 37DC 010101010101101001010101101010100102 55"}}

22:58:52 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F9 0125 37D2 010101010101101001010101101010100102 55"}}

22:58:52 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F4 0123 37C8 010101010101101001010101101010100102 55"}}

22:58:53 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F9 0124 37D2 010101010101101001010101101010100102 55"}}

22:58:53 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07FC 011E 37D2 010101010101101001010101101010100102 55"}}

22:58:54 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F8 0125 37D2 010101010101101001010101101010100102 55"}}

22:58:54 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F8 0124 37D2 010101010101101001010101101010100102 55"}}

22:58:55 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F9 0125 37D2 010101010101101001010101101010100102 55"}}

22:58:55 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F8 0122 37C8 010101010101101001010101101010100102 55"}}

22:58:56 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F1 012D 37D2 010101010101101001010101101010100102 55"}}

22:58:57 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F4 0123 37C8 010101010101101001010101101010100102 55"}}

22:58:57 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F8 0128 37C8 010101010101101001010101101010100102 55"}}

22:58:58 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F9 0124 37D2 010101010101101001010101101010100102 55"}}

22:58:58 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F4 0124 37C8 010101010101101001010101101010100102 55"}}

22:58:59 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F9 0124 37C8 010101010101101001010101101010100102 55"}}

22:58:59 MQT: gvf/cega/bridge1/tele/RESULT = {"RfRaw":{"Data":"AA B1 03 07F4 0123 37D2 010101010101101001010101101010100102 55"}}
***
I received a sequence of messages. All starting with 'AA' then 'B1' and the last byte '55'

The reason for pushing the remote button for several seconds is to get enough 'AA B1 ...... 55' sequences to select the best one to be transmitted back.

Then I discarded the sequences with 'data values' not equal.

In the example 'data values' are the '**010101010101101001010101101010100102**' string.

Notice that before that 'data values' string there are several 2 byte values (they are called 'buckets'); they are time values in microseconds. The number of 'buckets' is indicated in a previous byte (in the example a 3 or a 4).

In the example I discarded the first message (it contains 4 buckets, whereas the rest have only 3 buckets).
I then examined the values on the buckets in order to choose the message where more buckets where 'similar'.

For example messages with '_**37D2**_' in the third bucket are good candidates. Messages with '_**0124**_' in the second bucket are also good candidates. First bucket values are very similar; '_**07F8**_' can be a good one.
