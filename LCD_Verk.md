# 1:
## 1.Hver er helsti munurinn á Character LCDs og Graphical LCDs?

* Character LCDs are used for displaying texts and icons must only be 5x7 pixels. Graphical LCDs can display both text and images with a much bigger grid of pixels.

## 2.Hvað gerir RS pinninn á LCD?

* The RS pin lets the microcontroller tell the LCD whether it wants to display that data (as in, an ASCII character) or whether it is a command byte (like, change posistion of the cursor).

## 3.Afhverju þarf að tengja RW pinna í jörð ef við erum ekki að nota hann?

* Because the RW pin is used to set the direction.

## 4. Hvað er hægt að birta marga stafi í LCD1602?

* 16

## 5. Ahverju þarf að stýra LCD1602 með nokkrum pinnum (4 eða 8) á sama tíma? útskýrðu!

* The LCD1602 has parallel ports and each pin controls different parts of the screen.
