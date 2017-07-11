# **(page under construction)**

Follow the next steps to change Mycroft's language to French

# 1. Change wake-up word to French

## 1.1 Download the generic French dictionary and the French acoustic model trained with latest sphinxtrain.

Pocketsphinx is the subsystem used to recognize the wake-up word, default is English "Hi, Mycroft". It is need to add its support for French.

Create the folder for pocketsphinx files:

`mkdir -p /usr/local/share/pocketsphinx/model/fr/fr`

### 1.1.1 Install the dictionary

Download the dictionary [fr.dict](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/French/fr.dict/download) from sourceforge cmusphinx project:

`wget https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/French/fr.dict/download -O fr.dict`

Copy the file in the folder:

`cp fr.dict /usr/local/share/pocketsphinx/model/fr`

### 1.1.2 Install the acoustic model

Download acoustic model [cmusphinx-fr-ptm-5.2.tar.gz](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/French/cmusphinx-fr-ptm-5.2.tar.gz/download) from sourceforge cmusphinx project:

`wget https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/French/cmusphinx-fr-ptm-5.2.tar.gz/download -O cmusphinx-fr-ptm-5.2.tar.gz` 

Unpack it in a temporary folder: 

`tar -xzf cmusphinx-fr-ptm-5.2.tar.gz`

Copy the files in the folder:

`cd cmusphinx-fr-ptm-5.2`
`cp * /usr/local/share/pocketsphinx/model/fr/fr`
`cd ..`

## 1.1.3 Download pocketsphinx French language model

Pocketsphinx is the subsystem used to recognize the wake-up word, default is English "Hi, Mycroft". It is need to add its support for French.

Download language model [fr-small.lm.gz](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/French/fr-small.lm.gz/download) from sourceforge cmusphinx project:

`wget https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/French/fr-small.lm.gz/download -O fr-small.lm.gz`

Unpack it: 

`gzip -d fr-small.lm.gz

Install it in /usr/local/share/pocketsphinx/model/fr:

`mv fr-small.lm /usr/local/share/pocketsphinx/model/fr` 

## 1.1.4 Verify the installed files 

Check following files are created:

`/usr/local/share/pocketsphinx/model/fr`

`/usr/local/share/pocketsphinx/model/fr/fr.dict`

`/usr/local/share/pocketsphinx/model/fr/fr-small.lm`

`/usr/local/share/pocketsphinx/model/fr/fr`

`/usr/local/share/pocketsphinx/model/fr/fr/feat.params`

`/usr/local/share/pocketsphinx/model/fr/fr/mdef`

`/usr/local/share/pocketsphinx/model/fr/fr/means`

`/usr/local/share/pocketsphinx/model/fr/fr/mixture_weights`

`/usr/local/share/pocketsphinx/model/fr/fr/noisedict`

`/usr/local/share/pocketsphinx/model/fr/fr/README`

`/usr/local/share/pocketsphinx/model/es/es/sendump`

`/usr/local/share/pocketsphinx/model/fr/fr/transition_matrices`

`/usr/local/share/pocketsphinx/model/fr/fr/variances`

## 1.2 install language in mycroft directories.

Navigate to mycroft language model directory (where there is only an en-us folder for American English)

`cd _your_base_dir_/mycroft/client/speech/recognizer/model`

and execute commands:

`mkdir fr`

`ln -s /usr/local/share/pocketsphinx/model/fr/fr fr/hmm`

`ln -s /usr/local/share/pocketsphinx/model/fr/fr-small.lm fr/fr.lm`

`cp /usr/local/share/pocketsphinx/model/fr/fr.dict fr/fr.dict`

(note: last "cp" command could be replaced by related "ln" command if you prefer save disk space. However, addition of word to fr.dict is something usual, keep original file unchanged and work with a copy is practical).

at the end, you must have the following directory, files and softlink:

`_your_base_dir_/mycroft/client/speech/recognizer/model/fr`

`_your_base_dir_mycroft/client/speech/recognizer/model/fr/hmm`

`_your_base_dir_mycroft/client/speech/recognizer/model/fr/fr.dict`

`_your_base_dir_mycroft/client/speech/recognizer/model/fr/fr.lm`

## 1.3 choose a French wake-up word

Choice one wake-up word or phrase in French and verify that it is in the fr.dict file of the language model. It is a better choice to choose one single word with three or more phonemes. By example, check if "salutations" word exists: 

`egrep '^salutations ' fr.dict`

`salutations ss aa ll uu tt aa ss yy on`

(note regex starts by ^ and ends in space)

If it is not, choose a different word or edit the fr.dict file to add it.

## 1.4 configure mycroft to use French and the selected word/phrase

Edit the configuration file (_your_base_dir_mycroft/mycroft/configuration/mycroft.conf) with following changes (see below for a complete configuration file):

    {
      "lang": "fr",
    ...
      "listener": {
    ...
        "wake_word": "salutations",
        "phonemes": "ss aa ll uu tt aa ss yy on",
        "threshold": 1e-10,
        "standup_word": "salutations",
        "standup_phonemes": "ss aa ll uu tt aa ss yy on",
        "standup_threshold": 1e-10,
    ...
 
# 2. Select and configure an speech-to-text(STT) with French support

If the SST you are using supports French, nothing special must be done. 

As an alternative, you can use Pocketsphinx running in the local machine. Add your your config file the lines:

    "listener": {
       ...
       "producer": "pocketsphinx",
       "grammar": "lm"
       ...
       },

# 3. Change mycroft text-to-speech(TTS) to French

Select and configure one TTS engine that supports French. By example, "espeak" has several french voices. Configuration is:

    "tts": {
      "module": "espeak",
      ...
      "espeak": {
        "lang": "fr",
        "voice": "m1"
      }

# 4. Mycroft patches required

This part come from https://github.com/MycroftAI/mycroft-core/wiki/Mycroft-in-Spanish 

Some changes in mycroft source code are required. They has been submitted as pull request and mycroft team is working in its inclusion. If they are not yet present in the code you use, modify it manually:

* i18n: create_wakeup_recognizer must be configurable ( see [here](https://github.com/MycroftAI/mycroft-core/pull/575)) MERGE DONE, date : 20/03/2017
* i18n: language codes are not always two words (see [here](https://github.com/MycroftAI/mycroft-core/pull/611)) MERGE DONE, date 20/05/2017 
* i18n: spanish stt based on local pocketsphinx (see [here](https://github.com/MycroftAI/mycroft-core/pull/656)) CLOSED with comment "Please rebase" (to redo) and no commit in git repo, date 20/05/2017

This (optional) improvement allows to filter skills not prepared for Spanish:

* i18n: filter skill by supported language (see [here](https://github.com/MycroftAI/mycroft-core/pull/623)) CLOSED with no comment and no commit in git repo, date 21/05/2017 