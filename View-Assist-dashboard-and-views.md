The core View Assist (VA) dashboard is configured to use a base custom button card templates.  This dashboard is the framework for the views.  The template also sets common default variables like time and temperature which are used on different views.  This allows for code reduction and consistency.  Data display views are then created.  These are much smaller than the dashboard template views as they leverage this framework.  The simplicity in these views should make it less intimidating for others to create and share their custom views.

# Prerequistes

The VA dashboard and views are built using several great frontend Lovelace cards and utilities.  These are easily installed via HACS.  These must be installed prior to configuring the dashboard and views for use with VA.  Search and install each of these:

* layout-card
* card-mod
* button-card

# Dashboard Installation

Create a new dashboard in Home Assistant by going to Settings > Dashboards

Add Dashboard

New dashboard from scratch

Title dashboard "ViewAssist" and icon "mdi:glasses"

Click Create

Open the new dashboard, click three dots and Edit dashboard

Click the three dots and choose "raw configuration editor"

Copy and paste this YAML code ([link to GH raw code](https://raw.githubusercontent.com/dinki/View-Assist/alphatesters/View%20Assist%20dashboard%20and%20views/dashboard/dashboard.yaml))

Click Save

Click X to close the Edit Configuration screen

--------

Special thanks to @mngarchow for the written instructions and continued support
