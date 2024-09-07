# Welcome to the View Assist Wiki

View Assist provides visual feedback for the Home Assistant Assist voice assistant using a collection of different automations, custom sentences, scripts, and extensions with the view being displayed on any Android device.  Multiple devices can join the View Assist satellite network and interact.  This is not limited to Android devices as ESPHome satellites are also supported.  The project is still a work in progress but is fully functional.  

<a href="https://www.youtube.com/watch?v=t0jG4LZzKqs"><img src="https://img.youtube.com/vi/t0jG4LZzKqs/mqdefault.jpg" width="60%"></a>

^^^ Click for demo video on Youtube ^^^


*WARNING* I am not a programmer I am just someone who knows just enough to be dangerous.  I am 100% certain that better ways exist than the way I am doing things and I am hoping that the HA community will continue to help improve this project through code submissions and comments in the issues section. 

The information in this repo is separated into different subdirectories with additional readmes in each.  This project is designed so that you can pick and choose the parts that you want for your needs.  The custom sentences can be modified for those who may only be interested in voice only.  The dashboard views may be interesting to others who are writing their own custom sentences.


UDPATE:  I've been made aware of a really cool device and I've been working on getting it to work with View Assist.  The Lenovo Thinksmart device is a nice Android tablet with a nice sounding speaker at an unbelievably low price (~$40 USD). https://amzn.to/4bRBnhk

Join the View Assist Discord:
https://discord.gg/3WXXfGAf8T


-----------------
# Updates

## September 7 2024

August brought us a ton of changes and lots more custom sentences.  Some of the highlights were:
* Browse your favorite website on your View Assist Satellite
* Search Wikipedia using voice
* Use AI to do searches
* Get sports scores from US major sports teams 
* Get accurate estimated travel times using Waze

With these, the addition addition of pyscript has opened a lot of new avenues for improvement.  A long outstanding request for my personal use as well as user request is the addition of timers.  I am happy to say that I now have timers working on my dev system!  This timer system will allow users to not only set timers but also alarms and reminders.  Additionally, I am sure that this can be extended further to allow users to do things like 'play sound machine for 20 minutes'.  Exciting times ahead.

On the social front, we continue to increase our Youtube subscribers and recently crossed over to 200 Discord members.  This is fantastic and the community is really showing up to not only help each other but also to contribute.  User theonecubed has put in some hardwork to get the framework done for the View Assist wiki move from Github over to Docusarus.  This will prove to be most beneficial as other users will now be able to contribute via Github pull requests.  Everyone is encouraged to participate with wiki updates.

## August 12 2024

It's been a while since the last update but this is not due to lack of activity.  Things are really coming together and the wish list items have been getting checked off regularly.  We are making great strides and several users including myself have been able to put these devices into daily use in replacement of their commercial voice assistants.  Things are not perfect but they are definitely getting better daily with the help of a bunch of different folks making contributions and offering guidance.  It is greatly appreciated and I am excited to see where we will be in the coming months.

## July 2 2024

Our rollout for core functionality has been completed and I am happy to report that the number of users using View Assist is growing every day.  Our Discord server continues to offer great support on both the hardware side (TSV in particular), troubleshooting, and development. We are currently working on additional functionality through additional views and custom sentence blueprints.  Stay tuned for more!
 
## June 11 2024

We are closing in on complete roll out with only a few more items needing to be sorted.  I am pleased to say that support for the project is fantastic with a good number of folks helping out on Discord.  We are growing in number of both Discord users and Youtube subscribers which gives the project more visibility and the number of people lending a hand is growing in turn.  The goal is to have everything rolled out and start pumping out custom sentences and views to expand the capabilities of View Assist.

##  May 31 2024

All videos and wiki pages are now available for creating the Assist satellite devices using Stream Assist for wake word detection.  At present, someone should be able to go through the wiki and/or Youtube videos and install the components necessary to create a device that will listen for wake word and then action and respond.  Next steps are underway for tying these devices into the View Assist system.  The first video for this was uploaded today with a few more to follow before the complete View Assist configuration series is complete.  We have some good folks beta testing VA on the Discord channel and it is fantastic to see them get their VA system running and the excitement that follows.  More good stuff coming soon.

##  May 10 2024

Things are pretty crazy with work and life events but these should settle down next week.  Despite this I have managed to release a few videos.  I'll be honest, I am not in this to make flashy Youtube videos with cool WLED lighting.  What you see is what you get.  I am here to help others set up View Assist and to build a foundation for easy to share, expandable functionality for Assist with all satellites being able to operate both as a group and individually.  The videos are one shot recordings and there will be hiccups but I'll do my best to address anything needing to be corrected in the comments and here on the wiki.  The videos are really a means to provide additional context to the wiki.

If you haven't checked out the Youtube channel please take a look and, not to sound cliché, like, subscribe, and comment as this will help draw a larger audience and perhaps some other contributors.  

https://www.youtube.com/channel/UCm1i3EkmUwsQnrbq_Sr37jw

##  April 18 2024
Decided that it may be wise to include some status updates as if you look at the file upload dates it appears that the project is not active.  Nothing could be farther from the truth.  As it stands now, some major enhancements have been implemented.  Some of these include:

    * Ability to control displays individually
    * Modes have been enabled as well as do not disturb
    * Ability to include voice only satellites both with onboard wake word (eg ESP32) and with HA handling the wake words (eg anything using Stream Assist)
    * Additional custom sentences for media playback, volume control, weather forecast, shopping list, setting alarms and reminders, and others

The delay in posting is due to the need to tighten things up and reduce the amount of effort required for users to implement and to better handle errors.  I have made a lot of progress on this front and hope that I will be able to release the enhanced version soon






-----------------


Want to support this project?  Click the button below.  Thank you!

<a href="https://www.buymeacoffee.com/dinki" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="width: 10% !important;width: 217px !important;" width="20%"></a>

 