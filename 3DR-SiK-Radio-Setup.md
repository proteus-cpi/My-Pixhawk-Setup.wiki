The Pixhawk kit came with the 433MHz 3DR SiK compatible radios. 

However when the ground unit was connected the host computer and the remote units connected to "telemetry 1", the link failed to setup, using the QGroundControl application.

* The QGroundControl was able to connect to the Ground Unit Radio and upgrade the firmware.
* However it failed establish connection with the remote unit and hence with the FMU.

Further investigation revealed that the ground unit and air unit had different configurations, thus failing to establish connection [probably because the Ground unit radio firmware got updated when the other unit was off-line!

* Trying to update the firmware using QGroundControl, though was not successful.

The problem was solved by connecting both the radios to the host using USB or USB-to-serial adaptor. The confioguration of the units where manually adjusted to align and updated configuration written into the the EEPROM.
  