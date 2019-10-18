# Make The Knob Change The Flash Speed

There are two ways to do this.  You can copy and paste the a new program and be done or you can change the old program by hand yourself.  You'll understand better if you change the code yourself **but** if you find it frustrating then just copy the new code.

# The Easy Way

[Here is the finished `HelloClubFlashPot` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubFlashPot/HelloClubFlashPot.ino).  Create a new program in the Arduino IDE.  Copy all that new code and paste it over your new window (delete or replace the program outline they give you): Select all <kbd>⌘a</kbd> copy <kbd>⌘c</kbd> switch to Arduino IDE, select all <kbd>⌘a</kbd> and replace it by pasting <kbd>⌘v</kbd>.

Compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the LEDs flash speed.

# The Other Way

## Start with the Right Program

You'll need a new version of the `HelloClub` program (I had to fix some bugs).  [Here is the correct `HelloClub` code](https://raw.githubusercontent.com/bronzenose/meclub/master/HelloClubFlashPot/HelloClub.ino).  Load your old `HelloClub` into Arduino IDE or create a new program.  Copy all that new code and paste it over your current program (delete or replace the program you have): Select all <kbd>⌘a</kbd> copy <kbd>⌘c</kbd> switch to Arduino IDE, select all <kbd>⌘a</kbd> and replace it by pasting <kbd>⌘v</kbd>.

Check that it compiles by pressing the verify button.  You should see a message in white if it worked, red if it didn't.  Ask for help if it didn't.

## Edit Your Program

There are only a few words to type.

You should have a program uploaded to the microcontroller that makes the lights flash; and you should have been able to change how fast they flash by changing a number in the code.

Now we are going to change the program so that it reads the position of the potentiometer knob and uses that to control the speed of the flashing.  This is what the last few lines of your program should look like (you might have a number other than 1000 in the line `const int iQuarterNote = (cms / 1000) % 4;`):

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

Compile and upload the program ([[see instructions|https://github.com/bronzenose/meclub/wiki/Compile-and-Upload-Over-Wifi]]).  If everything worked, turning the knob should change the LEDs flash speed.
