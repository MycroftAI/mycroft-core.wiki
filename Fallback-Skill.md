A Fallback skill is a skill that will be called if no intent is matched to the user input. Previously Wolfram Alpha has been the only fallback skill finding answers for general queries. Recently a system for multiple fallback skills was [added](https://github.com/MycroftAI/mycroft-core/pull/938).

The fallback skills all have a priority and will be checked in order from low priority value to high priority value. if a fallback skill can handle the user input it will create a responsee and return `True`. After this no other fallback skills are tried. This means the priority for fallbacks that can handle a *broad* range of queries should be *high* (80-100) and fallbacks that only responds to a very specific range of queries should be higher (20-80). The more specific the lower the priority value.

# Creating a fallback skill

Import the fallback skill base class

```python
from mycroft.skills.core import FallbackSkill
```

Create a derived class

```python
class MeaningFallback(FallbackSkill):
    """
        A Fallback skill to answer the question about the
        meaning of life, the universe and everything.
    """
    def __init__(self):
        super(MeaningFallback, self).__init__(name='My Fallback Skill)
        # Add your own initialization code here
```

Register the handler with the fallback system (*Note*: a Fallback skill can register any number of fallback handlers)

```python
    def initialize(self):
         """
             Registers the fallback handler
         """
         self.register_fallback(self.handle_fallback, 10)
         # Any other initialize code you like can be placed here
```

Implement the fallback handler (the method that will be called to potentially handle the utterance). The method implements logic to determine if the utterance can be handled and shall output speech if can handle the query. It shall return `True` if the utterance was handled and `False` if it was not.

```python
    def handle_fallback(self, message):
        """
            Answers question about the meaning of life, the universe
            and everything.
        """
        utterance = message.data.get("utterance")
        if 'what' in utterance \
            and 'meaning' in utterance \
            and ('life' in utterance \
                or 'universe' in utterance \
                or 'everything' in utterance):
            self.speak('42')
            return True
        else:
            return False
```

Finally the skill creator must make sure the skill handler is removed when the skill is shutdown by the system.

```python
    def shutdown(self):
        """
            Remove this skill from list of fallback skills.
        """
        self.remove_fallback(self.handle_fallback)
        super(MeaningFallback, self).shutdown()
```

And as with a normal skill the function `create_skill()` needs to be in the file to instanciate the skill.

```python
def create_skill():
    return MeaningFallback()
```



The above example can be found [here](https://github.com/forslund/fallback-meaning)