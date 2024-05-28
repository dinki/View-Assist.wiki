The core View Assist (VA) dashboard is configured to use a base custom button card templates.  This dashboard is the framework for the views.  The template also sets common default variables like time and temperature which are used on different views.  This allows for code reduction and consistency.  Data display views are then created.  These are much smaller than the dashboard template views as they leverage this framework.  The simplicity in these views should make it less intimidating for others to create and share their custom views.

**NOTE This page is under beta testing review.  This information is subject to change.  You have been warned**

# Prerequistes

The VA dashboard and views are built using several great frontend Lovelace cards and utilities.  These are easily installed via HACS.  These must be installed prior to configuring the dashboard and views for use with VA.  Search and install each of these:

* layout-card
* card-mod
* button-card

# Dashboard Installation

* Create a new dashboard in Home Assistant by going to Settings > Dashboards
* Add Dashboard
* New dashboard from scratch
* Title dashboard "ViewAssist" and icon "mdi:glasses"
* Click Create
* Open the new dashboard, click three dots and Edit dashboard
* Click the three dots and choose "raw configuration editor"
* Copy and paste this YAML code ([link to GH raw code](https://raw.githubusercontent.com/dinki/View-Assist/alphatesters/View%20Assist%20dashboard%20and%20views/dashboard/dashboard.yaml))
* At the top of the configuration you will need to modify these variables to match your configuration:
     * var_weather_entity: YOUR WEATHER ENTITY
     * var_assist_group: YOUR VIEW ASSIST GROUP ENTITY
     * use_24_hour_time: true for 24 hour clock false for 12 hour am/pm clock
* Click Save
* Click X to close the Edit Configuration screen

# View Installation

View Assist uses custom views as the display mechanism for various data presentations.  Create a new view per unique display.  Pay special attention to how these are named and configured.

## Creating a new view

To create a new view: 
* Go to the ViewAssist dashboard you created above
* Click the pencil icon on the right to get into editing mode
* Click the '+' icon on the right of the View bar
* Give the View a name in the title field (eg clock)
* Change view type to 'Panel (1 card)'
* Click save

## Add the View Assist card
* Go to the View you just created
* Click '+ Add Card' in the bottom right
* Search for 'Manual' card and choose it
* Highlight the default text and delete it
* Find a card template in the files section and copy paste the raw code into the card configuration (eg [link to clock GH raw code](https://raw.githubusercontent.com/dinki/View-Assist/alphatesters/View%20Assist%20dashboard%20and%20views/views/clock/clock.yaml)
* Click 'Save'
* Click 'Done' on the top bar

Note that the included example uses a background image.  This image will need to be copied to your www directory and stored in a directory named 'viewassist' .  I found this image online and it may not be public domain so I will probably replace this with another file before releasing past beta testing.  This file can be found here:  https://github.com/dinki/View-Assist/blob/alphatesters/View%20Assist%20dashboard%20and%20views/views/clock/leaf-darker-background.jpg


--------

Special thanks to @mngarchow for the written instructions and continued support
