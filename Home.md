# Tardigrade Bioreactor

Current Status

2/07/2019
We’ve updated the code with the continued help of Saint who is studying computer science in Melbourne. The code has been drastically simplified using a combination of array building and case switching instead of creating a paragraph to implement every menu item. Now that we have the foundations some what completed, we will be working on pseudo code to begin designing control for the in built algae culturing system.

![Algae feed chamber pseudo code](https://photos.google.com/album/AF1QipPQA9U-5OwvV0GLycl_hPv00aHT9mXeWru_cqCN/photo/AF1QipMCyKSUTb0iZYTCUxnX4jcqg_6yCd1lOD2wnl_w)


## Overview
Tardigrades are mean’t to be invincible, but the reality is far from the truth. Andrew, while trying to love them, and grow them in a happy place, has instead unintentionally led many tardigrades to their unfortunate demise in the lab. In addition, tardigrades are a point of fascination with the public. Can we hack together a system that meets the needs of tardigrades while also allowing the public to interface with them? 

The concept is a piece of equipment that can care for tardigrades in captivity looking after waste, food requirements, temperature. In addition giving the public the ability to check in on their favorite little super heroes via live streaming, twitter accounts, and more. This would give members of the public with no access to microscopes the ability to engage with the tardigrades when desired.

## Envisioned are these components
The tardigrade bioreactor powered by Arduino’s and compatible electronics
A live streaming service using Raspberry Pi accessible through the website
Tweeting ability for the tardigrades powered by Raspberry Pi tagging BioQuisitive
We can program different personas into the tweets...maybe tardigrades are bogans? Hipsters? Trying to make a great escape from their enclosure to the promised land? Who knows.

 








Design
Need to be able to control feeding 50ml per week of algae
 
 

We have 12 things that can be controlled by the arduino and 16 channel relay. Each relay can control a pump, a valve, or something else like a light.

12 relays (LP = liquid pump, SV = solenoid valve aka a valve that opens or closes electronically)
The SV’s are denoted by the two triangles pointing at each other, while pumps are circles in the above diagram. Note, the bottom right diagram is the same as the main one in the center/left but just talks about air.

The 12 relays 
airPump
light
LP1 - Media into algae (LP= Liquid Pump)
LP2 - Algae food into TC
LP3 - Sample from TC
LP4 - Waste from TC
LP5 - Fresh Water into TC
SV1 - Pump 1 outlet to algae (SV= Solenoid Valve)
SV2 - Algae Chamber 1 inlet
SV3 - Algae Chamber 2 inlet
SV4 - Algae Chamber 3 inlet
SV5 - Algae chambers to Tardigrade Chamber

Display
We’re using an LCD to see current menu options with a rotary encoder to cycle through and select menu options. It has the ability to turn left or right, and you can also push it in to select a menu option.





Rearing Tardigrades
n. Tardigrade cultures were maintained using spring water and Chlorococcum algae (Sciento) as previously described (9). For large-scale culture, H. dujardini cultures were grown at room temperature in 10-L plastic carboys filled to 5 L with deionized water. Carboys were inoculated with Chlorococcum algae, which served as a food source for the water bears. To separate tardigrades from their algal food source for DNA and RNA isolations, carboys were shaken to suspend algal sediment evenly and this solution was decanted into 150-mm glass Petri dishes. Petri dishes were placed near a bright window, but out of direct sunlight. It has previously been observed that H. dujardini move away from sunlight. After the suspended sediment had settled on the bottom of the dish, a glass pipette was used to clear algae from the edge of the dish furthest from the window. The dish was monitored over a week until visible accumulation of tardigrades could be seen in this cleared area. Using a glass pipette, tardigrades were collected and transferred to a 50-mL beaker filled with deionized water. Tardigrades were allowed to settle to the bottom of the beaker for 2 h, and the majority of the water was then removed from the beaker without disturbing the tardigrades. The beaker was again filled with deionized water to wash the tardigrades. This washing procedure was repeated an additional two times. Following the final wash, tardigrades were allowed to settle and were left overnight at room temperature.
 
 
Finding Tardigrades
 
The most reputable location to find tartigrades is in lichen growths on trees. After taking numerous samples in the same environment including moss and lichen at various locations (rocks, trees, ground) lichen on trees seems to be the best location. I found no less than 5 tardigrades (that were visible) in the tree lichen sample while I found none in the other samples. The location of the tree is also important. Looking for tardigrades in the city vs out in a park or woods is more difficult. So if possible start your hunt somewhere away from the big smoke.
 
Sample sizes
You don't want too much or too little. 3cm in diameter should be more than enough. Be sure to put these samples in labelled paper bags to prevent mould growth. Record the location of the sample on the bag and coordinates of where you go it (you can use google maps to get the longitude and latitude).
 
Sample prep
Samples should be placed in a small dish (petri dish 60mm in diameter) or cup and filled with with just enough water (I used distilled) to cover the bottom of the container and left for 24 hours. If you use too much water it will make hunting difficult, if you use too little water it may evaporate. If your container is not see through and easily operable under a microscope you'll want to transfer small volumes of water from the sample container to a slide or other viewing media.
 
Viewing tardigrades
They are tiny! While you'll be able to see them easily with 200x magnification, you don't want to hunt at this magnification as it will take you quite a while to find them! Start with a smaller magnification and be patient. Work your way in a pattern across the petri dish side to side and pause after you begin to examine a new section. You'll want to carefully observe for movement. If there is any debris, examine them as tardigrades will likely latch on to them. They are slow moving so don't expect anything to stand out obviously at lower magnifications like 20x
 
Once you've found something that could be your target, increase magnification and have a look. Be careful not to swap to 100x if you're using a standard light microscope as the lens will dip into your sample and may pick up the tardigrade! (Happened to me ): ) .
 
