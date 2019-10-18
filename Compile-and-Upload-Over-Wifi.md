# Compile Your Program

There's a button in the Arduino IDE with a check mark in it in the top toolbar; press it: ![Arduino IDE Verify](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Toolbar-Verify.png).

It should think for a bit and tell you that it's "Done Compiling" like this:

![Arduino IDE compile success](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-SuccessCompiling.png)

If that's not what you see and it says something about `error: redefinition of 'void setup()'` and `error: 'void setup()' previously defined here` (it might say `loop` instead of `setup`) then it's likely that you didn't delete the original code or that you pasted the new code more than once.  Either way, if there's an error then get help to fix it.

An error might look like this:

![Arduino IDE compile error](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-DuplicateSetupAndLoop.png)


# Upload the program

## Sign In To Your Wifi Network

Join the wifi with your name.  You'll need to enter your WiFi password.

We must tell the IDE how to find the hardware we want to send the code to.  Arduino IDE calls the path to the hardware a `Port`.  We're using WiFi so our `Port` is the WiFi with your name.  Tell Arduino to use your WiFi by using the `Tools -> Port` menu:

![Arduino IDE Tools Port](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Tools-Port.png)

You'll need your **OTA programming password** for the next step.  It's the first two letters of your name (first letter is a CAPITAL letter) and then `OTA1884` and then the rest of your name (no more capitals).

Now that the Arduino IDE knows where to send the compiled program, upload ![Arduino IDE Tools Port](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Toolbar-Upload.png)
 it.

Enter your OTA programming password if asked.  It's the first two letters of your name (first letter is a CAPITAL letter) and then `OTA1884` and then the rest of your name (no more capitals).

You should see red dots and after it's done (this is easy to miss) it says "uploaded" in the bar between the program and the message window.

![Arduino IDE Tools Port](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-WiFiUpload.png)

After receiving the program, the microcontroller resets itself.  This usually interrupts the WiFi connection with your laptop.  If your microcontroller has no flashing lights, reconnect your laptop to `<yourname>` WiFi.
