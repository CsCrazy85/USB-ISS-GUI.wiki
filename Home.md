# USB-ISS-GUI


A graphical user interface for communicating via USB-ISS Dongle with embedded MCU or other targets with serial port. Picture below should clarify this intent:

![USB-ISS GUI Tool](https://github.com/CsCrazy85/USB-ISS-GUI/blob/master/USB-ISS-GUI%20Serial%20usage%20picture.png)

The USB-ISS module itself looks like this:

![USB ISS Module](https://github.com/CsCrazy85/USB-ISS-GUI/blob/master/usb-iss-mokkula.png)

GUI Tool looks like this:

![GUI tool](https://github.com/CsCrazy85/USB-ISS-GUI/blob/master/usb-iss-final-application.png)

# How to install
Required software packages are listed below. Please use pip install to download the following libraries:

* wxPython [https://wxpython.org/](https://wxpython.org/)
* usb-iss [https://pypi.org/project/usb-iss/](https://pypi.org/project/usb-iss/)

After you have downloaded above, go to the directory where usb-iss is installed (Python/Python37-32/Lib/site-packages/usb-iss) and replace serial_.py file with the serial_.py file found in the [https://github.com/CsCrazy85/USB-ISS-GUI/blob/master/usb_iss.zip](zip package). This has to be done, because otherwise program won't read anything or reads wrong amount of data from USB-ISS Module itself. 

# How to use
Select the port where the USB-ISS is connected to and hit the connect-button. If the module is detected online, then data is immediately received and you can start your data in plain text (utf-8) mode or in hexadecimal mode (tick the "Send hex data only" checkbox).

When sending data in HEX-mode, use only hex-values without 0x -prefix, for example: aa55ff.