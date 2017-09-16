Padatious is the example based intent parser which exist as a compliment to Adapt.


## Creating intents

Padatious uses a series of example sentences to train a model identifying the intent. The examples are stored in the skills`vocab/[lang]/` folder in files with the ending `.intent`. The tomato example skill has the files

`vocab/en-us/what.is.intent`

containing examples of questions regarding what a tomato is:

```
What would you say a tomato is?
What's a tomato?
Describe a tomato.
What defines a tomato?
```

 and

`vocab/en-us/what.is.intent`

with examples of questions about mycroft's opinion about tomatoes:

```
Are you fond of tomatoes?
Do you like tomatoes?
What are your thoughts on tomatoes?

Are you fond of {type} tomatoes?
Do you like {type} tomatoes?
What are your thoughts on {type} tomatoes?
```

Note the `{type}` in above examples these are wild-cards where matching content is forwarded to the skill's intent handler.

Each file should contain at least 4 examples for good modeling.


## Creating a skill

A skill using _Padatious_ is no different than previous skills except that `self.register_intent_file()` is used instead of `self.register_intent()`.

The example tomato skill looks as follows:

```python
from mycroft.skills.core import MycroftSkill

class TomatoSkill(MycroftSkill):
    def __init__(self):
        MycroftSkill.__init__(self)

    def initialize(self):
        self.register_intent_file('what.is.intent', self.handle_what_is)
        self.register_intent_file('do.you.like.intent', self.handle_do_you_like)

    def handle_what_is(self, message):
        self.speak('A tomato is a big red thing')

    def handle_do_you_like(self, message):
        tomato_type = message.get('type')
        if tomato_type is not None:
            self.speak("Well, I'm not sure if I like " + tomato_type + " tomatoes.")
        else:
            self.speak('Of course I like tomatoes!')
```

The `register_intent_file(intent_file, handler)` methods arguments are:
- intent_file: the filename of above mentioned intent files without the `.intent` as argument.
- handler: the method/function that the examples in the intent_file should map to

The corresponding decorator is also available:

`@intent_file_handler()`

In the handler method the wild card words can be fetched from the message using

```python
    def handler(self, message):
        word = message.get('your_keyword') # if not present will return None
```

## More Information

For more information see the [Padatious repository on github](https://github.com/MycroftAI/padatious).