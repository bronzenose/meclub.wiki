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

You should have a program uploaded to the microcontroller that makes the lights flash; and you should have been able to change how fast they flash by changing a number in the code.

Now we are going to change the program so that it reads a number from the ADC on A0 and uses that to control the speed of the flashing.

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

