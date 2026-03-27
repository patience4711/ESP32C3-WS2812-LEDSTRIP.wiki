## means of controlling
The ledstrip can be controlled in several ways. There are some important things to know as to the behaviour of the control elements. Below some explanation. 
### 1. Persistance
When the light is switched off, all settings are remembered, the scene, color and brightness. This means that when is it switched on, f.i. by a voice command,  it always returns to the last state. After a reboot however, color/level settings are set to default. 

The above is true when, in the settings, scene = 0. If we set scene to 4, an 'on' command will start scene 4 (color) with the predefined (settings hue and saturation) values. Again we can disable that by setting the hue and sat values to null. 

### 2. The webinterface. 
We have multiple control elements here, 6 buttons and 3 sliders. Any controll element, other than the off button, switches the strip on. With the sliders we can also set a brightness level. When we slide to a value, the lamp goes on when it was off. Else, the dim level changes. We can also switch off when we slide completely to the left. Better is to switch off with the off button because the last dim level is remembered then. (When this is made 0 with the slider, the default level is set). 

When we switch off, a timer that has switched on at that moment, will be disabled. Otherwise, when we switch the lamp off, the timer would put it on again.

### 3. Via the rainmaker app and google-home
We can use voice commands, like "hey google, ledstrip on" or "make ledstrip 20%". When we say 'make ledstrip 20%' it goes on when it was off.  If we say 'make ledstrip 0%' it switches off. When we switch off, a timer that has switched on at that moment will be disabled.

### 4. The optional fysical button. 
When we click the button the lamp goes on or off. If we hold the button, the level changes in a direction. Next time if we hold the button, this direction is reversed. We can only switch of with the buttonclick. Like above, an eventual timer will be disabled. (override) 

### 5. Mosquitto. 
Sending in a message that contains the idx of the device and nvalue=1 in a valid json format, will switch the lamp. Example {"idx":123,"switchcmd":"On"} will switch the lamp on. a message like {"command":"switchlight","idx":123,"switchcmd":"Set Level","level":30} will switch the lamp on (when it was off to level 30, or when it was on, dim to level 30. 
Normally these commands are send by domoticz when we handle the webui or a timer switches on.

This way we can make the lamp go on f.i. when our domotica program sees motion via a sensor. Or other events (timers) that should trigger the lamp.

### 5. Http. 
When we send an api like ip_of_esp32/SW=ON the lamp goes on, SW-OFF and it goes off. This also overrides an eventual timer. The level can be controlled like so: 'http://ip_of_esp32/sliders?slider=3&val=40) (max 100). This way we can also control slider 1 (hue) ans slider 2 (sat) 

