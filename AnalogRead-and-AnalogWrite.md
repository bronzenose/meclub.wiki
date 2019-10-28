Now we'll make the LEDs dim and brighten instead of flashing.  This is just like making a motor go faster or slower so once we can dim an LED we can change the speed of a motor.

# The Easy Way
The _other_ way (just below) is very, very easy but if you have any trouble, try this.

[Here is the finished `HelloClubDimPot` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubDimPot/HelloClubDimPot.ino).  Create a new program in the Arduino IDE and copy and paste the new code.  Save it as `HelloClubDimPot`, compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the brightness of the LEDs: one gets brighter as the other dims.

# The Other Way
Currently your main loop looks something like this:

```ino
void loop() {
    server.handleClient();                    // <--- Wifi stuff
    ArduinoOTA.handle();                      // <--- Wifi stuff
    float rA0 = rAnalogReadA0();              // <--- read knob position

    /*
       ...
       a bunch of stuff to work out the flashing
       ...
     */

    digitalWrite(g_pinLedOne, nLedOneState);  // <--- turn one LED on or off
    digitalWrite(g_pinLedTwo, nLedTwoState);  // <--- same for the other
}
```

We're going to replace that with something pretty short (below).  We replace `digitalWrite`, which either sets the LED on or off and nothing in between, with `analogWrite` which can set the LED to a wide range of brightnesses from 0 (off) to 1023 (fully on).  There's a reason it's 1023 but we don't need to know about it for now.

```ino
void loop() {
    server.handleClient();                    // <--- Wifi stuff
    ArduinoOTA.handle();                      // <--- Wifi stuff
    const float rA0 = rAnalogReadA0();        // <--- read knob position, get a value from 0.0 to 1.0
    analogWrite(g_pinLedOne, 1023*rA0);       // <--- get brighter with more rotation
    analogWrite(g_pinLedTwo, 1023*(1.0-rA0)); // <--- get dimmer with more rotation
}
```

That's it.  Pretty short piece of code, no?