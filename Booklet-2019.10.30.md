# CHAPTER 4: AnalogRead Circuit

**We're going to build a circuit for a microcontroller to read the position of a potentiometer.**

---

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/NodeMCU-InMotorShieldHW-588-WithPot.jpg"  height="200" align="right">

We're going to make the LED flash speed change by turning a knob.

A _potentiometer_ ('pot' for short) will make a variable _analog voltage_ for us to measure.

We convert _analog voltages_ into numbers in our program using `rAnalogReadA0()`.

Here's a picture of the finished setup.

You'll need to gather one potentiometer, three jumper wires, wire cutters and some wire strippers.

| | | |
|:---:|:---:|:---:|
|<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/bag-of-potentiometers.jpg"  height="150"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ribbon-cable-wire-cutters.jpg"  height="150"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers.jpg"  height="150"> |
| Potentiometers | Jump wire and cutters | Wire Strippers |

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

## Plug in the Potentiometer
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



---

# CHAPTER 5: AnalogRead Code

**We're going to make the knob change the flash speed.**

---


There are two ways to do this.  You can copy and paste the a new program and be done or you can change the old program by hand yourself.  You'll understand better if you change the code yourself **but** if you find it frustrating then just copy the new code.

## The Easy Way

[Here is the finished `HelloClubFlashPot` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubFlashPot/HelloClubFlashPot.ino).  Create a new program in the Arduino IDE.  Copy all that new code and paste it over your new window (delete or replace the program outline they give you): Select all <kbd>⌘a</kbd> copy <kbd>⌘c</kbd> switch to Arduino IDE, select all <kbd>⌘a</kbd> and replace it by pasting <kbd>⌘v</kbd>.

Compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the LEDs flash speed.

## The Other Way

### Start with the Right Program

You'll need a new version of the `HelloClub` program (I had to fix some bugs).  [Here is the correct `HelloClub` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClub/HelloClub.ino).  Load your old `HelloClub` into Arduino IDE or create a new program.  Copy all that new code and paste it over your current program (delete or replace the program you have): Select all <kbd>⌘a</kbd> copy <kbd>⌘c</kbd> switch to Arduino IDE, select all <kbd>⌘a</kbd> and replace it by pasting <kbd>⌘v</kbd>.

Check that it compiles by pressing the verify button.  You should see a message in white if it worked, red if it didn't.  Ask for help if it didn't.

### Edit Your Program

There are only a few words to type.

You should have a program uploaded to the microcontroller that makes the lights flash; and you should have been able to change how fast they flash by changing a number in the code.

Now we are going to change the program so that it reads the position of the potentiometer knob and uses that to control the speed of the flashing.  This is what the last few lines of your program should look like (you might have a number other than 1000 in the line `const int iQuarterNote = (cms / 1000) % 4;`):

```ino
void loop() {
	server.handleClient();
	ArduinoOTA.handle();
	const long cms = millis();
	const int iQuarterNote = (cms / 1000) % 4;  // <--- 1000 is the speed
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

We are going to add a line to read the position of the knob.  The position is a fraction between 0.0 (turned all the way one way) and 1.0 (all the way to the other end).  When the knob is in the middle, the value is about 0.5.

The Arduino knows the names of certain pins on the microcontroller.  That's a big part of what we told it about when we installed those boards.  Pretty much all Arduino boards that have ADCs call them A0, A1, A2 and so on.  We only have one ADC and it's called A0 (in computing we like to start counting at zero).  Usually what we'd write `analogRead(A0);` to tell the microcontroller to perform an Analog To Digital Conversion to 'read the ADC'.  However, we share A0 with the WiFi so we use a different command that shares the ADC better:

```ino
    rAnalogReadA0();
```

This reads the value and immediately forgets it.  We'd like to remember it and use it to set the speed of the flashing light.  We remember the value for the knob position in a _variable_.  The computer language we're using is called C++ and in C++ you have to say what sort of things we want to store in our variable.  It could be a letter of the alphabet or a whole number or a number with a decimal point.  In our case it's number with a decimal point which C++ calls a `float`.  So here we say, in the C++ language: make a variable and set it to the value from the knob.

```ino
    float rA0 = rAnalogRead(A0);
```

Now we know the position of the knob we'll use that to work out the flash speed which we'll store in another variable.  The variable will be used to mean the length of a bar (a bar in music) which says how fast our flashing pattern is played.  We count time for length of the bar in _milliseconds_ so I called the variable `cmsOneBar`, as in: _Count of MilliSeconds for ONE BAR_.  This variable doesn't need a decimal value, so we store it in a type of variable which C++ calls a `long`.  We want the longest bar to be about half a second, which is 500 milliseconds, so we multiply the knob position by 500.  That makes a full turn into 500 (because 1.0x500.0 = 500.0) and a half turn into 250 (because 0.5x500.0 = 250.0).  You can experiment with other values like 5000 or 100.

```ino
    long cmsOneBar = (long)(500.0 * rA0);
```

Now that we have that variable for the speed, we don't want it to flash _too_ fast so we test it to see if it's too small and change it to 3 if it is.
```ino
    if(3 > cmsOneBar) {
        cmsOneBar = 3;
    }
