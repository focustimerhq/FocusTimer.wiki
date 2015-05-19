This is a quick guide on how to get started with translating gnome-pomodoro and how to update existing translations.

To start, open a terminal, grab the source code and go to "po" directory

    $ git clone git@github.com:codito/gnome-pomodoro.git
    $ cd po


## Adding new translation

You'll need to generate `gnome-pomodoro.pot` file (a .po file template) from the current code:

    $ intltool-update --pot

Then initialize a new `<locale>.po` file where `<locale>` is one of the locales returned by `locale -a`:

    $ msginit -l <locale> -i gnome-pomodoro.pot

If applicable, use the _short_ locale (de, es, fr, ...) to make it available to all sublocales. Use the regular locale (en_GB, en_AU, ..., zh_CN, zh_TW) when this is not applicable.

Add new locale to LINGUAS file.


## Translating

Open the `<locale>.po` file with your favorite text editor or with a specialized PO editor, popular are:

 * Poedit http://www.poedit.net
 * Gtranslator https://projects.gnome.org/gtranslator/
 * Viraal http://virtaal.translatehouse.org

Add your translation in the `msgstr` fields. Do not replace the original text in the `msgid` fields:

```pot
#: hello:5
msgid "Hello, world!"
msgstr "世界你好!"
```

Take notice of the context in which translation strings are used. For some there are comments but for most just a location in the source code, in any case it should give you a hint.

Do not use non breaking space characters to avoid problematic display issues.


## Updating a translation

Inside "po" directory execute:

    $ intltool-update <locale>

This will update your .po - translation messages and some translations (marking them as _fuzzy_). Open the <locale>.po file and review it. Check for new or _fuzzy_ strings.

To check your progress you can run:

    $ msgfmt -cv <locale>.po


## Testing your translation

To test your translation, compile the source `<locale>.po` file and install it on
your system:

    $ msgfmt -o /usr/share/locale/<locale>/LC_MESSAGES/gnome-pomodoro.mo <locale>.po

To launch gnome-pomodoro with a specific locale:

    $ LANG=<locale> gnome-pomodoro


## Sending your translation

Translations can be sent via GitHub pull request to <https://github.com/codito/gnome-pomodoro>.
Beware of pulling the source `<locale>.po` file, not the compiled `<locale>.mo` file.

Thank you for your interest in translating gnome-pomodoro!


## Authors

This guide was originally written by [Remy Marquis](https://github.com/rmarquis/pacaur/blob/master/po/HOWTO) and adapted by [Bastien Traverse](https://github.com/neitsab) and [Kamil Prusko](https://github.com/kamilprusko).


## Resources

1. [GNOME Localisation Guide](https://wiki.gnome.org/TranslationProject/LocalisationGuide)
2. [gettext Manual](http://www.gnu.org/software/gettext/manual/gettext.html)