Most of the OnionShare is translatable. You can help make it easier to use and more familiar and welcoming for people around the globe.

Locale files (including the default of English) are stored in JSON files within the OnionShare codebase.

## Add or improve translations

The Localization Lab has some [documentation about translating OnionShare](https://wiki.localizationlab.org/index.php/OnionShare).

OnionShare now uses the easy and copyleft [Weblate](https://hosted.weblate.org/projects/onionshare/translations/).

## Suggestions for original English strings.

Sometimes the original English string could be improved, which makes it easier to translate into other languages.

If you have suggestions for a better English string, please open a Github issue here, rather than commenting in Weblate. This ensures the upstream developers will definitely see the suggestion, and can potentially modify the string via the usual peer review Git processes.


## Status of translations

This image shows the current translation status.
If you want start a translation in a language not to be found here, please write us to the mailing list: onionshare-dev (at) lists.riseup.net

<a href="https://hosted.weblate.org/engage/onionshare/?utm_source=widget">
<img src="https://hosted.weblate.org/widgets/onionshare/-/translations/multi-auto.svg" alt="Translation status" />
</a>

## Translate the .desktop file
You can also translate the `install/onionshare.desktop` file.

E.g. duplicate the line that begins with `Comment=`. Add the language code to the new line so it becomes `Comment[lang]=` (lang should be your language). You can see what language codes are used for translation by looking at the `share/locale/*.json` filenames.

```
Comment=Original string
Comment[da]=Danish translation of the original string
```

Do the same for other untranslated lines.