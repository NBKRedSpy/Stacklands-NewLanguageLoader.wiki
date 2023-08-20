
# State of this Document
This documentation is in progress.  Much of the info is included, but the contents are in draft status and also has some gaps. Feel free to join the Discord modding channel to ask me for help during this short period.

I'm NBK_RedSpy on that channel.

https://discord.com/channels/366954835448430592/985852934212444170


# Creating a New Language

To create a new language, all one needs is a text editor.

## Setup
Subscribe to the ``Stacklands New Language Loader`` mod on the Steam Workshop.  [Steam Workshop Page](https://steamcommunity.com/sharedfiles/filedetails/?id=3022323444)

Download the TestLanguage.zip template on the [releases](https://github.com/NBKRedSpy/Stacklands-NewLanguageLoader/releases) page.

**Important** When using the template files below, make sure to replace "Test Language" in the templates and rename the folder.

# Extract Template

Extract that TestLanguage.zip into a directory and rename the TestLanguage folder to the new language's name.  For example, KlingonLanguage

There will be the following files in the folder:


|File|Description|
|--|--|
add-language-info.json|Defines the language info such as name
localization.tsv|Contains all the translated text
manifest.json|The Stacklands' mod manifest (same as regular mods)
Icon.png|The icon that will be shown on the Steam Workshop for the mod.


## add-language-info.json

Open the ```add-language-info.json``` file.

Contents Example:
```json
{
    "ColumnLanguageName": "Test Language",
    "UnityLanguage": "Unknown",
    "NativeDisplayName": "^_^ Test ^_^"
}
```

Change the ``ColumnLanguageName`` to the name of the language in English.
This will be the "English" version of the name shown in the language options, as well as the column for the translated text in the localization.tsv.

For the ``UnityLanguage``, use the language name that matches in the SystemLanguage page found [here](https://docs.unity3d.com/ScriptReference/SystemLanguage.html)
If the language is not in that list, use "Unknown".

If the ``UnityLanguage`` is set, it allows the game to default to the computer's language.  Otherwise, the user will need to manually set the language in the game's options.

Change the ``NativeDisplayName`` to the native name of the language.  For example, Italian would be Italiano.

## manifest.json

Example:
```json
{
    "name": "Test Language",
    "id": "Test_Language",
    "version": "1.0.0",
    "description": "Test Language",
    "dependencies": [
        "Stacklands_NewLanguageLoader"
    ]
}
```

This is the mod information file for Stacklands.

``name``:  Change to the name of the mod as will be shown in the mod list.
``id``: Change to a unique id for the mod.  For example, ``MySteamName.ItalianLanguage``.
``description``: The description text shown in the mod menu.
``dependencies``: This must include Stacklands_NewLanguageLoader as shown above.

![Dump options](media/DumpLocalizations.png)

## icon.png
This is the icon that will be shown on the Steam Workshop page.  There is a default icon, but it can be changed to be any icon.  It just needs to be a png or jpg, and is generally 512x512 or 1024x1024 in size.


## Experience with localization.tsv
If you are already familiar with the localization.tsv format, the languages use the same format.
Just have a term column and a language column with the same text as defined by ``ColumnLanguageName``, which was set in the ``add-language-info.json`` 

Skip to the [Translation Terms List](#translation-terms-list) section to get the full list of terms to translate.

## localization.tsv

The format of the localization.tsv file is described here:

https://modding.stacklands.co/en/latest/guides/localization.html

The difference is that this mod's localization.tsv file should contain only two columns:  "Term", and a column with the name of the language ``ColumnLanguageName``, which was set in the ``add-language-info.json``.

Ignore the part of the documentation which talks about using the file.  The localization.tsv file only needs to be present in your mod's folder, and the Stacklands New Language Loader will handle adding it to the game automatically.

Example:
```
Term	Test Language
label_quit	😎 Quit 😎
```

### Tabs vs Spaces
*Important*: If using a text editor to create the file instead of a spreadsheet, make sure the there are tabs between columns.  For example, if using Visual Studio Code, pressing tab will write out four spaces instead of a tab character.

## Translation Terms List

To get the full list of terms to translate, the Stacklands New Language Loader has the ability to save all translations to a lang.tsv file.

To enable, go to the game's main menu and navigate to Mods -> Stacklands New Language Loader.

Click the ``Dump Game's Localizations`` entry to turn it on.

The next time the game is loaded, a lang.tsv file will be created in the "Stacklands New Language Loader" folder.

**todo: add the steam folder path**

![Alt text](media/DumpLocalizations.png)

Example:
```
Term	Notes	English	Dutch	French
card_animal_pen_description		Can hold 5 Animals	Hier kunnen 5 Dieren in	Peut accueillir 5 Animaux
card_animal_pen_name		Animal Pen	Dierenverblijf	Enclos
```

The contents of the lang.tsv term column should be added to your localization.tsv file.  Put the translations in your file's second column.

Do not copy any other columns from the lang.tsv file into your localization.tsv file.


### Special Values
Use the # character to add a new line to the text.  

Some variables are used in the translated text.  For example, the text line may have "Continue Game [Moons] moons" which will be shown as "Continue Game 30 moons".  Do not translate the text in the brackets.

*Warning*: Do not post the lang.tsv file or existing translations.  This is owned by SokPop and should not be distributed.


Copy the term key from the first column and add to your localization.tsv file's first column.  (Ex:  card_animal_pen_name)
Write the translated text to your localization.tsv file's second column.  (Ex: The translation for "Animal Pen")
Repeat for all rows.

# Testing

# Uploading to Steam Workshop

