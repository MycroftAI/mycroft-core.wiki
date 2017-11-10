### What are web configured skill settings?
The skill settings feature on mycroft-core allows the skill developers to upload different settings to be configured in home.mycroft.ai.

### How to use
For skill developers to use this feature they need to have a settingsmeta.json file in the root directory of the skill. The settingsmeta.json requires a specific structure that needs to be followed. Below is an example of the structure from the pianobar-skill. Check out the [repo](https://github.com/ethanaward/pianobar-skill) for more info.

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
