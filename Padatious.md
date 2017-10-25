Padatious is the example based ML intent parser which exists as a compliment to Adapt.


## Creating intents

Padatious uses a series of example sentences to train a model identifying the intent. The examples are stored in the skills`vocab/[lang]/` folder in files with the ending `.intent`. For example, if you were to create a tomato skill to ask things about tomatoes, you would create the file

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

## Creating Entities

In the above example, `{type}` will match anything. While this makes the intent flexible, it will also match if we say something like `Do you like eating tomatoes?`. It would think the type of tomato is `eating` which doesn't make much sense. Instead, we can specify what type of things the `{type}` of tomato should be. We do this by defining the `type` entity file here:

`vocab/en-us/type.entity`

which would contain something like:

```
red
reddish
green
greenish
yellow
yellowish
ripe
unripe
pale
```

Now, we can say things like `Do you like greenish red tomatoes?` and it will tag `type:` as `greenish red`.

## Creating a skill

A skill using _Padatious_ is no different than previous skills except that `self.register_intent_file()` is used instead of `self.register_intent()`. To register a `.entity` file, use `self.register_entity_file()`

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
        word = message.data.get('your_keyword') # if not present will return None
```

## Advanced Usage

### Parentheses Expansion

Sometimes you might find yourself writing a lot of variations of the same thing. For example, to write a skill that orders food, you might write the following intent:

```
Order some {food}.
Order some {food} from {place}.
Grab some {food}.
Grab some {food} from {place}.
```

Rather than writing out all combinations of possibilities, you can embed them into a single line by writing each possible option inside parentheses with `|` in between each part. For example, that same intent above could be written as:

```
(Order | Grab) some {food} (from {place} | )
```

### Number matching

Let's say you are writing an intent to call a phone number. You can make it only match specific formats of numbers by writing out possible arrangements using `#` where a number would go. For example, with the following intent:

```
Call {number}.
Call the phone number {number}.
```

the **`number.entity`** could be written as:
```
+### (###) ###-####
+## (###) ###-####
+# (###) ###-####
(###) ###-####
###-####
###-###-####
###.###.####
### ### ####
##########
```

### Entities with unknown tokens

Let's say you wanted to create an intent to match places:
```
Directions to {place}.
Navigate me to {place}.
Open maps to {place}.
Show me how to get to {place}.
How do I get to {place}?
```

This alone will work, but it will still get a high confidence with a phrase like `How do I get to the boss in my game?`. We can try creating a `.entity` file with things like:

```
New York City
#### Georgia Street
San Francisco
```

The problem is, now anything that is not specifically a mix of New York City, San Francisco, or something on Georgia Street won't match. Instead, we can specify an unknown word with `:0`. This would would be written as:

```
:0 :0 City
#### :0 Street
:0 :0
```

Now, while this will still match quit a lot, it will match things like `Directions to Baldwin City` more than `How do I get to the boss in my game?` (Currently, the number of `:0` words is not fully taken into consideration so the above might match quite liberally, but this will change in the future).

## More Information

For more information see the [Padatious repository on github](https://github.com/MycroftAI/padatious).