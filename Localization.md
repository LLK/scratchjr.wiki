# ScratchJr Translations
ScratchJr uses [Transifex](https://www.transifex.com/llk/scratchjr/dashboard/) for translation.
To update the strings you need to have the [Transifex Client installed](http://docs.transifex.com/client/setup/). Further documentation of the client commands is available at http://docs.transifex.com/client/. You will need to register with Transifex (free). Then follow the directions to initialize and configure the client. 

## Updating Localization

All localizable strings should be in editions/free/en.json. 

New strings to translate:

* Run <tt>tx push -s</tt> to push updates to transifex

Update Translations:

* Run <tt>tx pull -r scratchjr.enjson --mode=developer</tt> to pull all new translations
* Run <tt>tx pull -r scratchjr.enjson --mode=reviewed</tt> to pull only reviewed translations

## Adding a new language
Update ...src/utils/Localization.js to require the libraries corresponding to the new language code.

Edit src/settings.json to include the new language name and language code in the supportedLocales setting.

* Run <tt>tx pull -f -l {language-code} </tt> to pull the new translation files into the source tree from Transifex.

