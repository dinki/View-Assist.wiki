**WORK IN PROGRESS**

In planning for multiple devices, both visual and audio only, I have created a custom device for the Android device.  Each additional device would have a separate configuration.  This allows for setting properties for each device that may have a unique condition for that device (eg night mode for a device in a dark room during the day).  These devices are set up in YAML as a template device in configuration.yaml:

```
template:
  - sensor:
    - name: AssistSat_ViewLR
      state: ""
      attributes:
        mode: "normal"
        night_mode: "off"
        view_lock: "off"
        view_timeout: "20"
        message: ""
        last_message: ""
        image: ""
        timer: ""
```

Unfortunately, I am not smart enough to know how to set these attributes other than using a python script.

For installation of this script see:
* hass_py_set_state https://github.com/xannor/hass_py_set_state

Once installed, automations with service calls like this can be used:

```
- service: python_script.set_state
  data:
    entity_id: sensor.assistsat_viewlr
    mode: music
```

I would love if someone can tell me a better way to do this
