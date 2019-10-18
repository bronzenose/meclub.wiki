# Analog Read the Voltage of a Potentiometer
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588-WithPot.jpg"  height="200" align="right">

We're going to make the LED flash speed change by turning a knob.

A _potentiometer_ ('pot' for short) will make a variable _analog voltage_ for us to measure.

We convert _analog voltages_ into numbers in our program using `rAnalogReadA0()`.

Here's a picture of the finished setup.

You'll need to gather jumper wires, wire cutters and some wire strippers.

| Potentiometers | Jumpers and cutters | Wire Strippers |
|---|---|---|
|<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/bag-of-potentiometers.jpg"  height="150"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ribbon-cable-wire-cutters.jpg"  height="150"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers.jpg"  height="150"> |

## Solder Female Jumper Wires to a Potentiometer
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/pot-jumpers-soldered.jpg"  height="150" align="right">

Here's a photo of what we're making.

Find a potentiometer and *three* wires with jumper sockets (the 'female' type) on one end.  You may need to peel them away from a bigger ribbon.  Leave the three stuck together if you can.  Cut the wires approximately in half.  You might find someone else has a spare set after they cut theirs in half.

Use wire strippers to strip the ends that *don't* have the little jumper plugs.  Twist the bare wires so they are neat and will fit through the holes on the potentiometer body.

| Cut a set of three in half | Strip ¼" | Twist ends neatly |
|---|---|---|
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/cutting-jumpers-in-half.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-stripped-splayed.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-stripped-tidy.jpg"  height="200"> |

Push the wires through the three holes in the potentiometer.  The bare wires should stick out of the back and the long wires should be on the same side as the knob.  If you have trouble getting all three through, just do one and solder it in place; then do the next and so on.  Solder all three wires in place.  Solder from the back.

| Push wires in | Solder from back | Done! |
|---|---|---|
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-through-pot-holes.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/jumpers-through-pot-holes-for-solder.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/pot-soldered.jpg"  height="200"> |

## Insert Microcontroller into Shield

Find your NodeMCU and a _motor shield_.  Install the MCU in the shield.  We will make a circuit by plugging the potentiometer into the shield.  When you are making your circuit, read the labels on the shield (circled in red), not the ones on the NodeMCU (crossed out in red).


| Shield & MCU | MCU **the right way round** | Read labels on shield |
|---|---|---|
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-And-MotorShieldHW-588.jpg"  height="250"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588.jpg"  height="250"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-And-MotorShieldHW-588-Screen.jpg"  height="250"> |

## Now plug in the potentiometer.
<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/pot-a0-hookup.jpg" height="300" align="right">

Ignore the colors of the wires.

The wire from the *middle pin* goes to the shield pin labeled `A0`.

The other two wires go to `G` and `3V3`.  G means _Ground_ which is 0V and 3V3 means 3.3V.  Make sure you use the pin labeled `3V3` and **not** the one labeled `VIN`.  Using `VIN` could damage your microcontroller.

Ignore the colors of the wires.

## Now for the Batteries
Find a battery holder and four batteries.  Don't put all four batteries in the holder: leave at least one of the batteries out of your battery holder to avoid an accidental short circuit.

Use a screwdriver to loosen the screws at the edge of the shield labeled `GND` and `VIN`.  Tighten the screws to fasten the red wire to `VIN` and `GND`.  This time the color of the wires matters.  **Red to VIN, Black to GND.**

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/MotorShield-BatteryHookup.jpg"  height="300" align="right">

The finished thing should look like this:

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588-WithPot.jpg"  height="400">

# Make The Knob Change The Flash Speed

Please type in these changes.  They are only a few words to type and it's important that you type them rather than copying and pasting them because copy and paste doesn't go into your brain like typing for yourself does.

You should have a program uploaded to the microcontroller that makes the lights flash; and you should have been able to change how fast they flash by changing a number in the code.

Now we are going to change the program so that it reads a number from the ADC on A0 and uses that to control the speed of the flashing.  This is what the last few lines of your program should look like (you might have a number other than 1000 in the line `const int iQuarterNote = (cms / 1000) % 4;`):

```ino
void loop() {
	server.handleClient();
	ArduinoOTA.handle();
	const long cms = millis();
	const int iQuarterNote = (cms / 1000) % 4;
	int nLedOneState = g_nLedOn;
	int nLedTwoState = g_nLedOn;
	if(1 < iQuarterNote) {
		nLedOneState = g_nLedOff;
	}
	if(0 == iQuarterNote || 2 == iQuarterNote) {
		nLedTwoState = g_nLedOff;
	}
	digitalWrite(g_pinLedOne, nLedOneState);
	digitalWrite(g_pinLedTwo, nLedTwoState);
}
```

We are going to add a line to read the position of the knob.  I happen to know that the value is always between `0` and `1,023`.  I can explain why the highest value is `1,023`. it's a fascinating story but we'll skip it for now.

The Arduino knows the names of certain pins on the microcontroller.  That's a big part of what we told it about when we installed those boards.  Pretty much all Arduino boards that have ADCs call them A0, A1, A2 and so on.  We only have one ADC and it's called A0 (in computing we like to start counting at zero).  Here's what we'd write to tell the microcontroller to perform an Analog To Digital Conversion (to 'read the ADC'):

```ino
    analogRead(A0);
```

This reads the value and immediately forgets it.  We'd like to remember it and use it to set the flashing light.  We remember the value in a _variable_.  The computer language we're using is called C++ and in C++ you have to say what sort of things we want to store in our variable.  It could be a letter of the alphabet or a whole number or a number with a decimal point.  In our case it's a whole number, one that could be quite big, which C++ calls `long` instead of _quite big_.  So here we say, in the C++ language: make a variable and set it to the value from the knob.

```ino
    long cmsOneBar = analogRead(A0);
```

The variable will be used to mean the length of a bar (a bar in music) which says how fast our flashing pattern is played.  We count time for length of the bar in _milliseconds_ so I called the variable `cmsOneBar`, as in: _Count of MilliSeconds for ONE BAR_.

Now that we have that variable for the speed, we don't want it to be too fast so we test it to see if it's too small and change it to 3 if it is.
```ino
    if(3 > cmsOneBar) {
        cmsOneBar = 3;
    }
```

Finally we replace the `1000` constant number with the variable value from the knob:
```ino
    const int iQuarterNote = (cms / cmsOneBar) % 4;
```

All the changes together look like this:

```ino
void loop() {
    server.handleClient();
    ArduinoOTA.handle();
    const long cms = millis();
    long cmsOneBar = analogRead(A0);
    if(3 > cmsOneBar) {
        cmsOneBar = 3;
    }
    const int iQuarterNote = (cms / cmsOneBar) % 4;
    int nLedOneState = g_nLedOn;
    int nLedTwoState = g_nLedOn;
    if(1 < iQuarterNote) {
        nLedOneState = g_nLedOff;
    }
    if(0 == iQuarterNote || 2 == iQuarterNote) {
        nLedTwoState = g_nLedOff;
    }
    digitalWrite(g_pinLedOne, nLedOneState);
    digitalWrite(g_pinLedTwo, nLedTwoState);
}
```

