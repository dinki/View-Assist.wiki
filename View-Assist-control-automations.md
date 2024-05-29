View Assist is controlled using core control automations per view device.  Other automations control things like alarms and reminders.  This page details the installation and configuration of some of these automations

# Installation

## set_state
The View Assist satellite devices hold data and settings.  These devices and their attributes are updated using a python script called set_state .  Here is how to install this python script for use with View Assist

* Open the configuration.yaml file located in the /config directory in a file editor
* Add a line to the bottom of the configuration file containing ```python_script:``` and save the file
* Restart Home Assistant
* Go back into file editor and create a directory in /config called ```python_scripts```
* Download the set_state.py by clicking this link:   <a id="raw-url" href="https://github.com/joergklein/packages/raw/master/centos/8/x86_64/rpms/hello-2.10-1.el8.x86_64.rpm">hello-2.10-1.el8.rpm</a>

for more information see the set_state Github page at: https://github.com/xannor/hass_py_set_state

## Per device display control
The View Assist display satellites have different modes for how screens are shown on the device and for how long.  This behavior is controlled by an automation.  Below is a blueprint that will configure these automations for each device.

XXXXXXXXXXXXXXXXXXXXX
XXXXXXXXXXXXXXXXXXXXX

## Alarm/Reminder control
Each device has the capability to set alarms and reminders attached to that satellite device.  This blueprint below will allow you to easily install this automation by clicking the button to add it to your Home Assistant instance.
