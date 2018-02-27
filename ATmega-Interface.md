# ATmega Interface Commands
This covers the interface between the ATmega and a higher level controller. Here you can find out what commands can be sent and what is expected to be sent. [ATmega firmware](https://github.com/SIUE-ARC/ROS-Phoenixbot-Arduino-Firmware/tree/master) git link. Make sure your on the correct branch. Most of the source code will be in driver.ino
## Analog Read
**Description: **
`Serial Sequence: ['a'] [id] // Example: a 0`
 
## Stepper Motor
**Description: **
Serial Sequence: ['t'] 
* 'T' or 't'

## Pulse Width Modulation (PWM)
**Description: ** 

`Serial Sequence: ['p'][id][value]   Example:  p 11 140`
* 'P' or 'p' works this identifies the command being sent in the firmware 
* [id] is an integer that is used when selecting the PWM  (This really is an index to an array of PWM's set up in the firmware that link to pins on the ATmega) Currently 0-11 our your choices
* [value] is an integer that is the duty cycle of your PWM range is 0-255, 0 being always off and 255 always on


## Encoders

