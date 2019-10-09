Our microcontroller can measure electrical voltages and turn them into a number.  This is done by an _Analog To Digital Converter_ (_ADC_).  Some microcontrollers can convert a dozen voltages at once but ours can only measure one.  The pin on our NodeMCU board that has an ADC is labeled `A0`.

We'll use an electronic device that can produce a variable voltage for us to measure.  The device is called a _potentiometer_ ('pot' for short).  Here is an electrical _schema_ (also known as a _circuit diagram_) for the circuit we're going to build.

![Pot on A0 schema view](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/potentiometer-a0_schem.png)

Here's what it would look like on a _breadboard_.

![Pot on A0 breadboard view](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/potentiometer-a0_bb.png)

We're going to use a _shield_ instead of a _breadboard_.  Our shield is an _ESP12E Motor Shield HW-588_.

![NodeMCU and Shield](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-And-MotorShieldHW-588.jpg).

Insert your NodeMCU into the shield **the right way round**.  Here's a picture of the finished circuit.

![NodeMCU in Shield with pot on A0](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588-WithPot.jpg).

When you are making your circuit, read the labels on the shield, not the ones on the NodeMCU.

![NodeMCU in Shield with pot on A0](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-And-MotorShieldHW-588-Screen.jpg).

Take at least one of the batteries out of your battery holder before you start building the circuit so that you don't accidentally damage the microcontroller.

Make sure you use the pin labeled `3V3` and **not** the one labeled `VIN`.  `3V3` means `3.3 Volts` which is the most we can apply to `A0` without damaging it.  `VIN` will be a bit over 5V which is not nearly enough to hurt a person but it's enough to damage our microcontroller.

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

