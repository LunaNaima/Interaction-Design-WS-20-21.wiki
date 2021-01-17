## Redesign of original idea


Originally, I had a piano concept planned out, with the piano keys playing different snippets of music when pressed. Sadly, I realized that this implementation would be much more pricier than anticipated, so I drew up another concept. <br>
As seen below, my idea is about a keyless door. As she nears her house, the inhabitant can connect her mobile phone to the ESP by bluetooth and send a keyword ("Alohomora") to the ESP. I used the Serial Bluetooth Terminal for this (screenshots can be viewed below). Then, a activation over the touch sensor GPIO number 4 is required for the door to open. This sensor would be hidden outside the door, so only a person who knows its location would be able to enter the building.<br>

![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/Setup%201%20klein1.png?raw=true)<br>
![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/setup%202%201%20klein%201.png?raw=true)<br>

First, I had to establish a serial bluetooth connection between two devices, the ESP32 and my mobile phone. I used the SerialtoSerialBT example library from the Arduino. The code contains the bluetooth library, a check if the bluetooth is properly enabled, the instance "SerialBT", a serial communication baud rate of 115200 (setup) and a loop to send and receive the bluetooth data.<br>
<br>
These screenshots are from the bluetooth setup.<br>

![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/Screenshot_20210117-190801%20klein.png?raw=true)
![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/Screenshot_20210117-190707%20klein.png?raw=true)
![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/Screenshot_20210117-190808%20klein.png?raw=true)
![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/Screenshot_20210117-190917%20klein.png?raw=true)<br>
<br>
This is the code I used and the test communication.<br>
![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/Screenshot%202021-01-17%20190508%20klein.png?raw=true)<br>
![](https://github.com/LunaNaima/LunaNaima.github.io/blob/main/Task%2010/Screenshot%202021-01-17%20190937%20klein.png?raw=true)<br>

