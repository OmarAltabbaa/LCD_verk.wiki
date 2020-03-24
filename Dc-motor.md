## 1. Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor?

* DC motors spin freely when powered by a DC current. These motors spin freely when powered and have no precise positioning.

* Stepper motors have two or more separate coils that need to be powered in a particular sequence. On account of this, the shaft moves in small "step" increments as the power is cycled between coils. These motors are good for precise positioning and speed control, particularly when you need a motor that can spin spin 360 degrees.

## 2. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?

* DC motors spin freely and have no precise positioning. Servo motors are specialized DC motors but have limited rotation and are capable of being directed to move to a really precise position.

## 3. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst?

* To control direction you can use different mechanical parts like an off-center weight on a rotary shaft, a pulley, gears, a cam, linkages, or tracks. Each of these can control a different type of movement.

## 4. Hvað gerir transistor?

* A transistor is an electronic component that takes a small amount of current and amplifies it.

## 5. Hver er munurinn á NPN og PNP transistorum?

* An NPN transistor is similar to two diodes with very thin P-region sandwiched between two N-regions. A PNP transistor on the other hand, works opposite of an NPN transistor. It has two P-regions and a very small N-region in the middle. On account of this it is reverse biased between the base and emitter. Thus, when a current is applied, this reverse bias works like a diode and stops electricity from flowing.

# 3:
## 1. Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?

* PWM allows for the delivering energy through a succession of pulses rather than a continuously varying (analog) signal.

## 2. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors?

* The DC motor is likely to use more power than an Arduino digital output can handle directly and would damage the Arduino without devides to limit the flow of current such a transistor. The resistor limits the current flowing into the transistor through the base. Diode allows for flow of electricity in one direction