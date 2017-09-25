# Overview of available TTS engines

In the following table you can find a list of available languages, a small description and links

A [PR](https://github.com/MycroftAI/mycroft-core/pull/1112) adding new engines is available

Not all of these engines were tested, any feedback or corrections is welcome!

You can also find some information on installing new voices and TTS related links at the bottom of this page


# TTS Engine details

This is a Work in Progress to be extended with categories for available voices, genders and  [ssml support](https://github.com/MycroftAI/mycroft-core/pull/1104)

    S means Supported out of the box
    I means supported but needs install
    ? means should be installable but untested by me


|:----------:|:---------:|:-----------:|:-------------------:|:-----:|:-----:|
|   Engine   |  Mycroft  | Description | Supported Languages | links |  type |
|:----------:|:---------:|:-----------:|:-------------------:|:-----:|:-----:|
| Mimic |  S  | default mycroft TTS engine | english, spanish, french | [mimic](https://github.com/MycroftAI/mimic/) , [spanish](https://github.com/MycroftAI/mimic-spanish), [french](https://github.com/MycroftAI/mimic-french) |offline|
| PyMimic |  ?  | python wrapper for mimic, faster compiling, easier to add more voices | english, spanish, french | [github](https://github.com/forslund/pymimic/), [PR](https://github.com/MycroftAI/mycroft-core/pull/439) |offline|
| spdsay |  S  | Speech Dispatcher is a device independent layer for speech synthesis that provides a common easy to use interface | depends on underlying engine | [docs](https://devel.freebsoft.org/doc/speechd/speech-dispatcher.html) |offline|
| espeak |  S  | eSpeak uses a "formant synthesis" method. This allows many languages to be provided in a small size. The speech is clear, and can be used at high speeds, but is not as natural or smooth as larger synthesizers which are based on human speech recordings. | En-gb, en-us, en-sc, en-n, en-rp, en-wm, af, bs, ca, cs, da, de, el, eo, es-es, es-la, fi, fr, hr, hu, it, kn, ku, lv, nl, pl, pt-br, pt-pt, ro, sk, sr, sv, sw, ta, tr, zh, cy, grc, hi, hy, id, is, jbo, ka, la, mk, no, ru, sq, vi, zh-yue | [site](http://espeak.sourceforge.net/languages.html) |offline|
| Google |  S  | Google online service | af, sq, ar, hy, bn, ca, zh, zh-cn, zh-tw, zh-yue, hr, cs, da, nl, en, en-au, en-uk, en-us, eo, fi, fr, de, el, hi, hu, is, id, it, ja, km, ko, la, lv, mk, no, pl, pt, ro, ru, sr, si, sk, es, es-es, es-us', sw, sv, ta, th, tr, uk, vi, cy | [github](https://github.com/pndurette/gTTS) |online|
| Fa |  S  | a fork of marytts | de, en, fr, it, ru, sv, te, tr | [github](https://github.com/mivoq/fatts), [website](http://lab.mediafi.org/discover-flexibleandadaptivetexttospeech-overview.html) | hosted server |
| Mary |  S  | MaryTTS is an open-source client-server system written in pure Java | German, British and American English, French, Italian, Luxembourgish, Russian, Swedish, Telugu, and Turkish| [website](http://mary.dfki.de/), [install](https://github.com/marytts/marytts/wiki/Local-MaryTTS-Server-Installation) | hosted server |
| Bing |  I  | Microsoft Bing online service | ar-EG, ar-SA, ca-ES, cs-CZ, da-DK, de-AT, de-CH, de-DE, el-GR, en-AU, en-CA, en-GB, en-IE, en-IN, en-US, es-ES, es-MX, fi-FI, fr-CA, fr-CH, fr-FR, he-IL, hi-IN, id-ID, it-IT, ja-JP, ko-KR, nb-NO, nl-NL, pl-PL, pt-BR, pt-PT, ro-RO, ru-RU, sk.SK, sv-SE, th-TH, tr-TR, zh-CN, zh-HK, zh-TW | [docs](https://docs.microsoft.com/en-us/azure/cognitive-services/Speech/Home) |online|
| Polly |  I  | Amazon Polly online service | da-DK, nl-NL, en-AU, en-IN, en-GB, en-US, en-WSL, fr-FR, fr-CA, de-DE, is-IS, it-IT, ja-JP, nb-NO, pl-PL, pt-PT, pt-BR, ro-RO, ru-RU, es-ES, es-US, sv-SE, tr-TR, cy-GB | [site](https://aws.amazon.com/polly/), [docs](https://aws.amazon.com/documentation/polly/) |online|
| Watson |  I  | IBM Watson online service | de-DE, en-GB, en-US,  es-ES, es-LA, es-US, fr-FR, it-IT, ja-JP, pt-BR | [site](https://www.ibm.com/watson/services/text-to-speech/) |online|
| Pico |  I  | Port of android TTS engine, light and fast, uses Hidden Markov Model (HMM) algorithms | en-US, en-GB, de-DE, es-ES, fr-FR, it-IT | [github](https://github.com/DougGore/picopi), [install](https://github.com/JarbasAI/JarbasAI/blob/patch-15/scripts/install-pico.sh) |offline|
| Beep_speak |  I  |easter egg, speak using R2D2 sounds, each sound corresponds to a character | all | [github](https://github.com/JarbasAI/JarbasAI/blob/patch-15/mycroft/tts/beepspeak_tts.py) |offline|
| Morse_code |  I  | Easter egg, translate and execute morse code, plays real morse code recordings | all | [github](https://github.com/JarbasAI/JarbasAI/blob/patch-15/mycroft/tts/morse_code_tts.py), [youtube](https://www.youtube.com/watch?v=ZEhA8VXzLII) |offline|
| Tacotron |  ?  | Tensor flow Tacotron Implementation, heavy, can not run real time yet | english | [github](https://github.com/keithito/tacotron), [install](https://github.com/JarbasAI/JarbasAI/blob/patch-15/scripts/install_tacotron.sh) |offline|
| Deep Throat |  ?  | Educational purposes, bad, not real time, useless | english. | [github](https://github.com/wdbm/deep_throat), [install](https://github.com/JarbasAI/JarbasAI/blob/patch-15/scripts/install_deep_throat.sh) |offline|

# Installing new voices

Mimic supports diphone voices, clustergen voices and HTS voices.

[MBROLA](http://www.tcts.fpms.ac.be/synthesis/mbrola/) voices are not supported. They [can be used with Espeak](http://espeak.sourceforge.net/mbrola.html)

Is is recommended you use Pymimic instead of Mimic, otherwise you will need to recompile mimic from source with the new voices

Script to download all available english voices [here](https://github.com/JarbasAI/JarbasAI/blob/patch-15/scripts/get_all_voices.sh)

|:-----:|:-------------:|:---------------:|:-----------:|
| voice | RAM footprint | intelligibility | naturalness |
|:-----:|:-------------:|:---------------:|:-----------:|
| diphone | <1MB | good | very robotic |
| HTS | < 10MB | better than diphone | better than diphone |
| clustergen | ~100 MB | good although it may be irregular in corner cases | much better than the others |


# Possible TTS Engines for future integration:


-[Lyrebird](https://lyrebird.ai/) - still in beta, not yet available

-[Mivoq](https://www.mivoq.it/) - allows you to replicate your own voice

-[NeoSpeech](http://www.neospeech.com/tts-cloud-service)

-[iSpeech](https://www.ispeech.org/developers)

-[LumenVox](https://www.lumenvox.com/)

-[Speect](https://github.com/mivoq/speect)

-[Mac2Speech Server](https://wolfpaulus.com/mac/ttsserver/)


# Additional reading

["top-down" introduction to TTS](http://tcts.fpms.ac.be/synthesis/introtts_old.html)

[a short but comprehensive introduction to Text-To-Speech synthesis](http://tcts.fpms.ac.be/projects/ttsbox/ttsbox1.0.pdf)

[Google deep mind's wave net](https://deepmind.com/blog/wavenet-generative-model-raw-audio/)

[Tacotron: A Fully End-to-End Text-To-Speech Synthesis Model, a neural text-to-speech model that learns to synthesize speech directly from (text, audio) pairs. ](https://www.fastcodesign.com/90111194/google-can-finally-understand-your-drunk-texts)

