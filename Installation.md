1.) Download the PollyTTS voice service. There are two choices. The first
works on Openhab 2.0 or 2.1 Snapshot [>> DOWNLOAD <<](https://www.dropbox.com/s/3twy8q2wghmb9dc/org.openhab.voice.pollytts-2.1.0-SNAPSHOT-20170615.jar?dl=0). The second supports audio formats mp3 and ogg (only works on Openhab 2.1 snapshot)[>> SNAPSHOT 2.1 Only<<](https://openhab.jfrog.io/openhab/libs-pullrequest-local/org/openhab/voice/org.openhab.voice.pollytts/2.1.0-SNAPSHOT/).


2.) Place the service binding in the addons directory. If you installed via apt it is: /usr/share/openhab2/addons/.


3.) Optional: Enter log:set DEBUG org.openhab.voice.pollytts and log:tail to receive debug messages.


4.) Optional: Enter bundle:list in the karaf console to see all installed bundles. You should find "PollyTTS Voice Service" Active.

If the PollyTTS Voice Service is listed you're ready to go!

Continue with the configuration!

<https://github.com/hillmanr/openhab2-addons/wiki/Configuration>