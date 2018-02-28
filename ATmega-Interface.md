# ATmega Interface Commands
This covers the interface between the ATmega and a higher level brain. The protocol used between the two is UART, you can find more info on UART online. Here you can find out what commands can be sent and what is expected to be sent. [ATmega firmware](https://github.com/SIUE-ARC/ROS-Phoenixbot-Arduino-Firmware/tree/master) git link. Make sure your on the correct branch. Most of the source code will be in driver.ino

## Analog Read Command
**Description:** Reads the value from the specified analog pin

Serial Sequence: `'a' [id]` // Example: `a 0`

 * `A` or `a`
 * `[id]` if the specified pin to read from

```
 case 'A':
 case 'a':
   int pinNum;
   pinNum = (int)Serial.parseInt();
   Serial.read();//read \r
   Serial.println(analogRead(analog[pinNum]));
```

**Helpful Links:** [Arduino AnalogRead Command](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/) | [Analog Signal Wiki](https://en.wikipedia.org/wiki/Analog_signal)

## Digital Read Command
**Description:** Reads the value of the specified pin

Serial Sequence: `'d' [id]` Example: `d 5`

*  `'D'` or `'d'` specifies the Digital Command
*  `[id]` is the specified pin to read from
*  Digital is either HIGH or LOW (0 or 1)


**Firmware code:**
```
case 'D':
case 'd':
   int pinNumber;
   pinNumber = (int)Serial.parseInt();
   Serial.read();//read \r
   Serial.println(digitalRead(digital[pinNumber]));
   break;
```

**Helpful Links:** [Arduino Digital Write](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/)

## Pulse Width Modulation (PWM) Command
**Description:** Writes a PWM wave to a specified pin.

**Serial Sequence:** `'p' [id] [value]`   Example:  `p 11 140`

* `P` or `p` works this identifies the command being sent in the firmware 
* `[id]` is an integer that is used when selecting the PWM  (This really is an index to an array of PWM's set up in the firmware that link to pins on the ATmega) Currently 0-11 are your choices
* `[value]` is an integer that is the duty cycle of your PWM range is 0-255, 0 being always off and 255 always on

**Firmware Code:**
```
// Pulse Width Modulation (PWM)
case 'P':
case 'p':
  id = (int)Serial.parseInt(); // read in int
  value = (int)Serial.parseInt();
  analogWrite(pwm[id],value); // Write the value to the pin
  Serial.read(); // read out extra \r
  break;
```
**Helpful Links:** [Arduino analogWrite Command](https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/) | [Sparkfun Article on PWM](https://learn.sparkfun.com/tutorials/pulse-width-modulation) | [PWM Wiki](https://en.wikipedia.org/wiki/Pulse-width_modulation) | 

## Solenoid Command
**Description:** Actuates a Solenoid(Push/Pull)

Serial Sequence: `'s' [id] [state]` Example: `s 5 0`

* `S` or `s` determines solenoid command
* `[id]` an integer that selects the solenoid
* `[state]` a 0 or 1 that determines the state of the solenoid

**Firmware code:**
```
case 'S':
case 's':
   while(Serial.available() <=0);
   pickSolenoid = Serial.parseInt();
   solenoidState  = Serial.parseInt();
   digitalWrite(solenoid[pickSolenoid],solenoidState);
   Serial.read();
   break;
```

**Helpful Links:** [Solenoid Wiki](https://en.wikipedia.org/wiki/Solenoid) | [Solenoid Arduino Example](http://www.instructables.com/id/Controlling-solenoids-with-arduino/)

## Motor Command
**Description:** Sets the motor speed

Serial Sequence: `'m' [id] [speed]` Example: `m l -500`

* `M` or `m` signifies the motor command
* `[id]` `l`/`L` or `r`/`R` signifies which motor
* `[speed]` speed of motor -500 to 500, 0 being neutral, 500 fastest forward direction, -500 fastest reversed direction
* Note that `l` and `r` motor actually control 2 motors each that are linked to the same PWM signal. Currently can only control `l` and `r` motors. 
* This command actually uses servo.WriteMicroseconds command to write to a motor controller that translates it to the motor

**Firmware code:**
```
case 'M':
case 'm':
   while(Serial.available() <= 0);
   motor = Serial.read();
   speed = (int)Serial.parseInt();
   if(motor == 'l' || motor == 'L')
   {
       servos[0].writeMicroseconds(ZEROPOINT + speed);
   }
   else if(motor == 'r' || motor == 'R')
   {
       servos[2].writeMicroseconds(ZEROPOINT + speed);
   }
   else
   {
       Serial.println("Error with motor input");
   }
   Serial.read(); //Read out extra \r
   break;
```

**Helpful Links:** [Motor Controller](https://www.vexrobotics.com/217-9191.html) | [Motor Controller 2](https://www.vexrobotics.com/217-9090.html) | [Motor control through PWM's](https://www.allaboutcircuits.com/textbook/semiconductors/chpt-11/pulse-width-modulation/) | [H-Bridge Wiki](https://en.wikipedia.org/wiki/H_bridge)





## Template
**Description:** Description Example

Serial Sequence: `code` Example: `code`

* Notes on sequence
* additional note on sequence


**Firmware code:**
```
firmware
```

**Helpful Links:** []()



