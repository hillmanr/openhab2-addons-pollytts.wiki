1.) Create a file named pollytts.cfg in the services directory 
and enter the Amazon Polly User Credentials established earlier.  You can also enter the configuration values using the paper ui. Select configuration -> services -> voice tab and select "PollyTTS"

######################## pollytts.cfg ########################
#configuration data from Amazon Polly Service when registering sample data below

accessKey=BKIAJIBOBQWL35PUIQLZ

secretKey=1zv5TS96WiJa/zBobbyeVPdeKrNkui7GwkYD8x

serviceRegion=us-east-1

######################## end of file ######################## 

Where serviceRegion is one of the following: 

us-east-2 --> US East (Ohio) 	
	
us-east-1 --> US East (N. Virginia) 	
	
us-west-2 --> US West (Oregon) 
	 	
eu-west-1 --> EU (Ireland) 	



2.) Use the Openhab Paper UI to finish the configuration.  

Select Configuration --> system and scroll down to Voice.

Under Default text-to-speech --> select PollyTTS Text-to-Speech Engine
Under Default voice --> select your prefered voice