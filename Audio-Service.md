# Using the Audio service

The audio service handles playback and queueing of tracks. The core distribution of Mycroft includes a *playback skill* which can be used to control playback after it has been started so basically the playback only needs to be started in the skill, controlling the audio playback is already implemented.


## Setup

First import the `AudioService` class.

```python
from mycroft.skills.audioservice import AudioService
```

Then in the `initialize()` method of your skill instantiate an object

```python
    def initialize(self):
        self.audio_service = AudioService(self.emitter)

        #Other initialize code
        [...]
```

## Starting playback

With the the audio service instance created to start playback simply call the play method with a track uri:

```python
        self.audio_service.play('file:///path/to/my/track.mp3')
```

or with a list of tracks

```python
        self.audio_service.play(['file:///path/to/my/track.mp3', 'http://tracks-online.com/my/track.mp3'])
```

the play method has an optional second argument to further process the user's utterance. Currently this can only be used to select backend (where you want to send the audio) but in the future it will be able to handle requests like

_Hey Mycroft, play Hello Nasty by the Beastie Boys at half volume. We don't want to wake the neighbours_

To use this feature the utterance received from the intent service must be passed on

```python
    def play_playlist_handler(self, message):
        self.audioservice.play(PLAYLIST, message.data['utterance'])
```

# Technical mumbo-jumbo

> - Mumbo? Perhaps. Jumbo? Perhaps not

## The backends

The default backend is still mpg123 for mp3 files which is very limited but is most generally available. Included in this release there's also

- VLC (a very general purpose media player)
- mopidy (a common audio server in the raspberry Pi community)
- chromecast (experimental)

These hasn't been extensively tested on the Mark-1 yet.

## Pulse audio features

the audio service hooks into the pulse audio controls and can mute playback of sound streams beyond mycroft's control. This is currently deactivated by default but can be enabled by changing the mycroft.conf configuration found in mycroft/configuration/mycroft.conf

```json
  "play_wav_cmdline": "paplay %1 --stream-name=mycroft-voice",
  "Audio": {
    "pulseaudio": "mute"
  }
```

