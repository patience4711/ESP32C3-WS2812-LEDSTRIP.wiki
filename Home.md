![frontpage](https://github.com/user-attachments/assets/cd806a11-931c-455e-af12-725753b7a475)

### global working
The software can control a WS2812 led strip. Above you see the frontpage. If the device is off, clicking any control but off will put it on. Clicking the off button wil switch the light off. When another entity (e.g. mosquitto) puts the light on, the scene is indicated by the darker color of the relevant button. 

When other entities like MQTT, GoogleHome, a button, domoticz, change the state, this is reflected in all the user interfaces.

We can set the properties if the light bij moving the sliders. We can set the hue and saturation to set the color and the dim slider for the brightness. At switch-on this level is remembered and used. The device has its own time management that is synchonized every night with the internet. It calculates the switch times for each timer at the present day. The timer switches on in a predefined scene and brightmess value. 

The menu is only accessable with a admin password. And only from within your own home network. There are links to several settings and information, a reboot command and a factory reset command.

### various means of control
We can control the device with the web-ui, rainmaker app, voice commands (google home), mosquitto and http commands. All these controllers have to communicate to reflect the current state in their user interfaces. If we p.e. move the slider in rainmaker app, this is also seen by domoticz and the webui of the ESP. And vice versa.

### example
With the help of presets we can control the behaviour of out ledstrip.
An example of the numerous options: When we say "hey google,  ledstrip on":
 - if we don't have presets, the strip goes on in the state it was when previously switched off. 
 - if we have a preset scene 1 (warm white), the strip goes on in warm white.
 - if we have preset scene 4 (color) , the lamp goes on in the last set color.
 - if we have preset scene 4 (color) and presets for hue and sat, the lamp goes on in the preset color.

