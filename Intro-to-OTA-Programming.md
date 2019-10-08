Now that you have installed and configured the IDE (if you haven't, see [[IDE configuration for ESP8266]]) you are ready to claim your microcontroller by programming it to flash a different pattern.

# Passwords in Email
# contraseñas en correo electrónico
# 電子郵件中的密碼
These instructions are on a public website so I'll send you an with your passwords.  If you can't find it, I'll happily send it again or read them out to you.  You'll have two passwords: one for the WiFi and one to reprogram your microcontroller.

# Internet and Local Wifi
# Internet y WiFi local
# 互聯網和本地WiFi
Usually we think of WiFi as an internet connection.  You were on an internet-connected WiFi when you visited this page and viewed these instructions.  Our microcontrollers can create their own WiFi network that's not connected to the internet.  We will use that _local_ network like a remote control for our microcontrollers; we'll also use it to reprogram them without having to plug them in to our laptops.

## Changing WiFi Network
## cambio de redes WiFi
## 改變WiFi網絡
Your laptop can't connect to two WiFi networks at once so you need to switch back and forth between the two.  You probably already know how and [Apple has instructions](https://support.apple.com/en-us/HT201974).  It looks something like this:

![Screenshot of Apple WiFi menu](https://support.apple.com/library/content/dam/edam/applecare/images/en_US/osx/yos-statusbar-select-wifi.png)

If you can't get a web page from the internet or you can't get to your microcontroller, double check which WiFi network you're on: `OneRing` (at my house) for internet, `<YourName>` for your microcontroller.

Because these instructions are on the internet and your microcontroller is not, make sure you keep open a web page tab with these instructions and use a different tab to open your microcontroller web page otherwise you might have to keep changing WiFi back and forth.

Also, while you're on the internet and before you join your microcontroller's WiFi network, make sure you have the password ready by finding the email instructions I sent to you.

## Sign In To Your Wifi Network
## Inicie sesión en su red wifi
## 登錄到您的Wifi網絡

Join the wifi with your name.  You'll need to enter your password.  Once you're connected, visit this page: `http://192.168.4.1`  You can copy and paste the URL or follow this link: [http://192.168.4.1](http://192.168.4.1).  You should see a simple page that says:

> **Hello \<yourname\>**

> **Hello microelectronics club!**

> Copy your code from HelloClub.ino

If you see that page, well done!  You've connected to your microcontroller.

# Copy And Paste a Sample Program
# Copiar y pegar un programa de muestra
# 複製並粘貼示例程序

## Step one: Copy
## Paso uno: copiar
## 第一步：複製
There's a link on that "Hello" page to a file called _HelloClub.ino_.  Follow that link and you should see a page full of code.

![Sample code in user agent](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/Browser-HelloClub-SampleCode.png)

Select all the code and copy it to your clipboard.  A quick way to select and copy all the content of the web page might be to click anywhere in the web page and then press ⌘ and the A key to select all, then ⌘ and the C key to copy: <kbd>⌘A</kbd> <kbd>⌘C</kbd>.

![Sample code selected in user agent](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/Browser-HelloClub-SampleCode-Selected.png)

## Step two: paste
## Paso dos: pegar
## 第二步：糊

Run the Arduino IDE:

![Arduino IDE app icon](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-AppIcon.png)

You should have a window like this:

![A screenshot of a blank new project in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-BlankNewProject.png)

If you look in the window there's a program in there that says:

```ino
void setup() {
// put your setup code here to run once:
}

void loop() {
// put your main code here, to run repeatedly:

}
```

Select all the code that's there so you can delete it by pressing <kbd>delete</kbd> or by pasting in your new code.  Either way, paste the code you copied from _HelloClub.ino_.

Now that you've entered your program, save it. You'll need to give it a name (a file name).  Call it `HelloClub` (it doesn't really matter what you call it although there are some rules about what characters you're allowed to use).  The toolbar looks something like this and the button you need to save the program is the rightmost one, the down-arrow ![Arduino IDE toolbar](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Toolbar-Save.png):

![Arduino IDE toolbar](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-CheckUploadNewOpenSave.png)

## Compile the program
## Compila el programa
## 編譯程序
Now that it's saved, compile the program.  There's a button with a check mark in it in the top toolbar; press it: ![Arduino IDE Verify](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Toolbar-Verify.png).

It should think for a bit and tell you that it's "Done Compiling" like this:

![Arduino IDE compile success](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-SuccessCompiling.png)

If that's not what you see and it says something about `error: redefinition of 'void setup()'` and `error: 'void setup()' previously defined here` (it might say `loop` instead of `setup`) then it's likely that you didn't delete the original code or that you pasted the new code more than once.  Either way, if there's an error then start a new project (the middle button on the toolbar that looks like a new page with dots on it) and follow the instructions again for copying and pasting the sample code.

An error might look like this:

![Arduino IDE compile error](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-DuplicateSetupAndLoop.png)

After you change the program, check whether you made a mistake by compiling it again using the Verify button: ![Arduino IDE Verify Button](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Toolbar-Verify.png).

## Before you move on
## Antes de seguir adelante
## 在繼續之前

Before you move on, make sure you can press Verify and see a successful "Done Compiling" message like this:

![Arduino IDE compile success](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-SuccessCompiling.png)

We'll learn more about the IDE later.  For now, if you have trouble just ask.

# Edit the program
# Edita el programa
# 編輯程序

Now that it compiles we know , we'll change it and upload it.  Scroll to the very end of the code in the Arduino IDE.  You should find something like this:

![Arduino IDE bottom of HelloClub.ino](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-HelloClub-ReadyToEdit.png)

Find the line that divides by 1000:

![Arduino IDE code to change in HelloClub.ino](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-HelloClub-ReadyToEdit-masked.png)

This line is dividing by 1000 milliseconds (which is one second) to make the LEDs change one time per second.  Change the `1000` to read `100` so that it changes ten times per second.  Press the Verify button again and make sure you get a happy message rather than the red error messages.

# Upload the program
# Sube el programa
# 上傳程序

We must tell the IDE how to find the hardware we want to send the code to.  Arduino IDE calls the path to the hardware a `Port`.  We're using WiFi so our `Port` is the WiFi with your name.  Tell Arduino to use your WiFi by using the `Tools -> Port` menu:

![Arduino IDE Tools Port](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Tools-Port.png)

You'll need your **OTA programming password** for the next step.

Now that the Arduino IDE knows where to send the compiled program, upload ![Arduino IDE Tools Port](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-Toolbar-Upload.png)
 it.

You should be prompted for your password at least once.  Enter your OTA programming password.

You should see red dots and after it's done (this is easy to miss) it says "uploaded" in the bar between the program and the message window.

![Arduino IDE Tools Port](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-WiFiUpload.png)

After receiving the program, the microcontroller resets itself.  This usually interrupts the WiFi connection with your laptop.  If your microcontroller has no flashing lights, reconnect your laptop to `<yourname>` WiFi.

If everything went right, you should see faster flashing lights.  Well done!  You reprogrammed a microcontroller!  Now it's _really_ yours!