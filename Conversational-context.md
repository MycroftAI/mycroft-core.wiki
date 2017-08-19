A skill can add context to the intent parser to create more natural interaction with Mycroft.

```
User: How tall is John Cleese?
Mycroft: John Cleese is 196 centimeters
User: Where's he from?
Mycroft: He's from England
```

Context is added manually by the skill creator using either the `self.set_context()` method or the `@adds_context()` decorator.


Consider the following intent handlers
```python
    @intent_handler(IntentBuilder().require(PythonPerson).require(Length))
    def handle_length(self, message):
        python = message.data.get('PythonPerson')
        self.speak('{} is {} cm tall'.format(python, length_dict[python])

    @intent_handler(IntentBuilder().require(PythonPerson).require(WhereFrom))
    def handle_from(self, message):
        python = message.data.get('PythonPerson')
        self.speak('{} is from {}'.format(python, from_dict[python])
```

To interact with the above handlers the user would need to say

```
User: How tall is John Cleese?
Mycroft: John Cleese is 196 centimeters
User: Where is John Cleese from?
Mycroft: He's from England
```

To get a more natural response the functions can be changed to let Mycroft know which python we're talking about by using the `self.set_context()` method to give context

```python
    @intent_handler(IntentBuilder().require(PythonPerson).require(Length))
    def handle_length(self, message):
        # PythonPerson can be any of the Monty Python members
        python = message.data.get('PythonPerson') 
        self.speak('{} is {} cm tall'.format(python, length_dict[python])
        self.set_context('PythonPerson', python)

    @intent_handler(IntentBuilder().require(PythonPerson).require(WhereFrom))
    def handle_from(self, message):
        # PythonPerson can be any of the Monty Python members
        python = message.data.get('PythonPerson')
        self.speak('He is from {}'.format(from_dict[python])
        self.set_context('PythonPerson', python)
```

When either of the methods are called the `PythonPerson` keyword is added to mycroft's context, which means that if there is a match with `Length` but `PythonPerson` is missing Mycroft will assume the last mention of that keyword. The interaction can now become the one described at the top of the page.

> User: How tall is John Cleese?

Mycroft detects the Length keyword and the PythonPerson keyword
> Mycroft: 196 centimeters

John Cleese is added to the current context
> User: Where's he from?

Mycroft detects the WhereFrom keyword but not any PythonPerson keyword, the context manager is activated and return the latest entry of PythonPerson which is _John Cleese_
> Mycroft: He's from England

The context isn't limited by the keywords provided by the current skill. For example

```python
    @intent_handler(IntentBuilder().require(PythonPerson).require(WhereFrom))
    def handle_from(self, message):
        # PythonPerson can be any of the Monty Python members
        python = message.data.get('PythonPerson')
        self.speak('He is from {}'.format(from_dict[python])
        self.set_context('PythonPerson', python)
        self.set_context('Location', from_dict[python])
```

Enables conversations with other skills as well.

```
User: Where is John Cleese from?
Mycroft: He's from England
User: What's the weather like over there?
Mycroft: Raining and 14 degrees...
```