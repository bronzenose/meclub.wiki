## Start with the Right Program

Start with `HelloClubFlashPot` program and `Save As` with the new name `HelloClubDimPot`.

*If you don't have `HelloClubFlashPot`*, [here is the correct `HelloClubFlashPot` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubFlashPot/HelloClubFlashPot.ino).  Load your old `HelloClub` into Arduino IDE or create a new program.  Copy all that new code and paste it over your current program (delete or replace the program you have): Select all <kbd>⌘a</kbd> copy <kbd>⌘c</kbd> switch to Arduino IDE, select all <kbd>⌘a</kbd> and replace it by pasting <kbd>⌘v</kbd>.  Save the program as `HelloClubDimPot`.

*Whether you had it already or just downloaded it,* check that it compiles by pressing the verify button.  You should see a message in white if it worked, red if it didn't.  Ask for help if it didn't.

## Edit Your Program

There are only a few words to type.  Really.

So far we've used `digitalWrite` to turn a light on or off.  We told `digitalWrite` which pin to change and what to change it to: `digitalWrite(pin, on_or_off);`.  This is what our main `loop()` looks like at present (we'll delete most of this in a minute).  Down the bottom are the `digitalWrite` commands.

```ino
void loop() {
    server.handleClient();
    ArduinoOTA.handle();
    float rA0 = rAnalogReadA0();          // <--- read knob position
    long cmsOneBar = (long)(500.0 * rA0); // <--- turn into flash speed
    if(3 > cmsOneBar) {                   // <--- is it too fast?
        cmsOneBar = 3;                    // <--- if so, slow it down a bit
    }                                     // <--- we must match { with }
    long cmsNow = millis();
    const int iQuarterNote = (cmsNow / cmsOneBar) % 4;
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

We had to have some fancy code which worked out the flash pattern.  With analogWrite, things are *much* easier: we don't need any of that.  The only tricky bit is that analogWrite doesn't take an "on" or "off" but instead it takes a numeric value between 0 and 1023.  Zero means off and 1023 means on; 100 is a little bit on, 500 is about half way on, 900 is almost full.

To turn the knob position `rA0`, which goes from 0.0 to 1.0, into a number between 0 and 1023, we multiply by 1023: `1023*rA0`.

We're going to make one LED brighter as the knob goes higher and we'll make the other dimmer as the knob goes higher.  This code makes one brighter as the knob is turned ip with `1023*rA0` and the other dimmer at the same time with `1023*(1.0-rA0)`:

```ino
    analogWrite(g_pinLedOne, 1023*rA0);
    analogWrite(g_pinLedTwo, 1023*(1.0-rA0));
```

We delete almost everything else and our main `loop()` is just five lines long.

```ino
void loop() {
    server.handleClient();
    ArduinoOTA.handle();
    const float rA0 = rAnalogReadA0();        // <--- read knob position
    analogWrite(g_pinLedOne, 1023*rA0);       // <--- get brighter with more rotation
    analogWrite(g_pinLedTwo, 1023*(1.0-rA0)); // <--- get dimmer with more rotation
}
```


Compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the LEDs flash speed.
