
## Setup

1. Find a translator.  You will need the following information about this person:
 * Real name
 * Email
 * Make up a username
 * Make up a password

2. The short name for your language.  This is something like "english" (as opposed to "U.S. English").  In this document, this name is referred to as `YOUR_LANG`.

3. The formal name for your language.  This is what people will see on the screen.  It will be something like "U.S. English" or "Norwegian (Nynorsk)".  This is referred to as FORMAL_LANG_NAME.

4. The language code for your language.  The identifier for the language.  Consists of the [ISO language name code](http://www.loc.gov/standards/iso639-2/php/code_list.php ) plus a hyphen plus the [ISO country code](http://www.iso.org/iso/country_codes/iso_3166_code_lists/english_country_names_and_code_elements.htm).  E.g. `eng-US` for U.S. English.  Some languages may not require a country specification; they may be identified by the language code only.  E.g. `arb` for Arabic or `urd` for Urdu.  This is referred to as `LANG_ID`.

5. A flag icon or other image to represent your language.  It should be 32x32 pixels.

## With the AMIS source tree

1. Get the AMIS langpacks [source](https://github.com/daisy-consortium/amis-langpacks)
2. Unzip the generic.zip file
3. Rename the directory "generic" with the short name for your language (see above).

## With the DAISY Lion

1. Get the DAISY Lion [source](https://github.com/daisy-consortium/lion)
2. Make sure your machine can log into the DAISY Lion server.  Contact the project administrator to set this up.
3. Go to the `lionapp/trunk/lion/daisylion/scripts` directory 
4. Run these commands

<pre>
    python ../config/generate_config.py amis combo > ../config/lion.cfg
    python add_lang.py --langname="My Language" --realname="Trans Lator" --email="translator@email.com" LANG_ID translator_username translator_password  
    python run_sql.py "UPDATE languages SET audiodir=\"amis-langpacks/YOUR_LANG\" WHERE langid=\"LANG_ID\""
</pre>

The directory `amis-langpacks/YOUR_LANG` is the same as what you created in the AMIS source tree (using the short name for your language).
The `LANG_ID` value is the one you calculated according to the guidelines (see above).

Be careful to specify the `WHERE ..` part of the statement. Otherwise you will overwrite all audiodir values for all languages. 
Also be sure to properly escape quotes (as shown).

# Translating

1. The translator goes to the DAISY Lion website and logs in using their username and password
2. They follow all the instructions and translate all the text
3. They download a list of all the prompts and use Obi to make audio recordings
4. They upload these recordings in a batch at the DAISY Lion website.
5. They download the help file and translate it.
6. They record the help file as a DAISY book.
7. They submit the help file to the AMIS team.

# Collect output

## With the DAISY Lion

1. Make sure your machine can log into the DAISY Lion server.  Contact the project administrator to set this up.
2. "Accept" all audio that the user has uploaded (audio_uploads.py is in lionapp/trunk/lion/daisylion/scripts)  
`python audio_uploads.py LANG_ID accept`
3. Copy the audio files from the server and put them in Github: 
 * log into the FTP for the Lion website and go to this directory  
`/srv/d_daisylion/www/www.example.net/htdocs/daisylionaudio`
 * You will see a list of directories, each representing a language ID.  Download the directory for your `LANG_ID`.
 * Make any necessary adjustments to the audio files (trim, amplify, convert to MP3, etc)
 * Copy all audio files to the language pack directory `amis-langpacks/YOUR-LANG/audio`
4. Check that the user has completed all tasks (all .py scripts found in lionapp/trunk/lion/daisylion/scripts):
  * This script will report missing audio files or items for which an audio file was never created  
`python check_audio.py LANG_ID amis/trunk/langpacks/YOUR_LANG/audio`  
  * This script will see if any items are marked "TO-DO", in which case each item should be checked with the translator to ensure that they are finished with it.  
`python get_todos.py LANG_ID`
5. Run the following to generate the necessary language pack files.  
`python amis_export_all.py --langid=LANG_ID`  

# Organizing 

## Prepare the RC file
1. Open `amis-langpacks/YOUR_LANG/AmisLangpack/AmisLangpack.rc` in UltraEdit
2. Choose `File->Conversions->UTF-8 to Unicode` and save the file (use the same file name)

This step converts the file from UTF-8 to UTF-16 Little Endian with CR, LF.  This step should be automated in the future; however, it is not as simple as it sounds.

## Edit the module description file
1. Open `amis-langpacks/YOUR_LANG/moduleDesc.xml`
2. Replace the following text:
 * Change the language ID where it says `INSERT_LANGID`  
`<moduleDesc xmlns="http://amisproject.org" id="INSERT_LANGID" filename="./AmisLangpack.dll" type="langpack" enabled="yes">`
 * Change the name of the language where it says `INSERT_LANGNAME`  
`<text>INSERT_LANGNAME</text>`
3. Save and close `moduleDesc.xml`
4. Copy your flag icon into two places: `amis-langpacks/YOUR_LANG/flag.ico` and `amis-langpacks/YOUR_LANG/AmisLangpack/flag.ico`.  Be sure it is named `flag.ico`.
5. Make an MP3 audio recording of the formal name of your language.  Save the audio file as `amis-langpacks/YOUR_LANG/thislang.mp3`

## Edit the vcproj file
1. Open `amis-langpacks/YOUR_LANG/AmisLangpack/AmisLangpack.vcproj` in a text editor
2. Search for the text `INSERT_LANGID` and replace it with your language ID.

# Compiling
1. Make sure you have a recent version of [AMIS](http://daisy.org/amis) installed
2. Open `amis-langpacks/YOUR_LANG/AmisLangpack/AmisLangpack.sln` in Visual Studio 2005
3. Build the AmisLangpack project from Visual Studio 2005.  All the files have now been compiled and copied to `c:\documents and settings\all users\application data\AMIS\settings\lang\LANG_ID\`. 
4. Verify that the language pack works by starting AMIS and changing the language setting in File->Preferences.  

# Making an installer 
1. Prepare the following information:
 * HELP_TEXT_FILE = name of the text document in the DAISY-formatted Help book.  Might be something like "amis.html". 
 * LANG_ID = see above
 * FORMAL_LANG_NAME = see above.  In this case,  adjust to be only ASCII 0-9, a-z characters.
 * WORD_FOR_CONTRAST = If the language uses a Latin script, write the translation for the word "contrast", as in "color contrast".  There is a list of words in amis/trunk/langpacks/words_for_contrast.txt.  If there is no translation possible, use the english "contrast" instead.
2. Call this script to create a custom AMIS installer  
`make-amis-installer.bat LANG_ID FORMAL_LANG_NAME HELP_TEXT_FILE WORD_FOR_CONTRAST`
3. Call this script to create the standalone language pack  
`make-amis-langpack.bat LANG_ID "FORMAL_LANG_NAME" HELP_TEXT_FILE`  
4. You should get two executables:
 * Setup-amis-FORMAL_LANG_NAME.exe : A complete AMIS installer with your new language set as the default
 * Setup-amis-langpack-FORMAL_LANG_NAME.exe : An add-on language pack for your language.
5. Test and distribute
 