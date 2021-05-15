Welcome to the Final-Project---Embedded-System- wiki!

The ESP32-CAM is a full-featured microcontroller that also has an integrated video camera and microSD card socket.  

The ESP32-CAM board has no USB port, so you can’t just connect it up to your computer and start loading programs.

Instead, you will need to add an external FTDI adapter.


Set up your circuit using the image below: 

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2020/05/ESP32-CAM-hookup.jpeg?w=768&ssl=1)

After you set up your circuit follow the steps below to add the ESP32 boards to your Arduino IDE:

* Go to File and click on Preferences. 
* Add the JSON file link given below to the "Additional Boards URL” text box.

https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

* Click the OK button to save the setting.

Next, you will need to use the new entry to actually add the ESPO32 boards to your Arduino IDE. You do that by following this procedure:

* In the Arduino IDE click on the Tools menu on the top menu bar.
* Scroll down to the Board: entry (i.e. Board: Arduino/Genuino Uno).
* A submenu will open when you highlight the Board: entry.
* At the top of the submenu is Boards Manager. Click on it to open the Boards Manager dialog box.
* In the search box in the Boards Manager enter “esp32”.
* You should see an entry for “esp32 by Espressif Systems”. Highlight this entry and click on the Install button.
* This will install the ESP32 boards into your Arduino IDE

Once you have done this you will find a list of ESP32 boards in your Arduino IDE Boards Manager. Select the A-Thinker ESP32-CAM board from this list.

After you select the A-Thinker ESP32-CAM board you will have a number of example sketches loaded into your Arduino IDE.

The sample sketch we used is the CameraWebServer sketch.  You can load it as follows:

* Click on the File menu item on the top menu bar.
* Scroll down and click on Examples. A sub-menu will open.
* Scroll down the sub-menu and look for Examples for A-Thinker ESP32-CAM.
* Below this, you’ll see an entry for ESP32. Click on it and another sub-menu will open.
* Select Camera from this sub-menu.
* Select CameraWebServer

The sketch turns the ESPO32-CAM into a full-featured online camera, complete with face detection capabilities and a wealth of controls.

Before we can use the sketch you will need to modify it for our network and to select the correct ESP32 module.

Under the lines saying Select Camera Model, you need to select the correct entry for your board. The one I used is CAMERA_MODEL_AI_THINKER
Below that you will see a line for your SSID. Enter your network's SSID here.
On the line below the SSID enter your network access password

Here is my video showing the ESP32-CAM: 
https://youtu.be/DUxFWfaQQgc


# ### ## # **Note: The ESP32-CAM only works with 2.4 GHz WiFi networks. My WiFi is 5GHz. That is why the page is not loading in the video. Everything else is working fine. **

Source: https://dronebotworkshop.com/esp32-cam-intro/
