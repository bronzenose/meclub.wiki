Before we program our microcontrollers we have to install some software that lets us type in programs, compile them and send them to the microcontroller.  This sort of software is called an Integrated Development Environment or IDE for short (entorno de desarrollo integrado, 集成开发环境).

After we install the Arduino IDE we have to tell it about what kind of microcontroller we are using.

There are several steps to doing this.  This page has an outline and then, below, it has details of just what to do.

# Outline

1. Install the Arduino IDE by following the [instructions for MacOSX at Arduino.cc](https://www.arduino.cc/en/Guide/MacOSX).
1. In the Arduino IDE, add new hardware options.
2. In the Arduino IDE, install ESP8266 boards by going to the menus Tools -> Board -> Boards Manager... and install "esp8266 by ESP8266 Community".
3. In the IDE, find the menus Tools -> Board...; select "Node MCU1.0 (ESP-12E Module)" as your board;
4. In the IDE, find the menus Tools -> Flash Size...; select then set flash size to "4M (1M SPIFFS)";
5. In the IDE, find the menus Tools -> Upload Speed...; select the fastest ("921600");
6. In the IDE, find the menus Tools -> CPU Frequency...; select the fastest ("160MHz");
7. In the IDE, find the menus Sketch -> Libraries and install WebSockets library by Markus Sattler (use Sketch -> Include Library -> Library Manager...) and type WebSockets into the search bar; scroll to find the one by Markus Sattler;

# Details

## Install the Arduino IDE
After you install you should have a new app icon somewhere on your desktop.  It looks like this:

![Arduino IDE app icon](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-AppIcon.png)

Run the Arduino IDE app.  You should see something like this:

![A screenshot of a blank new project in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-BlankNewProject.png)

## Add New Hardware Options
Arduino IDE knows about some hardware (also called boards) but not ours.  We have to tell Arduino where to find information about more boards.

In the Arduino IDE, find the Preferences menu (the easiest way might be to press ⌘ and the comma key, <kbd>⌘,</kbd>).  It looks like this:

![A screenshot of the settings dialog in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-SettingsDialog.png)

Near the bottom (near where my cursor is in the screenshot) there's a place to enter `Additional Boards Manager URLs`.  Yours should be blank.  Copy and paste the following into the empty box and hit <kbd>enter</kbd> or click the OK button.

> `https://arduino.esp8266.com/stable/package_esp8266com_index.json`

## Install New Boards
Now that we told the Arduino IDE where to find more boards we ask it to go and install them. Find the menus: Tools -> Board -> Boards Manager... dialog like this:

![A screenshot of the Boards Manager menu in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-BoardsManagerMenu.png)

Choose `Boards Manager` to get the Boards Manager Dialog.  In the top right, there's an empty search box (it might say <i>Filter your search...</i>) where you type `esp8266`.  You should find only one package called esp8266 by ESP8266 Community.  Click Install (in the screenshot I have already installed it so I have a `Remove` button where you'll have an `Install` button).

![A screenshot of the Boards Manager dialog in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-BoardsManagerDialog.png)

## Select and Configure NodeMCU 1.0

In the IDE, find the menus Tools -> Board...; select "Node MCU1.0 (ESP-12E Module)" as your board;

In the IDE, find the menus Tools -> Flash Size...; select then set flash size to "4M (1M SPIFFS)";

In the IDE, find the menus Tools -> Upload Speed...; select the fastest ("921600");

In the IDE, find the menus Tools -> CPU Frequency...; select the fastest ("160MHz");

Your Tools menu should look something like this:

![A screenshot of the configured Tools menu in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-ToolsMenuConfigured.png)


## Install WebSockets Library
Find the menu Sketch -> Include Library -> Library Manager...

![A screenshot of the Library Manager menu in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-LibraryManagerMenu.png)

Open the manager, you should have a dialog like this:
![A screenshot of the Library Manager menu in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-LibraryManagerDialog.png)

There are a bajillion libraries!  Type `websockets esp` into the <i>Filter your search...</i> search box.  Find the one by Markus Sattler and install it.  The screenshot doesn't show the `Install` button for me because I have already installed it.

![A screenshot of the Library Manager menu in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/ArduinoIDE-LibraryManagerDialogFiltered.png)

# DONE!

Phew, that was a lot of stuff.  Well done!