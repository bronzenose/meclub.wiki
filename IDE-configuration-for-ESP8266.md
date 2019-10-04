1. In the Arduino IDE Follow [instructions for configuring the Arduino IDE for new hardware](https://github.com/esp8266/Arduino#installing-with-boards-manager).  The instructions will tell you how to add the URL "https://arduino.esp8266.com/stable/package_esp8266com_index.json" to your arduino IDE's board manager.
2. In the Arduino IDE, install ESP8266 boards by going to the menus Tools -> Board -> Boards Manager... and install "esp8266 by ESP8266 Community".
3. In the IDE, find the menus Tools -> Board...; select "Node MCU1.0" as your board;
3. In the IDE, find the menus Tools -> Flash Size...; select then set flash size to "4M (1M SPIFFS)";
3. In the IDE, find the menus Tools -> Upload Speed...; select the fastest ("921600");
3. In the IDE, find the menus Tools -> CPU Frequency...; select the fastest ("160MHz");
3. In the IDE, find the menus Sketch -> Libraries and install WebSockets library by Markus Sattler (use Sketch -> Include Library -> Library Manager...) and type WebSockets into the search bar; scroll to find the one by Markus Sattler;


1. Install the Arduino IDE
![A screenshot of a blank new project in Arduino IDE](https://raw.githubusercontent.com/bronzenose/meclub/master/wiki-images/Arduino%20IDE%20-%20blank%20new%20project.png)