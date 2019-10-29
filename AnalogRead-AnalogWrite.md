**We're going to make the LEDs brighten and dim instead of flash.**

---

Now we'll make the LEDs dim and brighten instead of flashing.  This is just like making a motor go faster or slower so once we can dim an LED we can change the speed of a motor.

## The Easy Way
The _other_ way (just below) is very, very easy but if you have any trouble, try this.

[Here is the finished `HelloClubDimPot` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubDimPot/HelloClubDimPot.ino).  Create a new program in the Arduino IDE and copy and paste the new code.  Save it as `HelloClubDimPot`, compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the brightness of the LEDs: one gets brighter as the other dims.

## The Other Way

We'll edit the code ourselves.  This will be a quick edit _once you get the hang of it_.

### Start with the Right Program

Start with `HelloClubFlashPot` program and `Save As` with the new name `HelloClubDimPot`.

*If you don't have `HelloClubFlashPot`*, [here is the correct `HelloClubFlashPot` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubFlashPot/HelloClubFlashPot.ino).  Load your old `HelloClub` into Arduino IDE or create a new program.  Copy all that new code and paste it over your current program (delete or replace the program you have): Select all <kbd>⌘a</kbd> copy <kbd>⌘c</kbd> switch to Arduino IDE, select all <kbd>⌘a</kbd> and replace it by pasting <kbd>⌘v</kbd>.  Save the program as `HelloClubDimPot`.

*Whether you had it already or just downloaded it,* check that it compiles by pressing the verify button.  You should see a message in white if it worked, red if it didn't.  Ask for help if it didn't.

### Edit Your Program

There are only a few words to type.  Really.

So far we've used `digitalWrite` to turn a light on or off.  We told `digitalWrite` which pin to change and what to change it to: `digitalWrite(pin, on_or_off);`.  This is what our main `loop()` looks like at present (we'll delete most of this in a minute).  Down the bottom are the `digitalWrite` commands.

```ino
void loop() {
    server.handleClient();                // (ignore this Wifi stuff)
    ArduinoOTA.handle();                  // (ignore this Wifi stuff)
    float rA0 = rAnalogReadA0();          // <--- read knob position

    /*
       ...
       a bunch of stuff to work out the flashing pattern
       ...
     */

    digitalWrite(g_pinLedOne, nLedOneState);   // <--- turn one LED on or off
    digitalWrite(g_pinLedTwo, nLedTwoState);   // <--- turn other LED on or off
}
```

We had to have some fancy code which worked out the flash pattern.

We're going to replace that with something pretty short (below).  We replace `digitalWrite`, which either sets the LED on or off and nothing in between, with `analogWrite` which can set the LED to a wide range of brightnesses from 0 to 1023.  There's a reason it's 1023 but we don't need to know about it for now.  Zero means off and 1023 means on; 100 is a little bit on, 500 is about half way on, 900 is almost full.

To turn the knob position `rA0`, which goes from 0.0 to 1.0, into a number between 0 and 1023, we multiply by 1023: `1023*rA0`.

We're going to make one LED brighter as the knob goes higher with `1023*rA0` and we'll make the other dimmer as the knob goes higher with `1023*(1.0-rA0)`.

```ino
    analogWrite(g_pinLedOne, 1023*rA0);       // <--- get brighter with more rotation
    analogWrite(g_pinLedTwo, 1023*(1.0-rA0)); // <--- get dimmer with more rotation
```

We delete almost everything else and our main `loop()` is just five lines long.

```ino
void loop() {
    server.handleClient()                     // (ignore this Wifi stuff)
    ArduinoOTA.handle();                      // (ignore this Wifi stuff)
    const float rA0 = rAnalogReadA0();        // <--- read knob position
    analogWrite(g_pinLedOne, 1023*rA0);       // <--- get brighter with more rotation
    analogWrite(g_pinLedTwo, 1023*(1.0-rA0)); // <--- get dimmer with more rotation
}
```

That's it.  Pretty short piece of code, no?

Compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the LEDs flash speed.
