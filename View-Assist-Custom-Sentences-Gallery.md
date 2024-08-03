View Assist is easily extendable by adding custom sentences which provide data to different custom views.  On this page you will find a gallery of premade custom sentences.  You will find links to the requirements and installation instructions.  Blueprints have been made available for easy installation.  All custom sentence blueprint require that Stream Assist user have version 2.1.0 or greater.

We encourage everyone to share their creations so that others might enjoy what you have brought to life.

## Ask AI

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fdinki%2FView-Assist%2Fmain%2FView+Assist+custom+sentences%2FAsk+AI%2Fblueprint-askai.yaml)

* **Description**: This custom sentence allows for an on demand call to OpenAI for answering questions about life, love and happiness. Seriously though, this allows the user to use LLM to get answers to questions and greatly simplifies the need for coding a lot of these things by hand. Be warned, though. LLMs are known to provide bogus answers sometimes so use with caution.

* **Usage**:  User says "Ask AI" plus the question to be answered
* **Requirements**:
  * **View**:  [Info view](https://github.com/dinki/View-Assist/wiki/View-Assist-Custom-Views-Gallery#info)
  * **Integrations**: [Open AI Conversation](https://www.home-assistant.io/integrations/openai_conversation/)
  * **API Key**: A paid API key is required
* **Detailed install**: [Detailed instructions](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/Ask%20AI)
* **Video**:

  <a href="https://www.youtube.com/watch?v=2xSvFU5Xlss"><img src="https://img.youtube.com/vi/2xSvFU5Xlss/mqdefault.jpg" width="60%"></a>

  Detailed install video:
  https://www.youtube.com/watch?v=2xSvFU5Xlss




## Broadcast

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fdinki%2FView-Assist%2Fmain%2FView+Assist+custom+sentences%2FBroadcast%2Fblueprint-broadcast.yaml)

* **Description**: This custom sentence will sound an alert sound and broadcast an audio message to all View Assist satellites that are not in do not disturb mode.  The text version of the message will appear on the screens of all View Assist satellites with displays that are not in hold mode.
* **Usage**:  User says "Broadcast" plus the message to broadcast
* **Requirements**:
  * **View**:  [Info view](https://github.com/dinki/View-Assist/wiki/View-Assist-Custom-Views-Gallery#info)
  * **Integrations**: Chime TTS [video](https://youtu.be/yU4H2-o66lI) [project page](https://nimroddolev.github.io/chime_tts/docs/quick-start/installing-chime-tts), Google Translate TTS [YAML Code](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/Broadcast#google-translate-configuration) [HA page](https://www.home-assistant.io/integrations/google_translate/)
* **Detailed install**: [Detailed instructions](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/Broadcast)
* **Video**:

  <a href="https://www.youtube.com/watch?v=dZLcBbkZaes"><img src="https://img.youtube.com/vi/dZLcBbkZaes/mqdefault.jpg" width="60%"></a>

  Detailed install video:
  https://youtu.be/dZLcBbkZaes
## How's the weather

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fdinki%2FView-Assist%2Fmain%2FView+Assist+custom+sentences%2FHows+the+weather%2Fblueprint-howstheweather.yaml)

* **Description**: Allows user to request current weather conditions and see those conditions and forecast
* **Usage**:  User says "How's the weather"
* **Requirements**:
  * **View**:  [Weather view](https://github.com/dinki/View-Assist/wiki/View-Assist-Custom-Views-Gallery#weather)
* **Detailed install**: [Detailed instructions](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/Hows%20the%20weather)
* **Video**:

  <a href="https://www.youtube.com/watch?v=DvKvlPslk6M"><img src="https://img.youtube.com/vi/DvKvlPslk6M/mqdefault.jpg" width="60%"></a>

  Detailed install video:
  https://youtu.be/DvKvlPslk6M


## Spell a Word

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fdinki%2FView-Assist%2Fmain%2FView+Assist+custom+sentences%2FSpell+a+Word%2Fblueprint-spellaword.yaml)


* **Description**: Allows user to ask for the spelling of a word or phrase and Assist will spell the word and show the spelling
* **Usage**:  User says "How do you spell [WORD]"
* **Requirements**:
  * **View**: [Info view](https://github.com/dinki/View-Assist/wiki/View-Assist-Custom-Views-Gallery#info)
* **Detailed install**: [Detailed instructions](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/Spell%20a%20Word)
* **Video**:

  <a href="https://www.youtube.com/watch?v=dwpyLqngCM8"><img src="https://img.youtube.com/vi/dwpyLqngCM8/mqdefault.jpg" width="60%"></a>

  Detailed install video:
  https://youtu.be/dwpyLqngCM8

## List Management

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fdinki%2FView-Assist%2Fmain%2FView+Assist+custom+sentences%2FList+Management%2Fblueprint-listmanagement.yaml)


* **Description**: Allows user to add and remove items from a shopping list.  User can also request to show the shopping list and it will be displayed on View Assist satellite devices with displays.
* **Usage**:  User says "Add bread to my shopping list", "Remove eggs from shopping list", "Show me my shopping list", etc
* **Requirements**:
  * **View**: [List](https://github.com/dinki/View-Assist/wiki/View-Assist-Custom-Views-Gallery#info)
* **Detailed install**: [Detailed instructions](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/List%20Management)
* **Video**:

  <a href="https://www.youtube.com/watch?v=h6WmQ7LiO_0"><img src="https://img.youtube.com/vi/h6WmQ7LiO_0/mqdefault.jpg" width="60%"></a>

  Detailed install video:
  https://youtu.be/h6WmQ7LiO_0

## Show Webpage

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fdinki%2FView-Assist%2Fmain%2FView+Assist+custom+sentences%2FShow+Webpage%2Fblueprint-showwebpage.yaml)


* **Description**: Shows a webpage of the users choosing by configuring the website url, command text trigger, response text, and whether to set device to hold mode to avoid interrupted surfing.
* **Usage**:  User says "Browse Home Assistant" or "Show my recipes" or similar and the web page opens in hold mode
* **Requirements**:
  * **View**: [Webpage](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20dashboard%20and%20views/views/webpage)
* **Detailed install**: [Detailed instructions](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/Show%20Webpage)
* **Video**:

  <a href="https://www.youtube.com/watch?v=Vun2GC_xW-8"><img src="https://img.youtube.com/vi/Vun2GC_xW-8/mqdefault.jpg" width="60%"></a>

  Detailed install video:  https://youtu.be/Vun2GC_xW-8

## Search Wikipedia

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fdinki%2FView-Assist%2Fmain%2FView+Assist+custom+sentences%2FSearch+Wikipedia%2Fblueprint-searchwikipedia.yaml)


* **Description**: User can search for general knowledge questions on people, places, things, etc on Wikipedia
* **Usage**:  User says "Search for [keyword]" or "Tell me about [keyword]" and results will be spoken and shown on view enabled devices
* **Requirements**:
  * **View**: [Info](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20dashboard%20and%20views/views/info), [Infopic](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20dashboard%20and%20views/views/infopic)
  * **Extension**: Pyscript installed via HACS [Install video](https://youtu.be/jpJxZaisbGQ)
  * **Script**: [viewassist-wikisearch.py
](https://raw.githubusercontent.com/dinki/View-Assist/main/View%20Assist%20custom%20sentences/Search%20Wikipedia/viewassist-wikisearch.py)
* **Detailed install**: [Detailed instructions](https://github.com/dinki/View-Assist/tree/main/View%20Assist%20custom%20sentences/Search%20Wikipedia)
* **Video**:

  <a href="https://www.youtube.com/watch?v=6pUEMUD2QcU"><img src="https://img.youtube.com/vi/6pUEMUD2QcU/mqdefault.jpg" width="60%"></a>

  Detailed install video:
  https://youtu.be/6pUEMUD2QcU