# Analog Read the Voltage of a Potentiometer
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588-WithPot.jpg"  height="200" align="right">

We're going to make the LED flash speed change by turning a knob.

A _potentiometer_ ('pot' for short) will make a variable _analog voltage_ for us to measure.

We convert _analog voltages_ into numbers in our program using `rAnalogReadA0()`.

Here's a picture of the finished setup.

You'll need to gather one potentiometer, three jumper wires, wire cutters and some wire strippers.

| | | |
|:---:|:---:|:---:|
|<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/bag-of-potentiometers.jpg"  height="150"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ribbon-cable-wire-cutters.jpg"  height="150"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers.jpg"  height="150"> |
| Potentiometers | Jumpers and cutters | Wire Strippers |

## Solder Female Jumper Wires to a Potentiometer

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/pot-jumpers-soldered.jpg"  height="125" align="right">

Here's a photo of what we're making.

Find a potentiometer and *three* wires with jumper sockets (the 'female' type) on one end.  You may need to peel them away from a bigger ribbon.  Leave the three stuck together if you can.  Cut the wires approximately in half.  You might find someone else has a spare set after they cut theirs in half.

Use wire strippers to strip the ends that *don't* have the little jumper plugs.  Twist the bare wires so they are neat and will fit through the holes on the potentiometer body.

| | | |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/cutting-jumpers-in-half.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-stripped-splayed.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-stripped-tidy.jpg"  height="200"> |
| Cut 3 wires in half | Strip ¼" | Twist ends neatly |

Push the wires through the three holes in the potentiometer.  The bare wires should stick out of the back and the long wires should be on the same side as the knob.  If you have trouble getting all three through, just do one and solder it in place; then do the next and so on.  Solder all three wires in place.  Solder from the back.

| | | |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-through-pot-holes.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-through-pot-holes-for-solder.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/pot-soldered.jpg"  height="200"> |
| Push wires in | Solder from back | Done! |

## Insert Microcontroller Into Shield

Find your NodeMCU and a _motor shield_.  Install the MCU in the shield.  We will make a circuit by plugging the potentiometer into the shield.  When you are making your circuit, read the labels on the shield (circled in red), not the ones on the NodeMCU (crossed out in red).


| | | |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-And-MotorShieldHW-588.jpg"  height="250"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588.jpg"  height="250"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-And-MotorShieldHW-588-Screen.jpg"  height="250"> |
| Shield & MCU | MCU **the right way round** | Read labels on shield |

## Plug in the Potentiometer.
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/pot-a0-hookup.jpg" height="300" align="right">

Ignore the colors of the wires.

The wire from the *middle pin* goes to the shield pin labeled `A0`.

The other two wires go to `G` and `3V3`.  G means _Ground_ which is 0V and 3V3 means 3.3V.  Make sure you use the pin labeled `3V3` and **not** the one labeled `VIN`.  Using `VIN` could damage your microcontroller.

Ignore the colors of the wires.

## Now for the Batteries
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/MotorShield-BatteryHookup.jpg"  height="200" align="right">

Find a battery holder and four batteries.  Don't put all four batteries in the holder: leave at least one of the batteries out of your battery holder to avoid an accidental short circuit.

Use a screwdriver to loosen the screws at the edge of the shield labeled `GND` and `VIN`.  Tighten the screws to fasten the red wire to `VIN` and `GND`.  This time the color of the wires matters.  **Red to VIN, Black to GND.**

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588-WithPot.jpg"  height="250" align="right">

The finished thing should look like this photo.  Now you can learn about how to write a program to read the position of the knob [[AnalogRead Potentiometer Code]] or you can skip the programming and just see if it works ([[the easy way|https://github.com/bronzenose/meclub/wiki/AnalogRead-Potentiometer-Code#The-Easy-Way]]).

## The easy way

Find the [`HelloClubFlashPot` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubFlashPot/HelloClubFlashPot.ino) online.  I can show you where it is in your browser.  Create a new program in the Arduino IDE.  Copy all that new code and paste it over your new window (delete or replace the program outline they give you): Select all <kbd>⌘a</kbd> copy <kbd>⌘c</kbd> switch to Arduino IDE, select all <kbd>⌘a</kbd> and replace it by pasting <kbd>⌘v</kbd>.  Save it as `HelloClubFlashPot`.

Compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the LEDs flash speed.
