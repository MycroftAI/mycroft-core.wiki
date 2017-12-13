<h1><img src="https://mycroft.ai/wp-content/uploads/2017/06/Mycroft_Mattermost.png" alt="mycroft-core logo" height="50" align='center'> Project Wiki</h1>

<h2>Please note that all <a href="https://mycroft.ai/documentation/">Mycroft Documentation has now moved here</a>.</h2>

This wiki is for coordinating work on the core Mycroft framework.  Here you will find info on specific features and enhancements that would benefit the system as well as the history of the project.

Note that this focuses on _mycroft-core_.  This might include references to specific related technologies, but only to the extent that is necessary to connect them to the core.  For example, this wouldn't be the place to discuss adding SSML support to Mimic, but general caching of Text to Speech audio would be appropriate.

Anyone can edit this wiki &mdash; this is intentional to encourage community discussion.  Don't stress if you aren't sure of yourself, nobody here is going to yell at you.  We'd much rather you participate first, we'll help direct you if things get off track!

# Tasks
Listed here are tasks that could benefit the core Mycroft system.  Not all of them are being worked on, some are just concepts and ideas that require refinement.  But each task has its own page where you can
- Learn more about it
- See who is already thinking about and/or working on it
- Share your thoughts and input
- Sign up to tackle or help with it!

### Wake up Word
* [Reduce false  triggers](TASK-WuW_False_Triggers)
* [Voice registration / voice printing for user identification](TASK-WuW_VoicePrint)
* [Handle simple local commands (“Stop”, “Pause”)](TASK-WuW_SimpleCommands)

### Text to Speech Support
* [~~Phrase caching~~](TASK-TTS_Caching)
* [In-memory Mimic wrapper (PyMimic)](TASK-TTS_Pymimic)
* [Web fallback](TASK-TTS_WebMimic)
 
### Enclosures
* [Abstract 'Enclosure'](TASK-AbstractEnclosure)

### Skill Architecture
* [Skill manager to negotiate intent keyword overlap (disambiguation)](TASK-SkillManager)
* [Support multiple STT interpretations with probabilities](TASK-STT_Probabilities)
* [Performance: Pre-process based on preliminary STT hypothesis](TASK-STT_Hypothesis)
* [Skill groups and group communication](TASK-Skill_Groups)

### Skill API
API enhancements are roughly categorized here:

###### General
* [Break intent handling into two stages: parsing with confidence levels; and performing action](TASK-Intent_Overhaul)
* [Securing the framework: data isolation and preventing malicious activity](TASK-Skill_Security)
* [~~Time and Date parser~~/formatter](TASK-Date_Helpers)
* [~~Number parser/formatter~~](TASK-Number_Helpers)
* [Location parser](TASK-Location_Helpers)
* [GPIO access and notifications](TASK-GPIO_Access)
* [Timed callbacks](TASK-Time_Callbacks)
* [Screen support](Screen-Display-Service)
* [User arrive/depart notifications](TASK-Noftify_Presence)

###### Context and Conversations
* [Provide access to context (user, location, history, environment)](TASK-Context_Manager)
* [User presence history](TASK-User_Tracking)
* [Skill Conversations](TASK-STT_Conversation)

### Wifi Setup
* [Extract to allow stand-alone system](TASK-Wifi_Standalone)
* [Add support for forgetting networks](TASK-Wifi_Forgetting)
* [~~Add "show password" functionality~~](TASK-Wifi_Show_Password)

# History
[Legacy Shout Outs](Legacy-Repo-Shout-Outs)

[People](People)
