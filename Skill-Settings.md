# What are skill settings?
Skill settings is a simple extension of the python dict that enables local storage of settings and can be accessed from the MycroftSkill class. Additionally it can interact with a backend system to provide a GUI interface for skills configuration, described by meta-data described in an optional 'settingsmeta.json' file.

# How to use skill settings
Since the skill settings inherits from a python dict, you can interface with it like any other python dictionary.
```python
print self.settings.get('meaning of life') # outputs None... oh.. :(
self.settings['meaning of life'] = 42
print self.settings.get('meaning of life') # outputs 42! yay
```
# Extended Features

## settings.json
settings.json is a file that get's created in the root skill directory, when a skill uses the skill settings features. When a skill get's shutsdown (usually when restarting a service, or reloading a skill), it will create a settings.json file in the skill root directory and store the dictionary data there. Additionally when a skill loads, it reads the settings.json file and loads the settings into the skill. 

## settingsmeta.json (Web Configurable)
The skill settings feature on mycroft-core allows the skill developers to upload different settings to be configured in home.mycroft.ai.

### How to use the web configuation
For skill developers to use this feature they need to have a settingsmeta.json file in the root directory of the skill. mycroft-core will also automatically sync the settings.json with the settings you allow users to configure on home.mycroft.ai. 


The settingsmeta.json requires a specific structure that needs to be followed. Below is an example of the structure from the pianobar-skill. Check out the [repo](https://github.com/ethanaward/pianobar-skill) for more info. It has pretty good examples on how you would use the web configs.

```json
{
    "name": "Pandora",
    "skillMetadata": {
        "sections": [
            {
                "name": "Login",
                "fields": [
                    {
                        "name": "email",
                        "type": "email",
                        "label": "Email",
                        "value": ""
                    },
                    {
                        "name": "password",
                        "type": "password",
                        "label": "Password",
                        "value": ""
                    }
                ]
            }
        ]
    }
}
```
### Explanation

#### name (String)
Display name for this setting block, to be shown on home.mycroft.ai Skills page.  Can be multiple words but should be a single-line.

#### skillMetadata (Object)
One or more sections

#### sections (Array)
Array with all the configuration sections

#### sections > name (String)
Group name / display label to be shown on home.mycroft.ai

#### sections > fields (Array)
Array of fields, each "field" is an object

#### sections > fields > field > name	(String)
Field name will be used to set the value to the skill.  Not defined for type = ‘Label’
The generated settings.json will use this name for the entered data.

#### sections > fields > field > label	(String)
Text to be displayed above the data entry box (or by itself, for type=’label’)

#### sections > fields > field > type	(Enum) 
note: any combo of upper/lower is acceptable
Type of this field.  Supported types are:

* Text          (any kind of text)
* Email		(text validated as an email address)
* Number	(text validated as a number)
* Password	(text hidden from view by default)

#### sections > fields > field > value	(String)
(Optional) Initial value for field

#### sections > fields > field > placeholder (String)
(Optional) Placeholder text to show before data is entered in the field (or possibly as a tooltip) 

#### sections > fields > field > options (String)
(Only for type=’option’) List of valid options to be presented to the user, semicolon separator.  
In one of these formats:   “value 1; value 2; value 3...”  (sCSV)
			     “Label, plus some stuff 1|value1; Label 2|Value 2; Value 3, …”
