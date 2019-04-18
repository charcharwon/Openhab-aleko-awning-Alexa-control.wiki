Welcome to the Openhab-aleko-awning-Alexa-control wiki!

I have Aleko Awning controlled with 433Mhz RF remote and wanted to be able to control them through my phone and spiraled into controlling them through Alexa. I used Sonoff RF 433 Mhz Bridge flashed with Tasmota firmware to use it with Openhab and also Portisch RF chip firmware since he decoded the Remote already. I have Openhab 2.4 running and MQTT running on a raspberry pi 3.

My awning opens in about 52 seconds and closes about 54 seconds so that is why I have the 54 number in my percent calculation.
You can say "Alexa set awning to %% command" for example.

Hope this framework helps someone, I'm just a hobbyist, not a professional.