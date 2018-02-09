1.) Download the PollyTTS voice service as stated below:  
For Openhab 2.1: and supports audio formats mp3 and ogg [>> PollyTTS SNAPSHOT 2.1 <<](https://openhab.jfrog.io/openhab/libs-pullrequest-local/org/openhab/voice/org.openhab.voice.pollytts/2.1.0-SNAPSHOT/).  
For Openhab 2.2: [>> DOWNLOAD PollyTTS 2.2.0 <<](https://openhab.jfrog.io/openhab/libs-pullrequest-local/org/openhab/voice/org.openhab.voice.pollytts/2.2.0-SNAPSHOT/).  
For Openhab 2.2 or 2.3 (Includes SSML feature) [>> DOWNLOAD PollyTTS 2.3.0 <<](https://openhab.jfrog.io/openhab/libs-pullrequest-local/org/openhab/voice/org.openhab.voice.pollytts/2.3.0-SNAPSHOT/) or from the marketplace.

2.) Place the service binding in the addons directory. If you installed via apt it is: /usr/share/openhab2/addons/.


3.) Optional: Enter log:set DEBUG org.openhab.voice.pollytts and log:tail to receive debug messages.


4.) Optional: Enter bundle:list in the karaf console to see all installed bundles. You should find "PollyTTS Voice Service" Active.

If the PollyTTS Voice Service is listed you're ready to go!

Continue with the configuration!

<https://github.com/hillmanr/openhab2-addons/wiki/Configuration>