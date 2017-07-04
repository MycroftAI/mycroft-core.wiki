**(page under construction)**

# Follow next steps to change Mycroft's language to Spanish/German

Pocketsphinx is the subsystem used to recognize the wake-up word, default is English "Hi, Mycroft". It is need to add its support for other languages.

| Language | Download (L)anguage (M)odel | Download DICT | Download HMM | Language Code |
| ------------- |-------------| -----|------|----|
| Spanish | [Download LM ES](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/Spanish/es-20k.lm.gz/download) | [Download DICT ES](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/Spanish/es.dict/download) | [Download HMM ES](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/Spanish/cmusphinx-es-5.2.tar.gz/download) | es
| German | [Download LM DE](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/German/cmusphinx-voxforge-de.lm.gz/download) | [Download DICT DE](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/German/cmusphinx-voxforge-de.dic/download) | [Download HMM DE PTM Version](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/German/cmusphinx-de-ptm-voxforge-5.2.tar.gz/download) | de

During the next steps please replace LC with your code - e.g.: "es" or "de"

# 1 Change wake-up word to Spanish/German
For just changing the wake word the "HMM" download (means, mdef, ...) is enough. The *.dict and *.lm files are required for using complete localized stt (see chapter 2).

Create model directory for your language in mycroft installation directory.
* mkdir _your_base_dir_/mycroft/client/speech/model/LC

### Follow if directory /usr/share/pocketsphinx/LC exists
If you have your dedicated pocketsphinx installation within /usr/share/pocketsphinx, please check that the following files exist (HMM Download).

* /usr/share/pocketsphinx/model/LC/LC/feat.params
* /usr/share/pocketsphinx/model/LC/LC/noisedict
* /usr/share/pocketsphinx/model/LC/LC/means
* /usr/share/pocketsphinx/model/LC/LC/mdef
* /usr/share/pocketsphinx/model/LC/LC/mixture_weights
* /usr/share/pocketsphinx/model/LC/LC/sendump
* /usr/share/pocketsphinx/model/LC/LC/transition_matrices
* /usr/share/pocketsphinx/model/LC/LC/variances

After verifying that these files exist you have to link or copy them to your mycroft directory structure.
* ln -s /usr/share/pocketsphinx/model/LC/LC _your_base_dir_/mycroft/client/speech/model/LC/hmm

### Follow if directory /usr/share/pocketsphinx/LC does NOT exist
* Create directory _your_base_dir_/mycroft/client/speech/model/LC/hmm
* Copy the HMM files (see above) to _your_base_dir_/mycroft/client/speech/model/LC/hmm

## 1.1 Choose wake-up word

Choose one wake-up word or phrase and verify it is in the LC.dict file of the language model. In it is better choice one single word with three or more phonemes. By example, check if "vivienda" word exists: 

`egrep '^vivienda ' LC.dict`

`vivienda b i b i e n d a`

(note regex starts by ^ and ends in space)

If it is not, choose a different word or edit LC.dict file to add it.  

## 1.2 Configure mycroft to use selected word/phrase

Edit the configuration file (mycroft.conf) with following changes (see below for a complete configuration file):

    {
      "lang": "LC",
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

## 1.2 disable remote configuration

Previous changes are lost if remote configuration is enabled. Edit mycroft.conf to disable it:

    ...
      "server": {
         ...
         "update": false,
         ...
       },
    ...


# 2. Select and configure an speech-to-text(STT) with localized support

If the SST you are using supports your language, nothing special must be done. 

As an alternative, you can use Pocketsphinx running in the local machine. Add your your config file the lines:

    "listener": {
       ...
       "producer": "pocketsphinx",
       "grammar": "lm"

If not already done please download and extract the LC.dict and LC.lm files from the download links above.
* Copy/Link LC.dict to _your_base_dir_/mycroft/client/speech/model/LC/LC.dict
* Copy/Link LC.lm to _your_base_dir_/mycroft/client/speech/model/LC/LC.lm

At the end, you must have the following directory, files and/or softlink:
* _your_base_dir_/mycroft/client/speech/model/LC
* _your_base_dir_mycroft/client/speech/model/LC/hmm (containing mdef, means, ...)
* _your_base_dir_mycroft/client/speech/model/LC/LC.dict
* _your_base_dir_mycroft/client/speech/model/LC/LC.lm

# 3. Change mycroft text-to-speech(TTS) to Spanish

Select and configure one TTS engine that supports Spanish. By example, "espeak" has several spanish voices. Configuration is:

    "tts": {
      "module": "espeak",
      ...
      "espeak": {
        "lang": "es",
        "voice": "m1"
      }
