**(page under construction)**

Follow next steps to change Mycroft's language to Spanish

# Change wake-up word to Spanish

Pocketsphinx is the subsystem used to recognize the wake-up word, default is English "Hi, Mycroft". In order to change it to Spanish

## Download pocketsphinx Spanish language model

Download language model [es-20k.lm.gz](https://sourceforge.net/projects/cmusphinx/files/Acoustic%20and%20Language%20Models/Spanish/es-20k.lm.gz/download) from sourceforge cmusphinx project. 

Unpack it: 

`tar -xzf es-20k.lm.gz`

Install it ("mv"), check following files are created:

## choice an Spanish wake-up word

Choice one wake-up word or phrase in Spanish and verify it is in the es.dict file of the language model. In it is better choice one single word with three or more phonemes. By example, check if "vivienda" word exists: 

`grep vivienda /usr/share/pocketsphinx/model/es/es.dict `

If it is not, choice a different word or, a few more complex, edit es.dict file to add it.  

## configure mycroft to use Spanish and the select word/phrase

edit the configuration file (mycroft.conf) with following changes (see below for a complete configuration file):




