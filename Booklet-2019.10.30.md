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


# Two Wheel Truck
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/TwoWheelerSketch.jpg"  height="200" align="right">

We're going to make a two-wheel remote truck like this one.  Yours will have bigger wheels.

1) Solder Wires to the Motors;
2) Screw Wires into Motor Shield;
3) Add the batteries (if you haven't already) and a Jumper; and
4) Program with a remote control program.

# Supplies

Collect the following supplies:
* Two motors;
* Two Wheels
* Wire (any colors, but two colors is helpful).  The wire should be "22AWG solid core" on rolls as pictured.
* One Battery holder

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motors-and-wheels.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motors-hookup-supplies.jpg"  height="200">

# 1 Solder wires to the motors

## Cut and strip four pieces of wire

Cut four pieces of wire (2 wires for each of 2 motors = 4 wires).  They should be about as long as the battery holder and motor together (about 5 inches).

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-wire-length.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/strip-quarter-inch-solid-core.jpg"  height="200">

Strip about a quarter of an inch of both ends of all four wires (strip **eight** ends).

## How to Strip Wire

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers.jpg"  height="150" align="right">

We have three kinds of wire strippers. Use whichever you like best.  The red Radioshack strippers are "self adjusting" so you don't need to worry about how thick your wire is.  The other two depend on you putting the wire in the right place for its diameter.

| Open the handles | Pinch | Squeeze Hard |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-0.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-1.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-2.jpg"  height="200"> |

| Red strippers | Use Hole "22" | Squeeze then Pull Wire |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers-chp.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-chp-strippers-0.jpg"  height="200"> | That takes two hands so I don't have a photo! :smiley:  |

| Blue strippers | Use Smallest Hole | Squeeze Hard |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers-stripmaster.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-stripmaster-strippers-0.jpg" height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-stripmaster-strippers-1.jpg"  height="200"> |

## Now Bend Four Hooks in the Stripped Wires

Bend a hook in **one** end of **each** wire (bend **four** hooks).

| 1 Grip | 2 Bend | 3 Pinch | 4 Squeeze |
| :---: |  :---: |  :---: |  :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-0.jpg"  height="200" align="right"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-1.jpg"  height="200" align="right"> |<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-2.jpg"  height="200" align="right"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-3.jpg"  height="200" align="right"> |

## Solder to TT-Motors

The motors have solder tabs on one side.  The tabs have little holes in them for the hooks we made.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-solder-tabs.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-with-wires-ready-to-solder.jpg"  height="200">

Wiggle the hooked ends of the wires into the solder tabs on the motors.  They should lead away from the yellow end of the motor so that they don't accidentally touch the metal case of the motor.

Now solder them in place.

# 2 Screw Wires into Motor Shield

Find a small screwdriver.  Flat head (shaped like -) or phillips (shaped like +). Use the biggest screwdriver that will fit.

When you use a screwdriver, push down firmly as you turn.  If you don't push down firmly then the screwdriver lifts out of the slots and mangles the top of the screw.

Take two wires from one motor and screw them into the two leftmost screw terminals (the ones with yellow wires in the picture).  It doesn't matter which way round they go.  Use the screwdriver to loosen the screws and then insert the wire.

Tighten the screw down on the wire.  Give the wire a tug: it should not come out.  If it comes out, try again and tighten a little harder.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/small-screwdrivers.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-motor-screw-terminals.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/screwdriver-screw-terminal.jpg"  height="200">

# 3 Add the Batteries and Jumper
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/MotorShield-BatteryHookup.jpg"  height="200" align="right">

Make sure at least one battery is missing before you work with the battery holder.  Do not put all four batteries into the holder until you have made a circuit with the loose red and black wires.  
If you have already hooked up the batteries then you can skip this.  Otherwise, now is the time to screw in the battery wires.  This time **the colors matter**: BLACK on the OUTSIDE (the rightmost screw terminal), RED NEXT to black.

The motor shield allows us to use different power for the motors and the microcontroller, or use the same for both.  We will to use the same for both.  To do that, we join the two power circuits using a **jumper**.  

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/header-jumpers.jpg"  height="100"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-jumper-wide.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-jumper-close.jpg"  height="200">

# 4 Program with a remote control program.

This is a bit of a chore so come to me and I'll program it for you.  The source code, [`WiFiTruck`](https://github.com/bronzenose/meclub/tree/master/TwoWheeler/WiFiRCTruck) is here on github for downloading.
