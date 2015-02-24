Rev.4.

Last Edited: February 6, 2015

Rev.3: March 10, 2014

Rev.1: February 1, 2014

&nbsp;

| **Variable** | **Excel Label** | **Format** | **Description** | **Past Changes** |
| --- | --- | --- | --- | --- |
| Latitude | Lat | Long double (64bit floating point) | The latitude location of the airplane in degrees. | &nbsp; |
| Longitude | Lon | Long double (64bit floating point) | The longitude location of the airplane in degrees. | &nbsp; |
| Time | Time | Float (32 bit floating point) | The time as a UTC time stamp. | &nbsp; |
| Pitch | Pitch | Float | The current state estimation of the pitch of the aircraft. | &nbsp; |
| Roll | Roll | Float | The current state estimation of the roll of the aircraft. | &nbsp; |
| Yaw | Yaw | Float | The current state estimation of the yaw of the aircraft according to the magnetometer | &nbsp; |
| Pitch Rate | Pitch\_rate | Float | The gyroscope sensor data. The rate of rotation of the aircraft in radians per second. | &nbsp; |
| Roll Rate | Roll\_rate | Float | The gyroscope sensor data. The rate of rotation of the aircraft in radians per second. | &nbsp; |
| Yaw Rate | Yaw\_rate | Float | The gyroscope sensor data. The rate of rotation of the aircraft in radians per second. | &nbsp; |
| Derivative Gain | Kd\_gain | Float | A predetermined gain value for a PID loop. Typically used for tuning and debugging purposes. | &nbsp; |
| Proportional Gain | Kp\_gain | Float | A predetermined gain value for a PID loop. Typically used for tuning and debugging purposes. | &nbsp; |
| Integral Gain | Ki\_gain | Float | A predetermined gain value for a PID loop. Typically used for tuning and debugging purposes. | &nbsp; |
| Heading | Heading | Float | The GPS heading of the aircraft in degrees ranging from 0 to 360. | &nbsp; |
| Ground Speed | Ground\_speed | Float | The ground speed of the aircraft in meters per second. | &nbsp; |
| Pitch Setpoint | Pitch\_setpoint | Float | The autopilot-controlled setpoint for the pitch angle in degrees. | &nbsp; |
| Roll Setpoint | Roll\_setpoint | Float | The autopilot-controlled setpoint for the Roll angle in degrees. | &nbsp; |
| Heading Setpoint | heading\_setpoint | Float | The autopilot-controlled setpoint for the heading angle in degrees. | &nbsp; |
| Throttle Setpoint | Throttle\_setpoint | Float | The autopilot-controlled setpoint for the propeller speed in terms of percentage (0-100%) | &nbsp; |
| Altitude Setpoint | altitude\_setpoint | Float | The autopilot-controlled setpoint for the altitude above mean sea level. (in meters) | -Added in Rev. 2 |
| Altitude | altitude | Float | The altitude of the plane above the mean sea level (in meters) | -Added in Rev. 2 |
| Pitch Setpoint (Controller) | int\_pitch\_setpoint | Float | The user input for the Pitch angle in arbitrary timer tick units. | -Variable prefix changed from "controller\_" to "int\_" |
| Roll Setpoint(Controller) | int\_roll\_setpoint | Float | The user input for the Roll angle in arbitrary timer tick units. | -Variable prefix changed from "controller\_" to "int\_" |
| Yaw Setpoint (Controller) | int\_yaw\_setpoint | Float | The user input for the yaw angle in arbitrary timer tick units. | -Variable prefix changed from "controller\_" to "int\_" |
| Last Wireless Command Sent&Received | lastCommandSent | int | This is a combination of the command number (commands.h) multiplied by 100. For every subsequent call, the number is incremented by 1.For example, if the return home command was called 5 times, this variable would be equal to: _4105_ | -Added in Rev. 4 |
| Error Codes | errorCodes | Unsigned int | Signals any problems that may be occurring or have occurred.This value is retrieved from StartupErrorCodes.c. The possible values are (and any binary combination):0b0000000000000000: No Errors0b0000000000000001:Power on reset occurred.0b0000000000000010:Brown out reset occurred.0b0000000000000100:Idle Mode Reset Occurred.0b0000000000001000:Sleep Mode Reset Occurred.0b0000000000010000:Software Watch Dog Timer Reset Occurred.0b0000000000100000:Software Reset Occurred.0b0000000001000000:External Reset Occurred.0b0000000010000000:Voltage Regulator Reset Occurred.0b0000000100000000:Illegal Opcode Reset Occurred.0b0000001000000000:Trap Reset Occurred.0b1000000000000000:UHF Switch is ON (Can be used to indicate joystick controller connection) | -Added in Rev. 4 |
| Camera Counter | cameraCounter | Unsigned Int | Every time the camera is triggered, this value increases by one. This allows one to keep track which picture corresponds to what data. | -Added in Rev. 4 |
| Waypoint Index | waypointIndex | Char | Indicates what waypoint the vehicle is attempting to get to.-1 - indicates that the vehicle is going "HOME"Any other value indicates the waypoint in the order that it was added. | -Added in Rev. 4 |
| Controller Status Indicator | Editing\_gain | Char | An indicator that depicts which gain values are currently being changed.0x00 = Manual Mode0x01 = Yaw0x02 = Pitch0x03 = Roll0x04 = Heading0x05 = Altitude0x06 = Throttle | -A manual mode indicator was added (2014-02-23)-Indicator now only displays the control parameter not the type of gain(ki,kd,kp) (2014-03-10) |
| GPS Status Indicator | Gps\_status | Char | An indicator that depicts the number of satellites connected, as well as the status of the gps fix. Format:0x<GPS Fix><Satellites>&nbsp;For example:0x00 = No GPS Fix, 0 Satellites0x1A = GPS Fix, 10 Satellites0x24 = DGPS Fix, 4 Satellites&nbsp; | -Added in Rev. 2 |
| Battery Level Indicator | batteryLevel | Char | This indicator provides the battery level as a percentage (%) of the original battery capacity specified in the voltageSensor.c/h files. | -Added in Rev. 4 |

&nbsp;