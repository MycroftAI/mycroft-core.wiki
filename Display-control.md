
# Using the enclosure

The enclosure is a general term which refers to the shell that houses Mycroft. The most common enclosure right now is the Mark-1 which we will use as an example below.

The Mark-1 Mouth and eyes can be controlled by skills using the `self.enclosure` object inherited from the `MycroftSkill` base class. This object acts as an interface to the enclosure and allows the skill creator to draw to the "mouth" display.

# Drawing to the mouth display

# Text

Text can be sent to the display using the `mouth_text()` method of the enclosure object.

```python
        self.enclosure.mouth_text('The meaning of life, the universe and everything is 42')
```

This method will scroll the text if it's too long to fit on the display.

## Images

To draw an image to the mouth display, the screen should first be cleared from the previous image.

```python
        self.enclosure.mouth_display(img_code="HIAAAAAAAAAAAAAA", refresh=False)
        self.enclosure.mouth_display(img_code="HIAAAAAAAAAAAAAA", x=24, refresh=False)
```
_Copied from the skill-date-time_

The code above clears the image by sending a string consisting of `HI` wich stands for a Width of 7 and a height of 8 and each A stands for a segment of 4 pixels in the off state. (The pixel values are binary encoded with `A = 0`, `B = 1`, `C = 2` etc.)

The easiest way to then draw something is to create a png-image with a maximum width of 32 pixels and a maximum height of 8 pixels and use the `mouth_display_png()` method of the enclosure object. just create a small black and white image with white meaning a dark pixel and black meaning an illuminated pixel. `mouth_display_png()` expect the first argument to be the image absolute path. optional arguments are threshold, invert, x, y, and refresh. 

```python
        self.mouth_display_png('/path/to/image.png', threshold=70, invert=False, x=0, y=0, refresh=True)
```

Example image: ![A note symbol](https://akeiexil.files.wordpress.com/2017/08/note1.png)

If for some reason you don't want to convert png's at runtime (for example when creating simple animations) [this short python script](https://gist.github.com/forslund/9d8805fd7adb9e74ec3ea321e1676a21) can be useful to convert png's to strings compatible with the `img_code` of `self.enclosure.mouth_display()`.

When skill is done with the display it is good form to reset the enclosure to the default state using 

```python
        self.enclosure.reset()
```

This will clear the screen and set blink Mycroft's eyes once.