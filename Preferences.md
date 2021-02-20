# Preferences

AMIS has more preferences than those exposed by the Preferences dialog.  This document describes each of them.  The preferences are located in a file in the AMIS settings directory.  AMIS can use a different preferences file if specified on the command line, such as:

```
c:>AMIS.exe -prefs my_prefs.xml
```

The filename for the preferences file is either relative to the AMIS settings directory, or is an absolute path.

## The Preferences File 

This file is found in one of two locations, depending on your operating system.

Windows XP:
```
C:\Documents and Settings\All Users\Application Data\AMIS\settings\amisPrefs.xml
```


Windows Vista:
```
C:\Documents and Settings\All Users\AMIS\settings\amisPrefs.xml
```

It contains a series of entry elements.  Here is an exerpt:

```
<entry id="ui-lang-id" value="eng-US"/>
<entry id="start-in-basic-view" value="no"/>
<entry id="load-last-book" value="yes"/>
```

To change a preference setting, open amisPrefs.xml in a text editor and change the value of an entry.  If I wanted to stop AMIS from loading my most recently read book on startup, I would edit the line in the file that has <entry id="load-last-book" value="yes"/>.  It would then look like:

```
<entry id="load-last-book" value="no"/>
```


## All Preferences 
Here is a table of preference IDs, what they mean, and what values they accept.

| ID | Meaning | Values |
|----|---------|--------|
| `ui-lang-id` | The language identifier for the language pack.| A string formatted as described [http://daisy-trac.cvsdude.com/lion/wiki/docs#mysqldb-langstable here] under "langid" | 
| `start-in-basic-view` | Start AMIS in basic view mode | yes or no|
| `load-last-book` | Load the most recently read book when AMIS starts | yes or no|
| `is-self-voicing` | Speak the user interface (menus, dialogs, etc) of AMIS | yes or no|
| `tts-voice-index` | The system index value for the selected TTS voice | an integer |
| `pause-on-lost-focus` | Pause AMIS playback when switching to a different application | yes or no|
| `use-tts-not-audio` | Use TTS for the spoken interface of AMIS instead of pre-recorded audio clips | yes or no|
| `highlight-text` | Highlight the current text of the book as it is read aloud | yes or no|
| `was-exit-clean` | Did AMIS shut down properly? | yes or no| 
| `disable-screensaver` | Disable the system's screensaver while AMIS is reading | yes or no|
| `user-bmk-dir` | The directory for the user's bookmarks | a URL-formatted string, relative or absolute, pointing to a local directory |
| `langpacks-dir` | The directory for the AMIS language packs | a URL-formatted string, relative or absolute, pointing to a local directory  |
| `fontsize-css-dir` | The directory for font size-controlling styles | a URL-formatted string, relative or absolute, pointing to a local directory  |
| `custom-css-dir` | The directory for custom styles | a URL-formatted string, relative or absolute, pointing to a local directory  |
| `amis-css-file` | AMIS' own stylesheet | a URL-formatted string, relative or absolute, pointing to a local file |
| `highlight-fg-color` | The highlighted text foreground color | A hexadecimal value preceded by a hash (e.g. "#000000") |
| `highlight-bg-color` | The highlighted text background color | A hexadecimal value preceded by a hash (e.g. "#000000") |
| `app-font-name` | The application font name | A string with the name of an installed font |
| `is-first-time` | Is this the first time AMIS has run? | yes or no |
| `is-logging-enabled` | Should AMIS keep a log? | yes or no |
| `logging-level` | The level of logging | a string value "LOW_LOGGING", "MEDIUM_LOGGING", or "FULL_LOGGING" |
| `prefer-ffmpeg` | Use FFMPeg instead of DirectX for book audio playback | yes or no |
| `tts-volume-pct` | The volume of the TTS | a number between 0 and 100, without a percent sign |
| `audio-volume-pct` | The volume of the non-TTS audio | a number between 0 and 100, without a percent sign |
| `cache-index` | Should AMIS cache the indexed data for a book (speeds up subsequent load times) ? | yes or no |
| `safe-mode` | Turns off AMIS use of DirectX and TTS.  Also forces is-self-voicing to "no" and prefer-ffmpeg to "yes" | yes or no |


