**(page under construction)**

Follow next steps to change Mycroft's language to Spanish

# 1. Change wake-up word to Spanish

## 1.1 Download pocketsphinx Spanish language model

Pocketsphinx is the subsystem used to recognize the wake-up word, default is English "Hi, Mycroft". It is need to add its support for Spanish.

Download language model [es-20k.lm.gz](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/Spanish/es-20k.lm.gz/download) from sourceforge cmusphinx project. 

Unpack it: 

`tar -xzf es-20k.lm.gz`

Install it ("mv") in /usr/share/pocketsphinx/model/es. Check following files are created:

`/usr/share/pocketsphinx/model/es`

`/usr/share/pocketsphinx/model/es/es.dict`

`/usr/share/pocketsphinx/model/es/es`

`/usr/share/pocketsphinx/model/es/es/feat.params`

`/usr/share/pocketsphinx/model/es/es/noisedict`

`/usr/share/pocketsphinx/model/es/es/means`

`/usr/share/pocketsphinx/model/es/es/mdef`

`/usr/share/pocketsphinx/model/es/es/mixture_weights`

`/usr/share/pocketsphinx/model/es/es/sendump`

`/usr/share/pocketsphinx/model/es/es/transition_matrices`

`/usr/share/pocketsphinx/model/es/es/variances`

`/usr/share/pocketsphinx/model/es/es-20k.lm`


## 1.2 install language in mycroft directories.

Navigate to mycroft language model directory 

`cd _your_base_dir_/mycroft/client/speech/model`

and execute commands:

`mkdir es`

`ln -s /usr/share/pocketsphinx/model/es/es es/hmm`

at the end, you must have the following directory and softlink:

`_your_base_dir_/mycroft/client/speech/model/es`

`_your_base_dir_mycroft/client/speech/model/es/hmm`


## 1.3 choice an Spanish wake-up word

Choice one wake-up word or phrase in Spanish and verify it is in the es.dict file of the language model. In it is better choice one single word with three or more phonemes. By example, check if "vivienda" word exists: 

`egrep '^vivienda ' /usr/share/pocketsphinx/model/es/es.dict`

`vivienda b i b i e n d a`

(note regex starts by ^ and ends in space)

If it is not, choice a different word or edit es.dict file to add it.  

## 1.4 configure mycroft to use Spanish and the selected word/phrase

Edit the configuration file (mycroft.conf) with following changes (see below for a complete configuration file):

    {
      "lang": "es",
    ...
      "listener": {
    ...
        "wake_word": "vivienda",
        "phonemes": "b i b i e n d a",
        "threshold": 1e-10,
        "standup_word": "vivienda",
        "standup_phonemes": "b i b i e n d a",
        "standup_threshold": 1e-10,
    ...

# 2. Recognition of Spanish commands

TODO

# 3. Mycroft patches need

Some changes in mycroft code are need. They has been submitted as pull request and mycroft team is working in its inclusion. If they are not yet present in the code you use, modify it manually:

* i18n: create_wakeup_recognizer must be configurable ( see [here](https://github.com/MycroftAI/mycroft-core/pull/575))
* i18n: language codes are not always two words (see [here](https://github.com/MycroftAI/mycroft-core/pull/611))






