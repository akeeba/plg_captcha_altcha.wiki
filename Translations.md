## Translating to a different language

️⚠️ This only applies if you are translating to a _new_ language, for which no translation is shipped with the plugin. If you would like to change an _existing_ language, e.g. English, please refer to “Customising the language strings” below.

This plugin follows Joomla's standard practice of using INI language files.

The canonical translation of the plugin is English (United Kingdom) i.e. the language code `en-GB`. The canonical translation files are:
* `administrator/language/en-GB/plg_captcha_altcha.sys.ini`
* `administrator/language/en-GB/plg_captcha_altcha.ini`

The canonical translation files must **NEVER** be modified. Instead, you need to copy them into the `administrator/language/LANG_CODE` directory, where LANG_CODE is the code of your language e.g. `de-DE` for German (Germany). For example, if you are translating to German (Germany) you should copy the following files:
* `administrator/language/en-GB/plg_captcha_altcha.sys.ini` copied to `administrator/language/de-DE/plg_captcha_altcha.sys.ini`
* `administrator/language/en-GB/plg_captcha_altcha.ini` copied to `administrator/language/de-DE/plg_captcha_altcha.ini`
Then, you edit the files you created:
* `administrator/language/de-DE/plg_captcha_altcha.sys.ini`
* `administrator/language/de-DE/plg_captcha_altcha.ini`

⚠️ Please pay attention to the paths above. Even though we are talking about language strings which may be displayed in the _front-end_, the actual translation files are always stored in the _administrator_ (backend) language directory; this is true for _all plugins_ in Joomla. It's weird, and everyone has messed this up at least once in their Joomla! journey.

## Customising the language strings

If you want to customise what the frontend CAPTCHA widget reads in a language for which a translation already exists, such as English (United Kingdom), you need to use the standard Joomla! feature of **language overrides**.

Go to the administrator area of your site, and log into it as a Super User.

Then go to System, Manage, Language Overrides.

You need to create overrides for the **Site** (not the Administrator!) application, for the language you wish. The language you wish to make overrides for must be installed and enabled on your site. For example, if you want to make overrides for English (United Kingdom) find the “- Select Language & Client –” dropdown at the top left of the main content area of the page and select “English (United Kingdom) - Site”.

The language strings you want to override, and their default translations, are as follows:
* `PLG_CAPTCHA_ALTCHA_ARIALINKLABEL` Visit Altcha.org
* `PLG_CAPTCHA_ALTCHA_ERROR` Verification failed. Try again later.
* `PLG_CAPTCHA_ALTCHA_EXPIRED` Verification expired. Try again.
* `PLG_CAPTCHA_ALTCHA_FOOTER` Protected by \<a href=\"https://altcha.org/\" target=\"_blank\" aria-label=\"Visit Altcha.org\"\>ALTCHA\</a\>
* `PLG_CAPTCHA_ALTCHA_LABEL` I'm not a robot
* `PLG_CAPTCHA_ALTCHA_VERIFIED` Verified
* `PLG_CAPTCHA_ALTCHA_VERIFYING` Verifying...
* `PLG_CAPTCHA_ALTCHA_WAITALERT` Verifying... please wait.

As to why you may want to do this, the most likely reason is to change the tone of voice or messaging to best suit your site.

Please note that all of these language strings, and their overrides if they exist, are loaded automatically by Joomla for the currently activated language, and communicated by the plugin to the ALTCHA control (as inline JSON inside an HTML attribute). You don't have to do anything special. If the current language does not exist, Joomla will fall back to the canonical language of your site which is by default English (United Kingdom).