Picking tardigrades
If you have a small volume pipette 1ml or smaller, you can attempt to relocate the tardigrade to a different environment. If you have a micropipette, these are much easier to use and prevent you sucking up large amounts of fluid along with the tardigrade, in essence they are more accurate. A 10 to 20 microliter pipette works the best. You'll need to use some very delicate hand to eye (via microscope eye piece) coordination to do this. Once you see the tardigrade being taken into the pipette you'll want to try and stop taking up any more liquid and then transfer it to the new environment standing by.
 
Tardigrades will feed on any available source of freshwater green algae, such as Chlorella or Chlorococcum. The algae culture should be noticeably green before use. Pour 100 mL of spring water and 50 mL of the algae culture into a culture dish and inoculate with about 50 tardigrades or as many as you can capture. Feed once per week with about 50 mL of algae culture.
 
From <https://www.carolina.com/teacher-resources/Interactive/living-organism-care-guide-tardigrades/tr10552.tr>
 
 
Growing Resources
 
Algae for tardigrade dome
https://www.environment.gov.au/system/files/resources/6f80fee5-5e1a-48e6-b745-6f30333a65ae/files/tm37.pdf
https://phytotechlab.com/bold-s-basal-medium-bbm.html
https://www.sigmaaldrich.com/catalog/product/sigma/b5282?lang=en&region=AU&cm_sp=Insite-_-prodRecCold_xviews-_-prodRecCold10-1
https://www.sigmaaldrich.com/catalog/product/sial/17124?lang=en&region=AU&cm_sp=Insite-_-prodRecCold_xviews-_-prodRecCold5-4
https://pdfs.semanticscholar.org/38b1/8735870fcace90aa53ba7d4c13e788a676ec.pdf
 
Maintaining Algae
https://www.researchgate.net/post/How_long_can_I_keep_the_chlorella_growing_on_agar_plate_in_the_refrigerator
 
 
 
Barcoding on tardigrades
http://www.jlimnol.it/index.php/jlimnol/article/view/jlimnol.2013.s1.e23/548
 
Tardigrade protocols (culturing, DNA extraction, extra barcoding)
http://www.pnas.org/content/pnas/suppl/2015/11/18/1510461112.DCSupplemental/pnas.201510461SI.pdf
 
http://tardigrades.bio.unc.edu/protocols/CollectionCulture.pdf
 
More tardigrade reports (Niki Andersson)
https://pdfs.semanticscholar.org/7d15/1d9e9cb294f1972694feed82ba89a62e17f7.pdf
 
 
Setup ideas
 
 
 
Hacking Computer power supply
Which PSU rail to connect arduino to (many say use the 12v adapter and connect to 12v rail)
https://electronics.stackexchange.com/questions/334149/powering-an-arduino-with-atx-power-supply
 
$10 DC Power Supply - 1 Day DIY
 
How to Hack a Computer Power Supply (PSU) To Use as a 12V DC Power Source
 
 
 
Relays
 
How to control 16 Channel Relay module using Arduino
 
 
Control High Voltage Devices – Arduino Relay Tutorial
 
 
 
http://www.circuitbasics.com/build-an-arduino-controlled-power-outlet/
 
 
8 channel relay
Using 8 Channel Relay With Arduino (Tutorial)
 
 
Controlling LCD
Arduino Tutorial: 20x4 I2C Character LCD display with Arduino Uno from Banggood.com
 
How to Connect an I2C Lcd Display to an Arduino Uno Tutorial
 
 
 
Menu with voice & rotary encoder - Arduino
 
 
 
Time controlled Relay
Arduino Turn on / off anything at a specific time (Trigger a Relay with DS3231 RTC)
 
Ideas for later
 
Home automation
How To: DIY Home Automation with NodeMCU And Amazon Alexa
 
 
 
Web server Raspberry Pi + video streaming
https://www.instructables.com/id/How-to-Make-Raspberry-Pi-Webcam-Server-and-Stream-/
 
Tweeting photos with raspberry PI
https://raspi.tv/2014/taking-and-tweeting-a-photo-with-raspberry-pi-part-4-pi-twitter-app-series
 
http://helioslabs.blogspot.com/2015/03/raspberry-pi-urban-agriculture-tweetbot.html
 

