These are items I would like to work on to improve the project

* <strike>Consolidate 'Show' sentences into fewer automations using templating WIP</strike>
* <strike>Volume card</strike>
* <strike>Top bar icons to show status like mute, alarm set, etc</stirke>
* CSS borders when on Teams call to alert others to keep volume low
* Test other Android software for audio only RTSP  (LANmic, RtpMic)
* Try on device wake word using Tasker Snowboy(?)
* <strike>Add and remove from shopping list</strke>
* Figure out how to use sentences for both View Assist (video) satellites as well as audio only.  Audio only will give more information orally than the visual devices in their sentence responses
* Beg and plead to be able to know what device is being used with Assist to know what display to send information to
* Set reminder
* <strike>Night mode</strike>
* Try fixing word wrap by using a custom card markup or something

Future tasks (less important)
------------------------------

* Camera cards get rid of border and consolidate
* Camera card automations send title
* timers
* alarms
* google short search
* Add checkbox for shopping
* Weather card with gallery slide for current conditions and forecast
* thermostat
* test with micrtsp or whatever it is called
* Better time on card with configurable timeout
* <strike>Will it rain today (forecast)</strike>
* Calendar card
* Fix weather forecast set up on my machine due to changes
* Fix info button sizes
* Fix status to be dynamic
* Add/remove from shopping list <-- Write custom sentence for remove


--------------
Automate auto restart:

You can have some check to see if this app is in the foreground and if not, reopen it
Use "app in foreground" and select the package (app) of interest
Set it to when changed and if yes than loop back into itself, if no then open the app


![image](https://github.com/dinki/View-Assist/assets/2521542/ef0a3f96-d323-4bc4-bc0f-2e3f84ed3e5a)

You can replace acceleration with any yes/no sensor that doesn't require the screen
The sensor group has lots of options, given your device supports them

