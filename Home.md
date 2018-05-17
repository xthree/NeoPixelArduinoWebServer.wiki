NeoPixelArduinoWebServer is the server portion of a project to allow a user to control the color (and in the future patterns) of a NeoPixel LED strips via an Android app client. I am currently using the one created by my brother [here](https://github.com/cmooref17/Arduino-RGB-Manager).

You can provide your own client so long as it sends a JSON string to the Arduino in the following format:

{"color": [red,green,blue,brightness]}<br>
ie. {"color": [255,0,0,255]}

**Requirements**
* [Adafruit_NeoPixel library](https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation)
* An Ethernet Shield for Arduino