# Why?
I have Spyder2 colorimeter at my disposal and I want to use it to profile and read patches on an OLED wide gamut display. This is not entirely pointless since using it gives you a lot better precision over what you are looking at and in case you want to profile something else (camera) - an user-controllable starting point for your calibration process which produces really good results.

While challenging, I've been able to succeed in creating profiles and sample target readouts from smartphones with OLED displays (Samsung Galaxy S4 and S7) but I'm currently failing to repeat the process with an OLED TV (LG 55CX3). The issue I'm encountering is that when reading pure black display the ArgyllCMS code assumes that sensor readout of pure zero (0.0) is not a valid case and increases the sampling interval for the device to maximum which in turn makes the USB transactions unstable and the session usually fails with an error 'Instrument Access Failed'. 

Obviously, sensor reading of 0.0 for OLED is justified since pure black patch has no light emission on an OLED display and this requires tweaking the logic of ArgyllCMS, at least when using older instrument like Spyder2.

# How?
The modification is focused on the implementation of spyd2_GetReading() method in spyd2.c. The checks which assume that the readout value of 0.0 for any channel is invalid are modified so that this is no longer so - see [the details of the commit](https://github.com/iiontihy/argyllcms/commit/9c44c62c5587a50e0cd6de2d12516aca8edc1d45#diff-a071ca9bf40f1b1879c9a293066e1f8b4b59e6bb343b6e84f44318d86cd51537)

# Results (WIP)
So far it seems that the readout process no longer experiences the logic deadlock. Details will be provided as they become available 


