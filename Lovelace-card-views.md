# Creating a new dashboard and views

Each View Assist screen is a view from a Lovelace dashboard.  I spent countless hours working on these cards and could not have what I have now without the help of @d_sellers1 , @fredrik_persson_ , and many others.  I have learned a lot of CSS during the creation of these cards but the code could use a hand if you are capable of lending one.

All of the views I've created use the custom button card.  You will need to install this if you want to use the examples in the repo but you are not limited to only using the custom button card.  Any card can be used but be sure to set every card's view type to 'Panel (1card')

See here how to install Custom Button Card via HACS:
* Custom Button Card  https://github.com/custom-cards/button-card?tab=readme-ov-file#installation-and-tracking-with-hacs



Here are the steps needed to generate a new dashboard and views:

* Go to Settings -> Dashboards -> + Add Dashboard button (at bottom)   Name your dashboard (eg Tablet)
* Click on the new dashboard on the left menu and then click the pencil icon to enter editing mode
* Click on the '+' button to add a new view
* Change the title of your view (eg clock) and change the view type to 'Panel (1 card)' and save
* From the new view, click the Add Card button in the bottom right
* Search for "Custom Button Card"
* Erase the default contents and then copy/paste the raw code provided from the links below and then hit save 

Now you are able to reference this new view in your automation calls to browser mod by using the url (eg http://192.168.0.25:8123/dashboard-tablet/clock)

------------
# Example card views

## Clock Card:

![image](https://github.com/dinki/View-Assist/assets/2521542/504443aa-d6c5-4b3a-82ad-a3e41e620516)

* View Name: clock
* Raw Code: https://raw.githubusercontent.com/dinki/View-Assist/main/Dashboard_Views/Clock/clock.yaml
* Change line 3 ```var_weather_entity: weather.home``` to your weather entity
* Change line 5 ```entity: input_boolean.lr_tablet_mic``` to the microphone on this device
* Change line 33 ```url("/local/viewassist/tropical-green-foliage-leaf-dark-background-natural-rain-forest_512343-121.jpg")``` to point to your background image.  My files are stored in HA directory /config/www/viewassist/  Note that 'local' is used instead of 'www' in the card code.  The background image is not provided as it was found from a random search.  You can probably find this one if you search or use your own.
* The alarm section has been removed to make this card more generic.  This will be added back when it can be made more universal as without the correct device this will break the card.
* This view has an issue where you cannot edit it using the standard editor as the background image obscures the edit button normally in the left corner.  This can be overcome by clicking the three dots in upper right corner and choosing Raw configuration editor

------------
## Weather Card:
![image](https://github.com/dinki/View-Assist/assets/2521542/c7c7a73c-f76a-418c-aa89-8722edaaee5b)

* View Name: weather
* Raw Code: https://raw.githubusercontent.com/dinki/View-Assist/main/Dashboard_Views/Weather/weather.yaml
* Change line 3 ```var_weather_entity: weather.home``` to your weather entity
* Change line 5 ```entity: input_boolean.lr_tablet_mic``` to the microphone on this device
* The Assist listening bar does not extend completely to the right side of the screen.  Can you fix it?
------------
## Information Card:

![image](https://github.com/dinki/View-Assist/assets/2521542/4bcc5adb-b3e6-4fae-bbee-27e790d893db)

* View Name: info
* Description: Allows for showing custom title, message, and picture elements
* Raw Code: https://raw.githubusercontent.com/dinki/View-Assist/main/Dashboard_Views/Info/info.yaml
* Example automation:
* Change line 2 ```entity: input_boolean.lr_tablet_mic``` to the microphone on this device
* Change line 4 ```var_assistsat_entity: sensor.assistsat_viewlr``` to your weather entity
* Card requires custom device configuration https://github.com/dinki/View-Assist/wiki/Satellite-Custom-Device-Configuration
------------
## Information Picture Card:
![image](https://github.com/dinki/View-Assist/assets/2521542/176f587e-b648-4acb-bbd8-529b95c37115)
* View Name: infopic
* Description: Allows for showing custom title, message, and picture elements
* Raw Code: https://raw.githubusercontent.com/dinki/View-Assist/main/Dashboard_Views/InfoPicture/infopic.yaml
* Example automation:
* Change line 2 ```entity: input_boolean.lr_tablet_mic``` to the microphone on this device
* Change line 4 ```var_assistsat_entity: sensor.assistsat_viewlr``` to your weather entity
* Card requires custom device configuration https://github.com/dinki/View-Assist/wiki/Satellite-Custom-Device-Configuration
------------


**More information coming. Please be patient as the wiki gets populated**