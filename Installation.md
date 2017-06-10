1.) Download the PollyTTS voice service from [>> SNAPSHOT DOWNLOAD <<](https://www.dropbox.com/pri/get/Public/org.openhab.voice.pollytts-2.1.0-SNAPSHOT.jar?_subject_uid=12648620&w=AAC-uEzpBMylLVyQjaEE4y7eHuhFb2sYOL6SjNhOcTGKLA)

2.) Place the service binding in the addons directory. If you installed via apt it is: /usr/share/openhab2/addons/

3.) Optional: Enter log:set DEBUG org.openhab.voice.pollytts and log:tail to receive debug messages

4.) Optional: Enter bundle:list in the karaf console to see all installed bundles. You should find "PollyTTS Voice Service" Active.

If the PollyTTS Voice Service is listed you're ready to go!

Continue with the configuration!

<https://github.com/hillmanr/openhab2-addons/wiki/Configuration>