```

All the changes together look like this.  I have marked the changes with comments `\\ <---`.

```ino
void loop() {
    server.handleClient();
    ArduinoOTA.handle();
    float rA0 = rAnalogReadA0();          // <--- read knob position
    long cmsOneBar = (long)(500.0 * rA0); // <--- turn into flash speed
    if(3 > cmsOneBar) {                   // <--- is it too fast?
        cmsOneBar = 3;                    // <--- if so, slow it down a bit
    }                                     // <--- we must match { with }
    long cmsNow = millis();               // everything after this...
    ...                                   // ...is the same as before
}
```

Compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the LEDs flash speed.

# CHAPTER 6: AnalogRead AnalogWrite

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





#CHAPTER 7: Connect Motors

---



**We're going to connect TT motors to the motor shield.**

---

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/TwoWheelerSketch.jpg"  height="200" align="right">

We're going to make a two-wheel remote truck like this one.  Yours will have bigger wheels.

1) Solder Wires to the Motors;
2) Screw Wires into Motor Shield;
3) Add the batteries (if you haven't already) and a Jumper; and
4) Program with a remote control program.

## Supplies

Collect the following supplies:
* Two motors;
* Two wheels
* Wire (any colors, but two colors is helpful).  The wire should be "22AWG solid core" on rolls as pictured.
* One battery holder

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motors-and-wheels.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motors-hookup-supplies.jpg"  height="200">

## Solder Wires to the Motors

### Cut and strip four pieces of wire

Cut four pieces of wire (2 wires for each of 2 motors = 4 wires).  They should be about as long as the battery holder and motor together (about 5 inches).

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-wire-length.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/strip-quarter-inch-solid-core.jpg"  height="200">

Strip about a quarter of an inch of both ends of all four wires (strip **eight** ends).

### How to Strip Wire

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers.jpg"  height="150" align="right">

We have three kinds of wire strippers. Use whichever you like best.  The red Radioshack strippers are "self adjusting" so you don't need to worry about how thick your wire is.  The other two depend on you putting the wire in the right place for its diameter.

---

| Open the handles | Pinch | Squeeze Hard |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-0.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-1.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-radioshack-strippers-2.jpg"  height="200"> |

---

| Red strippers | Use Hole "22" | Squeeze then Pull Wire |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers-chp.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-chp-strippers-0.jpg"  height="200"> | That takes two hands so I don't have a photo! :smiley:  |

---

| Blue strippers | Use Smallest Hole | Squeeze Hard |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/wire-strippers-stripmaster.jpg"  height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-stripmaster-strippers-0.jpg" height="200"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/using-stripmaster-strippers-1.jpg"  height="200"> |

---

### Now Bend Four Hooks in the Stripped Wires

Bend a hook in **one** end of **each** wire (bend **four** hooks).

---

| 1 Grip | 2 Bend | 3 Pinch | 4 Squeeze |
| :---: |  :---: |  :---: |  :---: |
| <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-0.jpg"  height="200" align="right"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-1.jpg"  height="200" align="right"> |<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-2.jpg"  height="200" align="right"> | <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/solid-core-bend-hook-3.jpg"  height="200" align="right"> |

### Solder Wires to TT-Motors

The motors have solder tabs on one side.  The tabs have little holes in them for the hooks we made.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-solder-tabs.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/tt-motor-with-wires-ready-to-solder.jpg"  height="200">

Wiggle the hooked ends of the wires into the solder tabs on the motors.  They should lead away from the yellow end of the motor so that they don't accidentally touch the metal case of the motor.

Now solder them in place.

## Screw Wires into Motor Shield

Find a small screwdriver.  Flat head (shaped like -) or phillips (shaped like +). Use the biggest screwdriver that will fit.

When you use a screwdriver, push down firmly as you turn.  If you don't push down firmly then the screwdriver lifts out of the slots and mangles the top of the screw.

Take two wires from one motor and screw them into the two leftmost screw terminals (the ones with yellow wires in the picture).  It doesn't matter which way round they go.  Use the screwdriver to loosen the screws and then insert the wire.

Tighten the screw down on the wire.  Give the wire a tug: it should not come out.  If it comes out, try again and tighten a little harder.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/small-screwdrivers.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-motor-screw-terminals.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/screwdriver-screw-terminal.jpg"  height="200">

## Add the Batteries and Jumper

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/MotorShield-BatteryHookup.jpg"  height="200" align="right">

Make sure at least one battery is missing before you work with the battery holder.  Do not put all four batteries into the holder until you have made a circuit with the loose red and black wires.  
If you have already hooked up the batteries then you can skip this.  Otherwise, now is the time to screw in the battery wires.  This time **the colors matter**: BLACK on the OUTSIDE (the rightmost screw terminal), RED NEXT to black.

The motor shield allows us to use different power for the motors and the microcontroller, or use the same for both.  We will to use the same for both.  To do that, we join the two power circuits using a **jumper**. Push the jumper over the two pins as shown. One is labeled `VIN` and the other `VM` (M for Motor) so our jumper will join these two together.

<img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/header-jumpers.jpg"  height="100"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-jumper-wide.jpg"  height="200"> <img src="https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/motorshield-jumper-close.jpg"  height="200">

## Program with a Remote Control Program

This is a bit of a chore so come to me and I'll program it for you.  The source code, [`WiFiTruck`](https://github.com/bronzenose/meclub/tree/master/TwoWheeler/WiFiRCTruck) is here on github for downloading.
