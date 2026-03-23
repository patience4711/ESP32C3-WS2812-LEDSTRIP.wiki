To get mosquitto nicely work with domoticz here are some tips:

publish topic
In domoticz, set "hardware -> mosquitto -> publish topic" to "index". This means that a message from domoticz is published in "domoticz/out/idx". When your sensor has idx 981 then its messages go to domoticz/out/981. Now in your esp device, the 'in topic' should be set to domoticz/out/981 see below.

mqttsettings

In this topic now only messages appear that are relevant to our device. So when a message arrives for a dimmer device, it contains a.o.:

{
"Level" : 0,
"idx" : 981,
"nvalue" : 0,
"color" : "R G B",
}

In this json the nvalue determines 'on' (not 0), 'off' (0). The ESP dimmer software handles this as follows:

nvalue != 0 :the lamp switches on,
nvalue == 0 :the lamp switches off,
The webpage is updated accordingly and always reflects the dimmer value and on/off state.

testing
To see what is happening you can login on your device where the broker is running (raspberry?). To subscribe to domoticz/out/981, you type in the teminal:
mosquitto_sub -h localhost -t domoticz/out/981
In domoticz you can switch the involved sensor (with idx 981) and a message should appear. If you subscribe to 'domoticz/in' you can see whether your ESP sends messages to domoticz.