OnionShare is capable of having most of its interface translated into other languages, making it easier for people all around the world to use it.

Locale files (including the default English) are stored in JSON files within the OnionShare codebase.

## How to add or improve translations

OnionShare now uses the easy and copyleft [Weblate](https://hosted.weblate.org/projects/onionshare/translations/)

## Or the Hard Way

### Step 1 - Clone or fork

Clone this repository with Git (or even better, [fork the repository](https://help.github.com/articles/fork-a-repo/) so that you can send a pull request later)

### Step 2 - Pick or create your locale

The locale files are located in `share/locale/` within the codebase. Each file is represented by its language code and the extension `.json`.

For example, to edit the French locale, open the file `fr.json`.

If your language is not in the list of files, just create a new file. You may want to copy the `en.json` so you have a full list of keys with which to replace the translations for (see the next step).

### Step 3 - Update strings

You can now update or add new strings for keys in the JSON file.

For example, to add a translation for the notification bubble when a user starts downloading a share, you would add or update a line in the json with the key `systray_download_started_title`, as referenced from the English JSON:

```
    "systray_download_started_message": "A user started downloading your files",
```

Keep the key name on the left the same, and on the right, replace with the equivalent sentence that makes sense in your language.

The goal is to have an equivalent entry for every one of the 'keys' found in the en.json file.

If the key doesn't exist in your language's JSON file, then you should create it. 

You must not add two entries with the same key name (instead update the existing entry).

### Step 4 - Contribute your change!

Make a pull request or send a patch

You can now [open a pull request](https://help.github.com/articles/creating-a-pull-request) for your forked copy of the repository.

Or, if you didn't fork, please provide a patch in the issue queue.

Thanks for helping translate OnionShare!

## Checking the status of translations

If you have cloned a copy of the repository, you can run this command to check your language's translation for any disused or untranslated strings:

```
python3 install/check_lacked_trans.py -l XX
```

.. where `XX` is the language code of your language, e.g 'fr' for French. It needs to correspond to the `XX.json` file found in `share/locale/`.

The output will look something like this:

```
fr disused cant_connect_ctrlport
fr disused connecting_ctrlport
fr disused error_tails_invalid_port
fr disused error_tails_unknown_root
fr disused gui_downloads
fr disused help_tails_port
fr disused wait_for_hs
fr disused wait_for_hs_nope
fr disused wait_for_hs_trying
fr disused wait_for_hs_yup
fr lacked close_on_timeout
fr lacked config_onion_service
fr lacked connecting_to_tor
fr lacked error_ephemeral_not_supported
fr lacked error_rate_limit
fr lacked error_stealth_not_supported
fr lacked error_tor_protocol_error
fr lacked give_this_url_stealth
fr lacked gui_canceled
fr lacked gui_copied_hidservauth
```

You can omit the ```-l``` flag to see the disused/lacked translations in *all* supported languages.

## Translate the .desktop file
You can also translate the `install/onionshare.desktop` file.

E.g. duplicate the line that begins with `Comment=`. Add the language code to the new line so it becomes `Comment[lang]=` (lang should be your language). You can see what language codes are being used for translation by looking at the `share/locale/*.json` filenames.

```
Comment=Original string
Comment[da]=Danish translation of the original string
```

Do the same for other lines that needs translations.