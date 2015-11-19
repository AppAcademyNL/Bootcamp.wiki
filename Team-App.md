You can read the app definition statements of the _Team App_ below. If you want to read up on the app design and development process, you can consult 

[Apple - iOS Human Interface Guidelines - From concept to product](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Process.html#//apple_ref/doc/uid/TP40006556-CH6-SW1)

[Apple - Start Developing iOS Apps Today - Defining the ocncept](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/AppDevelopmentProcess.html#//apple_ref/doc/uid/TP40011343-CH4-SW1)


## fcMurderSpot
Fehim, Cor

For adults who get thrilled by any kind of murder, fcMurderSpot is a murder spot pointing and storing app that easily shows you locations where murders took place, unlike the murder walking guides in major cities our product enables you to find your own spots and store new spots when murder happens close to you.

Persona:  John Doe
- Male
- Age 32
- Married with children (2 kids < 10 Y)
- Bookkeeper
- Loves A. Christie and Bones

Model:

   User:  
		username			PFUser  
		password 			PFUser    
  

   Murder:  
		usernamespotter		NSString  
  		dateEntered		NSDate  
		dateMurdered		NSDate  
		locationCurrent		CLLocation  
                locationMurder          CLLocation  
		address			NSString (* NSLocation)  
		comment			NSString  
		category 		NSArray  
			(gun, knife, blunt weapon, poisoning, strangling, other)  
		image			UIImage  
		thumbnail of image	UIImage  
   Weapon:  
               weaponType               NSString   


##StarStruck
For the celibrity worshipper and the alert people watcher, who want to share the glory of celebrity encounters, 
StarStruck is a stalking tool that provides instant VIP geolocation. Unlike static websites, StarStruck lets you share your encounters and zoom in on your fave celeb or hotspot. 
Persona: Jane Doe
Female: 38
Prof: Pet store employee
Loves: Cats, Toppers