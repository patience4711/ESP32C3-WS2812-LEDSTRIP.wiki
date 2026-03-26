To controll the behaviour of our ledstrip we can edit some settings.
### preset scene
This value determines the scene in wich the strip starts after an 'on' command other than webui (domoticz, rainmaker, http).
if we set a value of 0, an "on" command switched the last state of the light on. 
If we set another value, say 5, and "on" command will switch scene 5 ( the hue flow).
### preset hue and level.
These values define a preset color. When we click the color button, this color is set. if we have the color scene as start preset, a command "on" (domoticz, rainmaker, http) will switch this color on.
### trans speed
This value defines the speed of the color transistions in the hue flow.
### timers
In the settings of the timers we can also define in which scene the strip will be started.
The number correspondents with the numbering in the webui, so 1 is warm white, 2 is neutral, etc. 
If we choose 4, the strip is switched on in the color modus, with the in settings defined hue and sat.  